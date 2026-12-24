---
layout: post
title: "Jak dodać formularze z zatwierdzaniem do asystenta AI w XAF Blazor"
description: "Model wypełnia kartę z formularzem w czacie, użytkownik ją poprawia i zatwierdza, a zapisuje kod albo okno DetailView. Krok po kroku w XAF Blazor, z uwagami o WinForms."
date: 2026-12-24
categories: xaf devexpress blazor ai
---

Po wykonaniu kroków asystent AI w aplikacji XAF Blazor pokaże w rozmowie kartę z formularzem nowego klienta. Są dwie drogi:

1. **Otwórz formularz.** Przycisk na karcie otwiera wypełniony `DetailView`. Rekord zapisuje użytkownik.
2. **Zapisz po zatwierdzeniu.** Karta ma przyciski **Zapisz** i **Anuluj**. Po kliknięciu rekord zapisuje Twój kod.

Model tylko wypełnia szkic. Sam niczego nie zapisuje.

> Narzędzia AI wysyłają dane aplikacji do zewnętrznej usługi i kosztują tokeny. Przed wdrożeniem ustal, jakie dane mogą tam trafić.

## Wymagania

- Aplikacja XAF Blazor z XPO, .NET 10.
- [XAF AI Integration Module](https://docs.devexpress.com/eXpressAppFramework/405898/ai-module/ai-module-overview).
- Klient modelu `IChatClient` z obsługą wywołań narzędzi.
- Pakiety: `DevExpress.ExpressApp.AI.Blazor`, `DevExpress.AIIntegration.Blazor.Chat`, `DevExpress.ExpressApp.Blazor`, `DevExpress.ExpressApp.Xpo`, `DevExpress.Persistent.BaseImpl.Xpo` w wersji 26.2.3 oraz `Microsoft.Extensions.AI` 10.11.1.

Kod poniżej to uproszczony przykład na klasie `Klient`. Dla skrótu wszystko leży w jednym projekcie (`Microsoft.NET.Sdk.Razor`, przestrzeń nazw `Demo`).

## Krok 1. Zarejestruj czat i magazyn kart

`UseDXTools()` musi stać przed `UseFunctionInvocation()`. Wywołaj metodę z miejsca, w którym konfigurujesz XAF (`AddXaf`).

```csharp
using DevExpress.AIIntegration;
using DevExpress.AIIntegration.Chat;
using DevExpress.ExpressApp.AI.Blazor.Controllers;
using DevExpress.ExpressApp.Blazor.ApplicationBuilder;
using DevExpress.ExpressApp.ApplicationBuilder;
using Microsoft.Extensions.AI;
using Microsoft.Extensions.DependencyInjection;

namespace Demo;

public static class Rejestracja
{
    public static void Dodaj(IServiceCollection services, IBlazorApplicationBuilder builder, IChatClient model)
    {
        services.AddScoped<MagazynKart>();
        builder.Modules.AddAI((options, _) =>
        {
            options.AddAIChat();
            options.Services.AddKeyedScoped<IChatResponseProvider>(
                BlazorAIAssistantController.ChatResponseProviderServiceKey,
                (sp, _) => model.AsBuilder()
                    .UseDXTools()              // przed UseFunctionInvocation
                    .UseFunctionInvocation()
                    .Build(sp)
                    .AsIChatResponseProvider());
        });
    }
}
```

## Krok 2. Klasa biznesowa i karta

```csharp
using DevExpress.Persistent.Base;
using DevExpress.Persistent.BaseImpl;
using DevExpress.Xpo;

namespace Demo;

[DefaultClassOptions]
public class Klient(Session session) : BaseObject(session)
{
    string? nazwa, email, miasto;

    public string? Nazwa { get => nazwa; set => SetPropertyValue(nameof(Nazwa), ref nazwa, value); }
    public string? Email { get => email; set => SetPropertyValue(nameof(Email), ref email, value); }
    public string? Miasto { get => miasto; set => SetPropertyValue(nameof(Miasto), ref miasto, value); }
}
```

Karta to szkic trzymany w pamięci sesji. Ma właściciela i stan. Każde przejście stanu udaje się raz, więc podwójne kliknięcie nie zapisze rekordu dwa razy.

```csharp
using System.Collections.Concurrent;

namespace Demo;

public enum StanKarty { Szkic, Zatwierdzona, Wykonywana, Wykonana, Odrzucona, Nieudana }

/// <summary>Szkic w pamięci sesji. Nie ma go w bazie.</summary>
public sealed class KartaKlienta
{
    readonly object blokada = new();

    public Guid Id { get; } = Guid.NewGuid();
    public object? Wlasciciel { get; init; }
    /// <summary>true: po zatwierdzeniu zapisuje kod. false: otwieramy DetailView i zapisuje użytkownik.</summary>
    public bool DoZatwierdzenia { get; init; }

    public string? Nazwa { get; set; }
    public string? Email { get; set; }
    public string? Miasto { get; set; }

    public StanKarty Stan { get; private set; }
    public bool Poprawna => !string.IsNullOrWhiteSpace(Nazwa) && Nazwa.Length <= 100;

    /// <summary>Każde przejście udaje się tylko raz.</summary>
    public bool Przejdz(StanKarty z, StanKarty na)
    {
        lock (blokada)
        {
            if (Stan != z) return false;
            Stan = na;
            return true;
        }
    }
}

/// <summary>Karty jednej sesji. Cudzej karty nie odda.</summary>
public sealed class MagazynKart
{
    readonly ConcurrentDictionary<Guid, KartaKlienta> karty = new();

    public KartaKlienta Dodaj(KartaKlienta karta) => karty[karta.Id] = karta;

    public KartaKlienta? Znajdz(Guid? id, object? uzytkownik) =>
        id != null && karty.TryGetValue(id.Value, out var k) && Equals(k.Wlasciciel, uzytkownik) ? k : null;
}
```

Wynik narzędzia i argumenty zatwierdzenia niosą identyfikator karty:

```csharp
using System.Text.Json;

namespace Demo;

public static class IdKarty
{
    /// <summary>Wynik narzędzia przychodzi jako string albo JsonElement.</summary>
    public static Guid? ZWyniku(object? wynik)
    {
        var tekst = wynik is JsonElement { ValueKind: JsonValueKind.String } e ? e.GetString() : wynik?.ToString();
        if (tekst is null || !tekst.StartsWith('{')) return null;
        using var json = JsonDocument.Parse(tekst);
        return json.RootElement.TryGetProperty("idKarty", out var id) && id.TryGetGuid(out var g) ? g : null;
    }

    public static Guid? ZArgumentow(IEnumerable<KeyValuePair<string, object?>>? argumenty) =>
        argumenty?.Where(a => a.Key == "idKarty" && Guid.TryParse(a.Value?.ToString(), out _))
            .Select(a => (Guid?)Guid.Parse(a.Value!.ToString()!)).FirstOrDefault();
}
```

## Krok 3. Napisz narzędzia i naucz asystenta, kiedy ich używać

XAF znajduje metody z `[AIIntegrationTool]` w klasach po `AIToolsControllerBase`. Model nie zna Twojego kodu. Wie tylko to, co przeczyta w `[Description]` i w wyniku narzędzia.

```csharp
using System.ComponentModel;
using System.Text.Json;
using DevExpress.AIIntegration;
using DevExpress.ExpressApp.AI.Controllers;
using DevExpress.ExpressApp.Security;

namespace Demo;

public class KartyAIToolsController : AIToolsControllerBase
{
    SynchronizationContext? watekUI;

    protected override void OnActivated()
    {
        watekUI = SynchronizationContext.Current;
        base.OnActivated();
    }

    MagazynKart Magazyn => (MagazynKart)Application.ServiceProvider.GetService(typeof(MagazynKart))!;
    object? Uzytkownik => (Application.Security as ISecurityStrategyBase)?.UserId;

    [AIIntegrationTool]
    [Description("Shows a card with the form of a new customer. Saves nothing: the user opens the filled form from the card and saves it. Pass only values that are written in the text; leave out the rest, never guess. When the user only asks for a new customer form, call it at once with no values: the user fills in the card.")]
    public Task<string> WypelnijKlienta(
        [Description("Company name.")] string? nazwa = null,
        [Description("E-mail address.")] string? email = null,
        [Description("City.")] string? miasto = null) => WWatkuUI(() =>
    {
        var karta = Magazyn.Dodaj(new KartaKlienta { Wlasciciel = Uzytkownik, Nazwa = nazwa, Email = email, Miasto = miasto });
        return Json(karta.Id, "The user sees the card. Do not say that the customer was saved. Name the missing data in one sentence.");
    });

    [AIIntegrationTool]
    [Description("Prepares a draft of a new customer to be saved after approval. Saves nothing. Then call ZatwierdzKarte with the returned idKarty.")]
    public Task<string> PrzygotujKlienta(
        [Description("Company name.")] string nazwa,
        [Description("E-mail address. Leave out if not given.")] string? email = null,
        [Description("City. Leave out if not given.")] string? miasto = null) => WWatkuUI(() =>
    {
        var karta = Magazyn.Dodaj(new KartaKlienta { DoZatwierdzenia = true, Wlasciciel = Uzytkownik, Nazwa = nazwa, Email = email, Miasto = miasto });
        return Json(karta.Id, "The user does NOT see the card yet. Call ZatwierdzKarte with this idKarty now. It only shows the card with buttons. Do not answer before that call.");
    });

    [AIIntegrationTool(RequiresApproval = true)]
    [Description("Shows the draft card to the user and saves it only after the user's click on the card.")]
    public Task<string> ZatwierdzKarte([Description("idKarty returned by PrzygotujKlienta.")] Guid idKarty) => WWatkuUI(() =>
    {
        var karta = Magazyn.Znajdz(idKarty, Uzytkownik);
        // Zatwierdzona = użytkownik kliknął w karcie. Sam argument od modelu nie wystarczy.
        if (karta is not { DoZatwierdzenia: true } || !karta.Przejdz(StanKarty.Zatwierdzona, StanKarty.Wykonywana))
            return JsonSerializer.Serialize(new { sukces = false, komunikat = "The card is not approved." });
        var zapisano = ZapisKlienta.Zapisz(Application, karta);
        karta.Przejdz(StanKarty.Wykonywana, zapisano ? StanKarty.Wykonana : StanKarty.Nieudana);
        return JsonSerializer.Serialize(new { sukces = zapisano });
    });

    static string Json(Guid idKarty, string wskazowka) => JsonSerializer.Serialize(new { idKarty, wskazowka });

    /// <summary>Narzędzie bywa wołane z puli wątków, a XAF wymaga wątku interfejsu.</summary>
    Task<string> WWatkuUI(Func<string> praca)
    {
        if (watekUI == null || SynchronizationContext.Current == watekUI) return Task.FromResult(praca());
        var wynik = new TaskCompletionSource<string>(TaskCreationOptions.RunContinuationsAsynchronously);
        watekUI.Post(_ =>
        {
            try { wynik.SetResult(praca()); }
            catch (Exception ex) { wynik.SetException(ex); }
        }, null);
        return wynik.Task;
    }
}
```

Zasady opisu:

- Napisz, co narzędzie robi i czego nie robi („Saves nothing”).
- Dodaj „leave out the rest, never guess”, żeby model nie zmyślał danych.
- Napisz, co ma zrobić przy gołej prośbie: „When the user only asks for a new customer form, call it at once with no values”. Bez tego zdania w mojej aplikacji model dopytywał o dane tekstem i formularz nie pojawił się ani razu na 10 prób. Po dodaniu pojawił się 10 razy na 10.
- Parametry formularza zrób opcjonalne.
- W wyniku narzędzia zapisz następny krok. Sam szkic jest niewidoczny, więc wynik `PrzygotujKlienta` każe od razu wywołać `ZatwierdzKarte`.

`RequiresApproval = true` ma tylko narzędzie, które zapisuje. Czat wstrzymuje jego wywołanie do decyzji użytkownika.

## Krok 4. Otwórz DetailView albo zapisz

```csharp
using DevExpress.ExpressApp;
using DevExpress.ExpressApp.Security;

namespace Demo;

public static class ZapisKlienta
{
    /// <summary>Uprawnienia i reguły sprawdzamy drugi raz, po stronie kodu.</summary>
    public static bool Zapisz(XafApplication aplikacja, KartaKlienta karta)
    {
        using var os = aplikacja.CreateObjectSpace(typeof(Klient));
        if (!MozeTworzyc(aplikacja, os) || !karta.Poprawna) return false;
        Przepisz(karta, os.CreateObject<Klient>());
        os.CommitChanges();
        return true;
    }

    /// <summary>Nowy, niezapisany rekord w oknie XAF. Zapisuje użytkownik.</summary>
    public static void OtworzFormularz(XafApplication aplikacja, KartaKlienta karta)
    {
        var os = aplikacja.CreateObjectSpace(typeof(Klient));
        if (!MozeTworzyc(aplikacja, os))
        {
            os.Dispose();
            aplikacja.ShowViewStrategy.ShowMessage("Brak uprawnień.", InformationType.Warning);
            return;
        }
        var klient = os.CreateObject<Klient>();
        Przepisz(karta, klient);
        aplikacja.ShowViewStrategy.ShowViewFromCommonView(aplikacja.CreateDetailView(os, klient, true));
    }

    static bool MozeTworzyc(XafApplication aplikacja, IObjectSpace os) =>
        aplikacja.Security is not IRequestSecurity s
        || s.IsGranted(new PermissionRequest(os, typeof(Klient), SecurityOperations.Create));

    static void Przepisz(KartaKlienta karta, Klient klient)
    {
        klient.Nazwa = karta.Nazwa;
        klient.Email = karta.Email;
        klient.Miasto = karta.Miasto;
    }
}
```

## Krok 5. Narysuj karty

Potrzebujesz pliku `_Imports.razor`:

```razor
@using DevExpress.AIIntegration.Blazor.Chat
@using DevExpress.AIIntegration.Chat
@using DevExpress.Blazor
@using Microsoft.AspNetCore.Components
@using Microsoft.AspNetCore.Components.Web
@using Demo
```

Pola formularza, wspólne dla obu kart (`PolaKlienta.razor`):

```razor
<DxTextBox @bind-Text="Karta.Nazwa" NullText="Nazwa" BindValueMode="BindValueMode.OnInput" Enabled="Edytowalne" />
<DxTextBox @bind-Text="Karta.Email" NullText="E-mail" BindValueMode="BindValueMode.OnInput" Enabled="Edytowalne" />
<DxTextBox @bind-Text="Karta.Miasto" NullText="Miasto" BindValueMode="BindValueMode.OnInput" Enabled="Edytowalne" />

@code {
    [Parameter] public KartaKlienta Karta { get; set; } = default!;
    [Parameter] public bool Edytowalne { get; set; } = true;
}
```

Karta z przyciskiem otwierającym formularz (`TrescWiadomosci.razor`):

```razor
@* Karty-formularze z wyników narzędzi, pod nimi tekst wiadomości. *@
@foreach (var karta in Karty(Message, Magazyn, Uzytkownik))
{
    <div @key="karta.Id">
        <PolaKlienta Karta="karta" />
        <DxButton Text="Otwórz formularz" Click="@(() => Otworz(karta))" />
    </div>
}
<div style="white-space:pre-wrap">@Message.Text</div>

@code {
    [Parameter] public BlazorChatMessage Message { get; set; } = default!;
    [Parameter] public MagazynKart Magazyn { get; set; } = default!;
    [Parameter] public object? Uzytkownik { get; set; }
    [Parameter] public Action<KartaKlienta> Otworz { get; set; } = default!;

    public static IEnumerable<KartaKlienta> Karty(BlazorChatMessage m, MagazynKart magazyn, object? uzytkownik) =>
        m.FunctionCalls.Select(f => (object?)f.Result?.Result)
            .Concat(m.Contents.OfType<Microsoft.Extensions.AI.FunctionResultContent>().Select(c => c.Result))
            .Select(w => magazyn.Znajdz(IdKarty.ZWyniku(w), uzytkownik))
            .OfType<KartaKlienta>().Where(k => !k.DoZatwierdzenia).Distinct();
}
```

Ten szablon zastępuje domyślny wygląd treści, więc Markdown w odpowiedziach pokaże się jako zwykły tekst. Jeśli go potrzebujesz, dodaj własne renderowanie z czyszczeniem HTML.

Karta do zatwierdzenia (`ZatwierdzanieKart.razor`):

```razor
@foreach (var zadanie in Message.ToolApprovalRequests)
{
    var karta = Magazyn.Znajdz(IdKarty.ZArgumentow(zadanie.Arguments!), Uzytkownik);
    <div @key="zadanie.RequestId">
        @if (karta is null)
        {
            <p>Karta wygasła. Poproś asystenta o nową.</p>
        }
        else
        {
            <PolaKlienta Karta="karta" Edytowalne="@(zadanie.State == AIChatToolApprovalState.Pending)" />
        }
        @if (zadanie.State == AIChatToolApprovalState.Pending)
        {
            <DxButton Text="Zapisz" Enabled="@(karta is { Poprawna: true })" Click="@(() => Zatwierdz(karta!, zadanie))" />
            <DxButton Text="Anuluj" RenderStyle="ButtonRenderStyle.Secondary" Click="@(() => Odrzuc(karta, zadanie))" />
        }
        else
        {
            <p>@(karta?.Stan == StanKarty.Wykonana ? "Zapisano." : "Nie zapisano.")</p>
        }
    </div>
}

@code {
    [CascadingParameter] public IAIChat Chat { get; set; } = default!;
    [Parameter] public BlazorChatMessage Message { get; set; } = default!;
    [Parameter] public MagazynKart Magazyn { get; set; } = default!;
    [Parameter] public object? Uzytkownik { get; set; }

    async Task Zatwierdz(KartaKlienta karta, AIChatToolApprovalRequest zadanie)
    {
        // Najpierw decyzja w karcie, potem wznowienie asystenta.
        if (!karta.Przejdz(StanKarty.Szkic, StanKarty.Zatwierdzona)) return;
        await Chat.ApproveRequestAsync(zadanie);
    }

    async Task Odrzuc(KartaKlienta? karta, AIChatToolApprovalRequest zadanie)
    {
        karta?.Przejdz(StanKarty.Szkic, StanKarty.Odrzucona);
        await Chat.RejectRequestAsync(zadanie, "The user rejected the operation.");
    }
}
```

Kliknięcie najpierw ustawia w karcie stan `Zatwierdzona`, a dopiero potem wywołuje `ApproveRequestAsync`. Narzędzie zapisuje tylko kartę w tym stanie.

Fabryki szablonów:

```csharp
using DevExpress.AIIntegration.Blazor.Chat;
using Microsoft.AspNetCore.Components;

namespace Demo;

public static class Szablony
{
    public static RenderFragment<BlazorChatMessage> Tresc(MagazynKart magazyn, object? uzytkownik, Action<KartaKlienta> otworz) =>
        wiadomosc => b =>
        {
            b.OpenComponent<TrescWiadomosci>(0);
            b.AddAttribute(1, nameof(TrescWiadomosci.Message), wiadomosc);
            b.AddAttribute(2, nameof(TrescWiadomosci.Magazyn), magazyn);
            b.AddAttribute(3, nameof(TrescWiadomosci.Uzytkownik), uzytkownik);
            b.AddAttribute(4, nameof(TrescWiadomosci.Otworz), otworz);
            b.CloseComponent();
        };

    public static RenderFragment<BlazorChatMessage> Zatwierdzanie(MagazynKart magazyn, object? uzytkownik) =>
        wiadomosc => b =>
        {
            b.OpenComponent<ZatwierdzanieKart>(0);
            b.AddAttribute(1, nameof(ZatwierdzanieKart.Message), wiadomosc);
            b.AddAttribute(2, nameof(ZatwierdzanieKart.Magazyn), magazyn);
            b.AddAttribute(3, nameof(ZatwierdzanieKart.Uzytkownik), uzytkownik);
            b.CloseComponent();
        };

    /// <summary>Wiadomość z samym wynikiem narzędzia jest domyślnie ukryta.</summary>
    public static void PokazWiadomosciZKartami(IEnumerable<BlazorChatMessage> wiadomosci, MagazynKart magazyn, object? uzytkownik)
    {
        var pokazane = wiadomosci.Where(w => w.Visible ?? (!string.IsNullOrEmpty(w.Text) || w.ToolApprovalRequests.Count > 0))
            .SelectMany(w => TrescWiadomosci.Karty(w, magazyn, uzytkownik)).ToHashSet();
        foreach (var w in wiadomosci.Where(w => w.Visible is null))
            if (TrescWiadomosci.Karty(w, magazyn, uzytkownik).Count(pokazane.Add) > 0) w.Visible = true;
    }
}
```

## Krok 6. Podłącz szablony do czatu

```csharp
using DevExpress.AIIntegration.Blazor.Chat;
using DevExpress.AIIntegration.Chat;
using DevExpress.ExpressApp.AI.Blazor.Components.Models;
using DevExpress.ExpressApp.AI.Blazor.Controllers;
using DevExpress.ExpressApp.Security;
using Microsoft.AspNetCore.Components;

namespace Demo;

public class AsystentController : BlazorAIAssistantController
{
    protected override DxAIChatModel CreateAIAssistant()
    {
        var czat = base.CreateAIAssistant();
        var magazyn = (MagazynKart)Application.ServiceProvider.GetService(typeof(MagazynKart))!;
        var uzytkownik = (Application.Security as ISecurityStrategyBase)?.UserId;

        czat.VisibleContentType = AIChatVisibleContentTypes.All;
        czat.ToolApprovalResponseMode = AIChatToolApprovalResponseMode.Manual;
        czat.AlwaysApproveButtonVisible = false;
        czat.MessageContentTemplate = Szablony.Tresc(magazyn, uzytkownik, k => ZapisKlienta.OtworzFormularz(Application, k));
        czat.ToolApprovalContentTemplate = Szablony.Zatwierdzanie(magazyn, uzytkownik);

        var poprzednia = czat.ResponseReceived;
        czat.ResponseReceived = EventCallback.Factory.Create<ResponseReceivedEventArgs>(Application, async e =>
        {
            await poprzednia.InvokeAsync(e);
            Szablony.PokazWiadomosciZKartami(e.Messages, magazyn, uzytkownik);
        });
        return czat;
    }
}
```

`ToolApprovalResponseMode = Manual` i `AlwaysApproveButtonVisible = false` sprawiają, że o każdym zapisie użytkownik decyduje osobno.

## Wynik

Zrzuty pochodzą z aplikacji, z której uprościłem przykład, uruchomionej na wymyślonych danych. Dlatego nazwy narzędzi i pól są inne niż w kodzie, napisy są w innym języku, a wartości zakryłem. Niebieskie i czerwone numery zaznaczają kolejność czynności.

![Karta nowego klienta w czacie: wypełnione pola i przycisk otwierający formularz](/assets/images/xaf-ai-formularze-karta.png)

*(1) wiadomość z danymi, (2) pola wypełnione przez model, (3) „Otwórz formularz”.*

![DetailView otwarty z karty, z przeniesionymi wartościami](/assets/images/xaf-ai-formularze-okno.png)

*`DetailView` z niezapisanym rekordem.*

![Karta nowego kontaktu z przyciskami zapisu i anulowania](/assets/images/xaf-ai-formularze-zatwierdzenie.png)

*Karta do zatwierdzenia: (1) typ, (2) wartość, (3) „Zapisz”, (4) „Anuluj”.*

## Sprawdź przed wdrożeniem

- Każde polecenie 10 razy, w nowej rozmowie: sam „formularz”, formularz z tekstu, zapis z zatwierdzeniem.
- Podwójne kliknięcie, anulowanie, powrót do rozmowy, użytkownik bez prawa tworzenia.
- Reguły i uprawnienia sprawdza kod przy zapisie, nie tylko przycisk na karcie.

## Rozwiązywanie problemów

| Objaw | Co sprawdzić |
|---|---|
| Model pyta o dane zamiast pokazać formularz | Opis narzędzia: kiedy wywołać je bez wartości. Czy wszystkie parametry są opcjonalne. |
| Po `PrzygotujKlienta` nic nie widać | Wynik musi kazać od razu wywołać `ZatwierdzKarte`. |
| Karta z wyniku narzędzia się nie pojawia | Wiadomość z samym wynikiem jest ukryta. Zobacz `PokazWiadomosciZKartami` i `VisibleContentType`. |
| Wyjątek przy budowaniu klienta | Kolejność `UseDXTools()`, potem `UseFunctionInvocation()`. |
| Błędy wątku przy otwieraniu okien lub dostępie do danych z narzędzia | Narzędzie może działać poza wątkiem interfejsu. Zobacz `WWatkuUI`. |
| „Karta wygasła” po powrocie | Karty żyją w pamięci sesji. Poproś o nową. |

## A WinForms?

Komponenty Razor i narzędzia zostają te same. `AIChatControl` przyjmuje je przez `SetMessageContentTemplate` i `SetToolApprovalContentTemplate`. Potrzebujesz pakietu `DevExpress.ExpressApp.AI.Win` 26.2.3, rejestracji `MagazynKart` w usługach aplikacji i rejestracji klienta czatu po stronie Windows.

```csharp
using DevExpress.AIIntegration.Blazor.Chat;
using DevExpress.AIIntegration.Chat;
using DevExpress.AIIntegration.WinForms.Chat;
using DevExpress.ExpressApp.AI.Win;
using DevExpress.ExpressApp.Security;
using DevExpress.Utils;
using Demo;

public class AsystentWinController : DevExpress.ExpressApp.AI.Win.Controllers.WinAIAssistantController
{
    protected override AIChatControl CreateAIAssistant()
    {
        var czat = base.CreateAIAssistant();
        var magazyn = (MagazynKart)Application.ServiceProvider.GetService(typeof(MagazynKart))!;
        var uzytkownik = (Application.Security as ISecurityStrategyBase)?.UserId;

        czat.VisibleContentType = AIChatVisibleContentTypes.All;
        czat.ToolApprovalResponseMode = AIChatToolApprovalResponseMode.Manual;
        czat.AlwaysApproveButtonVisible = DefaultBoolean.False;
        czat.SetMessageContentTemplate(Szablony.Tresc(magazyn, uzytkownik, k => ZapisKlienta.OtworzFormularz(Application, k)));
        czat.SetToolApprovalContentTemplate(Szablony.Zatwierdzanie(magazyn, uzytkownik));
        czat.ResponseReceived += (_, e) => Szablony.PokazWiadomosciZKartami(e.Messages, magazyn, uzytkownik);
        return czat;
    }
}
```

Formularz w wąskim panelu bywa ucięty, więc sprawdź karty w działającym kliencie.

## Zobacz też

- [AI Tool Calling (Blazor)](https://docs.devexpress.com/Blazor/405972/ai-powered-extensions/ai-chat-component/ai-chat-tool-calling#tool-approval): zatwierdzanie narzędzi.
- [Tool Calling](https://docs.devexpress.com/CoreLibraries/405585/ai-integration/ai-tool-calling#define-tools): `AIIntegrationTool` i pisanie narzędzi.
- [BlazorChatMessage.ToolApprovalRequests](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.BlazorChatMessage.ToolApprovalRequests)
- [DxAIChat.MessageContentTemplate](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.MessageContentTemplate)
- [DxAIChat.AlwaysApproveButtonVisible](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.AlwaysApproveButtonVisible)
- [AI Chat Control (WinForms)](https://docs.devexpress.com/WindowsForms/405218/ai-powered-extensions/ai-chat-control)
- [AI-powered Features in XAF](https://docs.devexpress.com/eXpressAppFramework/405898/ai-module/ai-module-overview)
- [Smart Paste](https://docs.devexpress.com/eXpressAppFramework/405991/ai-module/smart-paste): wbudowany sposób wypełniania formularza z wklejonego tekstu.
