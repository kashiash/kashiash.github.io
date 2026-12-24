---
layout: post
title: "Jak dodać wykresy do asystenta AI w XAF Blazor"
description: "Narzędzie ShowChart w standardowym asystencie XAF: model wybiera, co pokazać, a kod czyta dane, liczy i rysuje. Kod, opisy narzędzi, pułapka w filtrze, testowanie przez powtarzanie i uwaga o WinForms."
date: 2026-12-24
categories: xaf blazor devexpress ai
---

![Karta wykresu słupkowego w rozmowie z asystentem](/assets/images/xaf-ai-wykresy-slupkowy.png)

*Karta z mojej aplikacji (dane zmyślone, kwoty zakryte). Przykład z tego wpisu daje prostszą wersję.*

## Co otrzymasz

Użytkownik pisze „pokaż sprzedaż według miesięcy na wykresie”, a w rozmowie pojawia się wykres `DxChart` albo `DxPieChart`.

Podział pracy jest taki:

- model wybiera, **co** pokazać: typ wykresu, grupowanie i filtr,
- kod czyta dane z bazy, liczy sumy, nadaje tytuł i rysuje.

Model nie podaje liczb ani tytułu. U mnie tytuł od modelu potrafił mówić „brutto” nad kwotami netto.

## Wymagania

- XAF Blazor z XPO i systemem uprawnień XAF.
- DevExpress 26.2.3 (przykład kompilowałem z tą wersją) i licencja na te komponenty.
- Pakiety: `DevExpress.ExpressApp.AI.Blazor`, `DevExpress.AIIntegration.Blazor.Chat`, `DevExpress.ExpressApp.Blazor`, `DevExpress.ExpressApp.Xpo`, `DevExpress.ExpressApp.Security.Xpo`, `DevExpress.Persistent.BaseImpl.Xpo` i `Microsoft.Extensions.AI` 10.11.1.
- `IChatClient` dla modelu z obsługą wywoływania narzędzi. Klucz i adres trzymaj poza repozytorium.

Moduł AI w XAF DevExpress oznacza jako CTP, więc przy aktualizacji sprawdź, czy nazwy klas się nie zmieniły.

## Krok 1. Dane

Dwie klasy wystarczą do przykładu. Faktura ma walutę, bo kwot w różnych walutach nie wolno dodawać.

```csharp
using DevExpress.Persistent.BaseImpl;
using DevExpress.Xpo;

namespace Demo;

public class Klient(Session session) : BaseObject(session)
{
    string nazwa = "";
    public string Nazwa { get => nazwa; set => SetPropertyValue(nameof(Nazwa), ref nazwa, value); }
}

public class Faktura(Session session) : BaseObject(session)
{
    Klient? klient;
    DateTime dataWystawienia;
    decimal netto;
    string waluta = "PLN";

    public Klient? Klient { get => klient; set => SetPropertyValue(nameof(Klient), ref klient, value); }
    public DateTime DataWystawienia { get => dataWystawienia; set => SetPropertyValue(nameof(DataWystawienia), ref dataWystawienia, value); }
    public decimal Netto { get => netto; set => SetPropertyValue(nameof(Netto), ref netto, value); }
    public string Waluta { get => waluta; set => SetPropertyValue(nameof(Waluta), ref waluta, value); }
}
```

## Krok 2. Karta i jej magazyn

Narzędzie nie rysuje nic samo. Odkłada kartę z danymi do magazynu, a modelowi oddaje tylko jej identyfikator.

```csharp
using System.Collections.Concurrent;

namespace Demo;

public enum TypWykresu { Column, Line, Pie }
public enum Grupowanie { Klient, Miesiac }

public record Punkt(string Kategoria, string Waluta, decimal Netto);
public record KartaWykresu(Guid Id, TypWykresu Typ, string Tytul, IReadOnlyList<Punkt> Punkty);

/// <summary>To widzi model: identyfikator karty i kilka faktów, bez danych do przepisywania.</summary>
public record WynikWykresu(Guid? IdKarty = null, int LiczbaPunktow = 0, string? Blad = null, string? Wskazowka = null);

/// <summary>Rejestrowany jako Scoped: każdy użytkownik ma własne karty.</summary>
public class MagazynWykresow
{
    readonly ConcurrentDictionary<Guid, KartaWykresu> karty = new();
    public KartaWykresu Dodaj(KartaWykresu karta) => karty[karta.Id] = karta;
    public KartaWykresu? Znajdz(Guid id) => karty.GetValueOrDefault(id);
}
```

## Krok 3. Filtr od modelu

Model pisze filtr jako tekst w składni kryteriów DevExpress. Nie przekazuj go do bazy bez sprawdzenia: ten przykład przepuszcza tylko wymienione pola.

```csharp
using DevExpress.Data.Filtering;

namespace Demo;

/// <summary>Przepuszcza tylko dozwolone pola i nie pozwala wołać funkcji własnych poza Like.</summary>
public sealed class FiltrModelu(params string[] pola) : IClientCriteriaVisitor
{
    public const string Skladnia =
        "DevExpress criteria syntax: Netto > 100, Contains(Klient.Nazwa, 'abc'), DataWystawienia >= #2026-01-31#, And/Or/Not.";

    public CriteriaOperator? Parsuj(string? filtr)
    {
        if (string.IsNullOrWhiteSpace(filtr)) return null;
        var kryterium = CriteriaOperator.Parse(filtr);
        kryterium?.Accept(this);
        return kryterium;
    }

    void Przejdz(params CriteriaOperator[] lista) { foreach (var o in lista) o?.Accept(this); }
    static ArgumentException Zabronione(string co) => new($"{co} is not allowed in a filter.");

    public void Visit(OperandProperty o) { if (!pola.Contains(o.PropertyName)) throw Zabronione($"Field '{o.PropertyName}'"); }

    public void Visit(FunctionOperator o)
    {
        // "Pole like '%x%'" parser zamienia na funkcję Custom o nazwie Like.
        var like = o.OperatorType == FunctionOperatorType.Custom && o.Operands.Count == 3
            && o.Operands[0] is OperandValue { Value: "Like" };
        if (!like && o.OperatorType is FunctionOperatorType.Custom or FunctionOperatorType.CustomNonDeterministic)
            throw Zabronione("A custom function");
        Przejdz([.. o.Operands]);
    }

    public void Visit(BetweenOperator o) => Przejdz(o.TestExpression, o.BeginExpression, o.EndExpression);
    public void Visit(BinaryOperator o) => Przejdz(o.LeftOperand, o.RightOperand);
    public void Visit(UnaryOperator o) => Przejdz(o.Operand);
    public void Visit(InOperator o) { Przejdz(o.LeftOperand); Przejdz([.. o.Operands]); }
    public void Visit(GroupOperator o) => Przejdz([.. o.Operands]);
    public void Visit(OperandValue o) { }
    public void Visit(AggregateOperand o) => throw Zabronione("An aggregate");
    public void Visit(JoinOperand o) => throw Zabronione("A join");
}
```

Tu jest pułapka. `CriteriaOperator.Parse("Pole like '%x%'")` daje `FunctionOperator` typu `Custom` o nazwie `Like`. Mój pierwszy walidator blokował wszystkie funkcje `Custom`, więc odrzucał każde filtrowanie z `like`.

## Krok 4. Narzędzie

Narzędzie to publiczna metoda z `[AIIntegrationTool]` i `[Description]` w kontrolerze po `AIToolsControllerBase`.

```csharp
using System.ComponentModel;
using DevExpress.AIIntegration;
using DevExpress.Data.Filtering;
using DevExpress.ExpressApp;
using DevExpress.ExpressApp.AI.Controllers;
using DevExpress.ExpressApp.Security;
using DevExpress.ExpressApp.Xpo;
using DevExpress.Xpo;
using DevExpress.Xpo.DB;
using Microsoft.Extensions.DependencyInjection;

namespace Demo;

public class FakturyAIToolsController : AIToolsControllerBase
{
    const int MaksPunktow = 200;

    [AIIntegrationTool]
    [Description("Shows a chart of invoice net amounts in the chat. Use it whenever the user asks for a chart, graph or diagram. "
        + "It reads and sums the data itself: never pass numbers or a title. Currencies are kept separate.")]
    public WynikWykresu ShowChart(
        [Description("Chart type. Line suits months, Pie suits few customers.")] TypWykresu type,
        [Description("Klient = by customer name, Miesiac = by year and month of the invoice date.")] Grupowanie groupBy,
        [Description("Optional filter. Fields: Klient.Nazwa, DataWystawienia, Netto, Waluta. " + FiltrModelu.Skladnia)] string? filter = null)
    {
        try
        {
            using var os = Application.CreateObjectSpace(typeof(Faktura));
            SprawdzUprawnienia(os);
            var kryterium = new FiltrModelu("Klient.Nazwa", "DataWystawienia", "Netto", "Waluta").Parsuj(filter);

            var kategoria = groupBy == Grupowanie.Klient ? "[Klient.Nazwa]" : "GetYear([DataWystawienia]) * 100 + GetMonth([DataWystawienia])";
            using var widok = new XPView(((XPObjectSpace)os).Session, typeof(Faktura)) { Criteria = kryterium };
            widok.Properties.Add(new ViewProperty("Kategoria", SortDirection.Ascending, CriteriaOperator.Parse(kategoria), true, true));
            widok.Properties.Add(new ViewProperty("Waluta", SortDirection.Ascending, "[Waluta]", true, true));
            widok.Properties.Add(new ViewProperty("Netto", SortDirection.None, "Sum([Netto])", false, true));

            var punkty = widok.Cast<ViewRecord>()
                .Select(w => new Punkt(Podpis(w["Kategoria"], groupBy), (string)w["Waluta"], (decimal)w["Netto"]))
                .ToList();
            if (punkty.Count > MaksPunktow)
                return new(Blad: $"More than {MaksPunktow} points. Narrow the filter or group by month.");
            if (punkty.Count == 0)
                return new(Wskazowka: "No invoice matches. Check the values used in the filter before you answer.");

            var tytul = groupBy == Grupowanie.Klient ? "Netto według klientów" : "Netto według miesięcy";
            var karta = Application.ServiceProvider.GetRequiredService<MagazynWykresow>()
                .Dodaj(new KartaWykresu(Guid.NewGuid(), type, tytul, punkty));
            return new(karta.Id, punkty.Count);
        }
        // Komunikat ma mówić modelowi, co poprawić. Innych wyjątków tu nie łapiemy.
        catch (Exception ex) when (ex is ArgumentException or DevExpress.Data.Filtering.Exceptions.CriteriaParserException)
        {
            return new(Blad: $"{ex.Message} {FiltrModelu.Skladnia}");
        }
    }

    void SprawdzUprawnienia(IObjectSpace os)
    {
        if (Application.Security is not IRequestSecurityStrategy security
            || !security.CanRead(typeof(Faktura), os, nameof(Faktura.Netto))
            || !security.CanRead(typeof(Klient), os, nameof(Klient.Nazwa)))
            throw new ArgumentException("The user has no access to these data. Do not try again.");
    }

    static string Podpis(object? wartosc, Grupowanie grupowanie) =>
        grupowanie == Grupowanie.Miesiac && wartosc is int m ? $"{m / 100}-{m % 100:00}" : wartosc?.ToString() ?? "(brak)";
}
```

Uprawnienia sprawdzaj dla każdego pola, które trafia na wykres albo do filtra. Jeśli dodasz pole do listy w `FiltrModelu`, dodaj je też do `SprawdzUprawnienia`. Przykład sprawdza tylko `Netto` i nazwę klienta, bo pozostałe pola traktuje jako jawne dla każdego, kto widzi faktury. U siebie oceń to sam.

## Krok 5. Rysowanie karty

Komponent szuka w wiadomości wyników narzędzi, bierze z nich `IdKarty` i rysuje karty z magazynu. Plik `TrescWiadomosci.razor`:

{% raw %}
```razor
@using System.Text.Json
@using DevExpress.AIIntegration.Blazor.Chat
@using DevExpress.Blazor
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.Extensions.AI
@namespace Demo

@foreach (var karta in Karty(Wiadomosc, Magazyn))
{
    <div @key="karta.Id" style="width:100%;min-width:0">
        <b>@karta.Tytul</b>
        @foreach (var waluta in karta.Punkty.GroupBy(p => p.Waluta))
        {
            <div>Netto, @waluta.Key</div>
            @if (karta.Typ == TypWykresu.Pie && waluta.All(p => p.Netto > 0))
            {
                <DxPieChart Data="@waluta.ToList()" Width="100%" Height="320px">
                    <DxPieChartSeries ArgumentField="@((Punkt p) => p.Kategoria)" ValueField="@((Punkt p) => p.Netto)" />
                    <DxChartLegend Position="RelativePosition.Outside" VerticalAlignment="VerticalEdge.Bottom" />
                </DxPieChart>
            }
            else
            {
                <DxChart Data="@waluta.ToList()" Width="100%" Height="320px">
                    @if (karta.Typ == TypWykresu.Line)
                    {
                        <DxChartLineSeries ArgumentField="@((Punkt p) => p.Kategoria)" ValueField="@((Punkt p) => p.Netto)" />
                    }
                    else
                    {
                        <DxChartBarSeries ArgumentField="@((Punkt p) => p.Kategoria)" ValueField="@((Punkt p) => p.Netto)" />
                    }
                    <DxChartLegend Visible="false" />
                </DxChart>
            }
        }
    </div>
}
@* Tekst zwykły. Jeśli chcesz Markdown, wyrenderuj go i oczyść HTML. *@
<div style="white-space:pre-wrap">@Wiadomosc.Text</div>

@code {
    [Parameter] public BlazorChatMessage Wiadomosc { get; set; } = default!;
    [Parameter] public MagazynWykresow Magazyn { get; set; } = default!;

    public static IEnumerable<KartaWykresu> Karty(BlazorChatMessage wiadomosc, MagazynWykresow magazyn) =>
        wiadomosc.FunctionCalls.Select(f => f.Result?.Result)
            .Concat(wiadomosc.Contents.OfType<FunctionResultContent>().Select(c => c.Result))
            .Select(IdKarty).OfType<Guid>().Distinct()
            .Select(magazyn.Znajdz).OfType<KartaWykresu>();

    // Wynik narzędzia może przyjść jako JsonElement, tekst JSON albo JSON zakodowany jako tekst.
    static Guid? IdKarty(object? wynik)
    {
        try
        {
            var element = wynik switch { JsonElement e => e, string s => JsonSerializer.Deserialize<JsonElement>(s), _ => default };
            if (element.ValueKind == JsonValueKind.String) element = JsonSerializer.Deserialize<JsonElement>(element.GetString()!);
            if (element.ValueKind != JsonValueKind.Object) return null;
            foreach (var pole in element.EnumerateObject())
                if (pole.Name.Equals("idKarty", StringComparison.OrdinalIgnoreCase) && pole.Value.ValueKind == JsonValueKind.String)
                    return pole.Value.GetGuid();
            return null;
        }
        catch (JsonException) { return null; }
    }
}
```
{% endraw %}

## Krok 6. Podłączenie do czatu

Jeden zestaw szablonów, który potem przyda się też w WinForms:

```csharp
using DevExpress.AIIntegration.Blazor.Chat;
using Microsoft.AspNetCore.Components;

namespace Demo;

/// <summary>Te same szablony dla DxAIChat (Blazor) i AIChatControl (WinForms).</summary>
public static class SzablonyKart
{
    public static RenderFragment<BlazorChatMessage> Tresc(MagazynWykresow magazyn) => wiadomosc => builder =>
    {
        builder.OpenComponent<TrescWiadomosci>(0);
        builder.AddAttribute(1, nameof(TrescWiadomosci.Wiadomosc), wiadomosc);
        builder.AddAttribute(2, nameof(TrescWiadomosci.Magazyn), magazyn);
        builder.CloseComponent();
    };

    // Wiadomość z samym wynikiem narzędzia (bez tekstu) jest domyślnie ukryta.
    public static void PokazWiadomosciZKartami(IReadOnlyCollection<BlazorChatMessage> wiadomosci, MagazynWykresow magazyn)
    {
        var pokazane = wiadomosci.Where(w => w.Visible ?? !string.IsNullOrEmpty(w.Text))
            .SelectMany(w => TrescWiadomosci.Karty(w, magazyn)).ToHashSet();
        foreach (var w in wiadomosci.Where(w => w.Visible is null))
            if (TrescWiadomosci.Karty(w, magazyn).Count(pokazane.Add) > 0) w.Visible = true;
    }
}
```

Druga metoda jest potrzebna, bo czat domyślnie ukrywa wiadomość, która ma sam wynik narzędzia i żadnego tekstu. Bez niej narzędzie działa, a wykresu nie widać.

Kontroler podmienia treść wiadomości:

```csharp
using DevExpress.AIIntegration.Blazor.Chat;
using DevExpress.ExpressApp.AI.Blazor.Components.Models;
using DevExpress.ExpressApp.AI.Blazor.Controllers;
using Microsoft.AspNetCore.Components;
using Microsoft.Extensions.DependencyInjection;

namespace Demo;

/// <summary>XAF tworzy kontroler najniżej w hierarchii, więc ten zastępuje standardowy.</summary>
public class AsystentController : BlazorAIAssistantController
{
    protected override DxAIChatModel CreateAIAssistant()
    {
        var czat = base.CreateAIAssistant();
        var magazyn = Application.ServiceProvider.GetRequiredService<MagazynWykresow>();

        czat.MessageContentTemplate = SzablonyKart.Tresc(magazyn);
        var poprzednia = czat.ResponseReceived;
        czat.ResponseReceived = EventCallback.Factory.Create<ResponseReceivedEventArgs>(Application, async e =>
        {
            await poprzednia.InvokeAsync(e);
            SzablonyKart.PokazWiadomosciZKartami(e.Messages, magazyn);
        });
        return czat;
    }
}
```

## Krok 7. Rejestracja i instrukcja

```csharp
using DevExpress.AIIntegration;
using DevExpress.AIIntegration.Chat;
using DevExpress.ExpressApp.AI.Blazor.Controllers;
using DevExpress.ExpressApp.Blazor.ApplicationBuilder;
using Microsoft.Extensions.AI;
using Microsoft.Extensions.DependencyInjection;

namespace Demo;

public static class Rejestracja
{
    public static void DodajAsystenta(this AIOptions options, Func<IChatClient> klientModelu)
    {
        options.AddAIChat();
        options.Services.AddScoped<MagazynWykresow>();
        options.Services.AddKeyedScoped<IChatResponseProvider>(BlazorAIAssistantController.ChatResponseProviderServiceKey,
            (sp, _) => klientModelu().AsBuilder()
                // Wywoływane przy każdym zapytaniu, więc data jest aktualna.
                .ConfigureOptions(o => o.Instructions = Instrukcja())
                .UseDXTools()              // musi stać przed UseFunctionInvocation()
                .UseFunctionInvocation()
                .Build(sp)
                .AsIChatResponseProvider());
    }

    static string Instrukcja() => $"""
        Today is {DateTime.Today:yyyy-MM-dd}. Answer in Polish.
        - For a chart use ShowChart. It reads the data itself. Never draw a chart in text.
        - Never write records as a text list or a text table.
        - Every number and name must come from a tool result in this conversation. Never guess.
        - If a tool returns Blad, correct the call and try again. If it still fails, say what could not be done.
        - Never add amounts in different currencies.
        - In a filter search text with Contains.
        """;
}
```

Czat bierze dostawcę spod klucza `ChatResponseProviderServiceKey`. Na koniec wywołaj to przy rejestracji modułu AI:

```csharp
using DevExpress.ExpressApp.ApplicationBuilder;
using DevExpress.ExpressApp.Blazor.Services;
using DevExpress.ExpressApp.Blazor.ApplicationBuilder;
using Microsoft.Extensions.AI;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace Demo;

public static class StartupFragment
{
    public static void ConfigureServices(IServiceCollection services, IConfiguration configuration, Func<IChatClient> klientModelu)
    {
        services.AddXaf(configuration, builder =>
        {
            builder.Modules.AddAI((options, aiConfig) => options.DodajAsystenta(klientModelu));
        });
    }
}
```

## Wynik

Napisz „pokaż klientów według kwot na wykresie kołowym”. W rozmowie powinna pojawić się karta, a pod nią krótka odpowiedź modelu.

![Wykres kołowy w panelu asystenta](/assets/images/xaf-ai-wykresy-kolowy.png)

*Wykres kołowy z mojej aplikacji. Nad kartą widać, że model wywołał narzędzia.*

Gdy karta przechowuje dane, możesz dodać przełącznik typu wykresu i widok tabeli. Takie przełączanie nie wymaga ani modelu, ani bazy.

![Ta sama karta przełączona na tabelę](/assets/images/xaf-ai-wykresy-tabela.png)

*Widok tabeli z mojej aplikacji (nazwy i kwoty zakryte). W przykładzie z tego wpisu go nie ma.*

## Jak nauczyć asystenta, żeby rysował

Modelu nie trenujesz. O tym, czy zawoła narzędzie, decydują opisy narzędzi, instrukcja i komunikaty błędów.

### Opis narzędzia

- Napisz, **kiedy** go użyć: „whenever the user asks for a chart, graph or diagram”.
- Napisz, czego nie podawać: „never pass numbers or a title”.
- Opisz każdy parametr. Podaj dozwolone wartości i nazwy pól.
- Typy wyliczeniowe (`TypWykresu`, `Grupowanie`) są lepsze niż dowolny tekst.

### Instrukcja

- Zakazy zapisz wprost: `Never draw a chart in text.`
- Jeśli użytkownik może chcieć listę i wykres naraz, każ wywołać oba narzędzia.
- Podaj dzisiejszą datę. Bez niej „ostatnie 12 miesięcy” liczy się od złego dnia.

### Błędy i puste wyniki

Błąd ma mówić modelowi, co poprawić, na przykład podać składnię filtra albo dozwolone pola. Model poprawia wywołanie i próbuje ponownie. Przy pustym wyniku dodaj wskazówkę, żeby sprawdził wartości użyte w filtrze. Inaczej potrafi ogłosić sukces nad pustym ekranem.

### Filtry

W opisie składni i w instrukcji zalecaj `Contains`. `like` i tak przyjmij, bo model czasem go użyje. Jeśli dane są w innym języku niż pytanie, napisz to w instrukcji, żeby model przetłumaczył szukaną wartość.

### Testowanie przez powtarzanie

Jedna udana próba nic nie znaczy, bo model nie odpowiada za każdym razem tak samo.

1. Spisz kilka poleceń, także w różnych językach, których używają użytkownicy.
2. Każde uruchom 10 razy, za każdym razem w nowej rozmowie.
3. Policz trafienia: czy zawołał narzędzie, z jakimi argumentami i co widać na ekranie.
4. Zmień jedną rzecz (opis albo instrukcję) i powtórz.

U mnie filtr po nazwie działał 5 razy na 10, a po poprawce 10 na 10. Po jednej próbie nie odróżniłbym jednego od drugiego.

Na czas testów ustaw poziom logowania `Trace` dla `Microsoft.Extensions.AI`, a zobaczysz wywołania w logu:

```json
{ "Logging": { "LogLevel": { "Microsoft.Extensions.AI": "Trace" } } }
```

Rób to tylko lokalnie na danych testowych: do logu trafiają argumenty i wyniki narzędzi.

## A co w WinForms?

Narzędzie, filtr i komponent Razor zostają te same, bo `AIChatControl` rysuje komponenty Blazora w WebView2. Przenieś je do biblioteki Razor bez zależności od serwera. Magazyn i `IChatResponseProvider` zarejestruj w aplikacji Windows. Zmienia się kontroler:

```csharp
using DevExpress.AIIntegration.WinForms.Chat;
using DevExpress.ExpressApp.AI.Win.Controllers;
using Microsoft.Extensions.DependencyInjection;

namespace Demo;

public class AsystentWinController : WinAIAssistantController
{
    protected override AIChatControl CreateAIAssistant()
    {
        var czat = base.CreateAIAssistant();
        var magazyn = Application.ServiceProvider.GetRequiredService<MagazynWykresow>();

        czat.SetMessageContentTemplate(SzablonyKart.Tresc(magazyn));
        czat.ResponseReceived += (_, e) => SzablonyKart.PokazWiadomosciZKartami(e.Messages, magazyn);
        return czat;
    }
}
```

Na komputerze użytkownika musi być Microsoft Edge WebView2 Runtime.

Druga różnica dotyczy otwierania list. Jeśli lista jest już otwarta w zakładce, Windows pokazuje tę zakładkę i wyrzuca nową listę razem z filtrem. Model odpowiada „przefiltrowałem”, a na ekranie nic się nie zmienia. Filtr nakładaj na listę z `CreatedView`:

```csharp
using DevExpress.Data.Filtering;
using DevExpress.ExpressApp;
using ListView = DevExpress.ExpressApp.ListView;

namespace Demo;

public static class FiltrListy
{
    /// <summary>Gdy taka lista jest już w zakładce, Windows pokazuje zakładkę, a nową listę wyrzuca razem z filtrem.</summary>
    public static ListView Pokaz(XafApplication aplikacja, ListView lista, CriteriaOperator? kryterium)
    {
        var parametry = new ShowViewParameters(lista);
        aplikacja.ShowViewStrategy.ShowView(parametry, new ShowViewSource(null, null));
        var widoczna = (ListView)parametry.CreatedView;
        if (kryterium is null) widoczna.CollectionSource.Criteria.Remove("AsystentAI");
        else widoczna.CollectionSource.Criteria["AsystentAI"] = kryterium;
        return widoczna;
    }
}
```

## Rozwiązywanie problemów

| Objaw | Przyczyna i poprawka |
|---|---|
| Odpowiedź tekstem, w logu brak wywołania | Model nie zawołał narzędzia. Popraw opis i instrukcję. |
| W logu wywołanie z błędem | Popraw walidację albo składnię podaną w opisie. |
| Wywołanie udane, wykresu nie ma | Wiadomość jest ukryta albo szablon nie jest podłączony (krok 6). |
| Wyjątek przy budowaniu klienta | `UseDXTools()` musi stać przed `UseFunctionInvocation()`. |
| Filtr z `like` odrzucony | Przepuść funkcję `Custom` o nazwie `Like` (krok 3). |
| Pusty wykres kołowy | Kwoty ujemne albo zera. Przykład rysuje wtedy słupki. |
| Wykres nie mieści się w bocznym panelu | Daj `Width="100%"` i `min-width:0`. Sprawdź wąski i szeroki panel. |
| Zawyżone sumy | Nie dodawaj walut. Nie sumuj pola rekordu powiązanego. |

## Czego przykład nie robi

Przykład skompilował się z pakietami 26.2.3, także część WinForms i rejestracja. Nie uruchamiałem go z modelem w takiej uproszczonej postaci. Zrzuty pochodzą z mojej aplikacji, która robi więcej: ma przełącznik typu, tabelę, kliknięcie w słupek i limit liczby kategorii.

## Zobacz też

- [Formularze w asystencie AI](/2026/12/24/xaf-asystent-ai-formularze.html)
- [Przykład DevExpress: wykres w odpowiedzi czatu](https://github.com/DevExpress-Examples/blazor-ai-chat-customize-tool-call-result)
- [Moduł AI w XAF](https://docs.devexpress.com/eXpressAppFramework/405898/ai-module/ai-module-overview)
- [AI Tool Calling (Blazor)](https://docs.devexpress.com/Blazor/405972/ai-powered-extensions/ai-chat-component/ai-chat-tool-calling)
- [Tool Calling: jak pisać narzędzia](https://docs.devexpress.com/CoreLibraries/405585/ai-integration/ai-tool-calling#best-practices-for-writing-tools)
- [DxAIChat.MessageContentTemplate](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.MessageContentTemplate)
- [AI Chat Control (WinForms)](https://docs.devexpress.com/WindowsForms/405218/ai-powered-extensions/ai-chat-control)
