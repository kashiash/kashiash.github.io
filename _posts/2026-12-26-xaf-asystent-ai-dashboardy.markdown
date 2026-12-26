---
layout: post
title: "Jak dodać do XAF Blazor dashboardy, które buduje asystent AI"
description: "Użytkownik pisze „zrób mi dashboard floty”, a asystent otwiera DashboardView z listami, które filtrują się nawzajem. Szukanie powiązań w metadanych, narzędzie dla modelu, budowa widoku, filtry i błędy z pierwszej wersji."
date: 2026-12-26
categories: xaf blazor devexpress ai
---

<!-- DO UZUPEŁNIENIA 1: obrazek nagłówkowy /assets/images/xaf-ai-dashboardy.png, bez prawdziwych danych -->

Użytkownik pisze „zrób mi dashboard: pojazdy, a obok polisy i koszty”. Otwiera się karta z trzema listami. Kliknięcie pojazdu zostawia na pozostałych tylko jego polisy i koszty.

W kodzie nie ma przygotowanego dashboardu floty. Asystent składa widok z dowolnych tabel, które są ze sobą powiązane.

## Problem

`DashboardView` w XAF robi się w projektancie modelu. Programista wybiera widoki, ustawia układ i pisze kontroler, który przekazuje zaznaczenie. Każde nowe zestawienie to kolejne zlecenie dla programisty.

Asystent AI w XAF tego nie załatwia. Zmierzyłem to przed rozpoczęciem pracy: w 46 próbach utworzenia lub zmiany dashboardu ani razu nie powstały powiązane listy. Model znajdował przycisk o podobnej nazwie i prosił o zgodę na jego kliknięcie.

Drugi kłopot jest groźniejszy. Gdy model sam zgaduje, jak łączą się tabele, wynik wygląda wiarygodnie, a pokazuje cudze rekordy.

## Co widzi użytkownik

| Użytkownik pisze | Co się dzieje |
|---|---|
| „Zrób mi dashboard: pojazdy, polisy i koszty” | otwiera się nowa karta |
| „Jak zrobić dashboard?” | asystent odpowiada, nic nie powstaje |
| „Zrób dashboard: klienci i ich faktury” | pada pytanie: nabywca czy płatnik? |

Jedno kliknięcie zaznacza wiersz, dwuklik otwiera rekord. Bez zaznaczenia listy zależne są puste.

## Architektura

Model wybiera tabele. Resztę wylicza kod.

```text
wiadomość → zgoda na utworzenie → model → narzędzie CreateDashboard
                                               │
                          szukanie powiązań w metadanych i kontrola praw
                             │                 │                 │
                        brak drogi        kilka dróg         jedna droga
                        status=error      status=choice          │
                                                         DashboardView w nowej karcie
                                                                 │
                                                     kontroler filtruje listy
```

Przykład składa się z pięciu plików: `Relations.cs`, `Store.cs`, `Tools.cs`, `Views.cs` i `Link.cs`. **Kompiluje się z XAF 26.2.3 i .NET 10.** Szukanie powiązań uruchomiłem na XPO i EF Core (baza InMemory). Pozostałe pliki to uproszczona wersja kodu z mojej aplikacji i w tej postaci sprawdziłem tylko ich kompilację.

Pakiety: `DevExpress.ExpressApp.AI.Blazor`, `DevExpress.ExpressApp.Blazor`, `DevExpress.ExpressApp.Xpo` i `DevExpress.Persistent.BaseImpl.Xpo`. Potrzebujesz też działającego asystenta z `IChatClient` i systemu uprawnień XAF. Moduł AI ma w DevExpress status CTP, więc po aktualizacji sprawdź nazwy klas.

## Krok 1. Dane do przykładu

```csharp
using DevExpress.Persistent.BaseImpl;
using DevExpress.Xpo;

namespace Demo;

public class Vehicle(Session session) : BaseObject(session)
{
    string number = "";
    public string Number { get => number; set => SetPropertyValue(nameof(Number), ref number, value); }
}

public class Policy(Session session) : BaseObject(session)
{
    Vehicle? vehicle;
    DateTime endsOn;
    public Vehicle? Vehicle { get => vehicle; set => SetPropertyValue(nameof(Vehicle), ref vehicle, value); }
    public DateTime EndsOn { get => endsOn; set => SetPropertyValue(nameof(EndsOn), ref endsOn, value); }
}

public class Cost(Session session) : BaseObject(session)
{
    Vehicle? vehicle;
    decimal amount;
    public Vehicle? Vehicle { get => vehicle; set => SetPropertyValue(nameof(Vehicle), ref vehicle, value); }
    public decimal Amount { get => amount; set => SetPropertyValue(nameof(Amount), ref amount, value); }
}
```

Każda klasa potrzebuje listy w modelu aplikacji, na przykład przez `[DefaultClassOptions]`.

## Krok 2. Szukanie powiązań

Ścieżka zawsze zaczyna się w tabeli zależnej. Dla polis to `Vehicle`, dla pozycji faktury `Invoice.Buyer`. Dzięki temu zamienia się wprost na kryterium listy.

```csharp
using DevExpress.Data.Filtering;
using DevExpress.ExpressApp.DC;
using DevExpress.ExpressApp.Security;

namespace Demo;

/// <summary>Selecting a record of Main filters the list of Dependent. The path always starts in Dependent.</summary>
public sealed record Relation(ITypeInfo Main, ITypeInfo Dependent, IReadOnlyList<IMemberInfo> Steps)
{
    public string Path => string.Join('.', Steps.Select(step => step.Name));

    /// <summary>No selection means an empty list, never the whole table.</summary>
    public static CriteriaOperator Nothing => CriteriaOperator.Parse("1 = 0");

    public CriteriaOperator ToCriteria(IReadOnlyCollection<object> keys) => keys.Count == 0
        ? Nothing
        : new InOperator($"{Path}.{Main.KeyMember.Name}", keys);
}

public static class RelationFinder
{
    // Longer paths connect everything with everything.
    const int MaxSteps = 3;

    public static List<Relation> Find(ITypeInfo main, ITypeInfo dependent)
    {
        var found = new List<Relation>();
        Walk(dependent, []);
        return [.. found.OrderBy(relation => relation.Steps.Count).ThenBy(relation => relation.Path, StringComparer.Ordinal)];

        void Walk(ITypeInfo owner, IMemberInfo[] steps)
        {
            foreach (var member in owner.Members.Where(IsReference))
            {
                var target = member.MemberTypeInfo;
                IMemberInfo[] path = [.. steps, member];
                if (SameTable(target, main))
                    found.Add(new Relation(main, dependent, path));
                // "Created by" links every table with every other one, so a user account is never a passage.
                else if (path.Length < MaxSteps && !typeof(ISecurityUser).IsAssignableFrom(target.Type)
                    && path.All(step => !SameTable(step.Owner, target)))
                    Walk(target, path);
            }
        }
    }

    /// <summary>The path we may take without asking. Null: the user decides.</summary>
    public static Relation? Obvious(IReadOnlyList<Relation> candidates)
    {
        if (candidates.Count == 1)
            return candidates[0];
        var direct = candidates.Where(relation => relation.Steps.Count == 1).ToList();
        return direct.Count == 1 ? direct[0] : null;
    }

    static bool IsReference(IMemberInfo member) =>
        member is { IsPublic: true, IsPersistent: true, IsList: false } && member.MemberTypeInfo is { IsPersistent: true };

    static bool SameTable(ITypeInfo first, ITypeInfo second) =>
        first.Type.IsAssignableFrom(second.Type) || second.Type.IsAssignableFrom(first.Type);
}
```

Dla klas z przykładu i dla faktury z dwoma polami klienta wynik jest taki:

```text
Vehicle -> Policy:        [Vehicle]                       bez pytania
Customer -> Invoice:      [Buyer, Payer]                  pytanie do użytkownika
Customer -> InvoiceLine:  [Invoice.Buyer, Invoice.Payer]  pytanie do użytkownika
Vehicle -> Invoice:       []                              brak powiązania
```

Skąd te reguły:

- **Najwyżej 3 odcinki.** Przy dłuższych drogach prawie każda tabela łączy się z każdą.
- **Konto użytkownika nie jest przejściem.** Pole „kto utworzył” ma większość tabel i połączyłoby je wszystkie.
- **Nazwa klucza z metadanych.** W XPO to zwykle `Oid`, w EF Core `ID`, a w starszych tabelach bywa inaczej.
- **Samo `VehicleId` bez nawigacji nie jest powiązaniem.** Program nie wie, do której tabeli prowadzi ten numer.

W dużym modelu dołóż jeszcze trzy rzeczy: kolekcje wiele do wielu, własne wiersze rekordu oznaczone `[Aggregated]` (pozycje faktury, o które nie warto pytać) i role. Role to sytuacja, w której klient występuje w jednej tabeli kilka razy. Wtedy nawet jedyna bezpośrednia droga może nie być tą, o którą chodzi.

## Krok 3. Zgoda na utworzenie

Instrukcja dla modelu „twórz tylko na polecenie” nie daje gwarancji. Zgodę ustala kod na podstawie ostatniej wiadomości użytkownika.

```csharp
using System.Runtime.CompilerServices;
using System.Text.RegularExpressions;
using DevExpress.ExpressApp;

namespace Demo;

/// <summary>One list. The first panel has no relation: it is the main list.</summary>
public sealed record Panel(Type Entity, Relation? Relation)
{
    public string Id => Entity.Name;
}

public sealed record Dashboard(string Id, string Title, IReadOnlyList<Panel> Panels)
{
    public const string IdPrefix = "AssistantDashboard_";
    public static string NewId() => IdPrefix + Guid.NewGuid().ToString("N");
}

/// <summary>Dashboards of one XafApplication, that is of one Blazor circuit.</summary>
public sealed class DashboardStore
{
    static readonly ConditionalWeakTable<XafApplication, DashboardStore> Stores = new();
    readonly Dictionary<string, Dashboard> dashboards = new(StringComparer.Ordinal);

    public static DashboardStore Of(XafApplication application) => Stores.GetOrCreateValue(application);

    public bool MayCreate { get; private set; }

    /// <summary>Call it with the last user message, before the model gets it.</summary>
    public void ReadConsent(string userMessage) => MayCreate = DashboardPhrase.AsksToCreate(userMessage);

    /// <summary>One command creates one dashboard.</summary>
    public void UseConsent() => MayCreate = false;

    public void Save(Dashboard dashboard) => dashboards[dashboard.Id] = dashboard;
    public void Forget(Dashboard dashboard) => dashboards.Remove(dashboard.Id);
    public Dashboard? Find(string? id) => id != null && dashboards.TryGetValue(id, out var found) ? found : null;
}

public static partial class DashboardPhrase
{
    /// <summary>"Zrób mi dashboard floty" creates one. "Jak zrobić dashboard?" and "Otwórz pulpit" do not.</summary>
    public static bool AsksToCreate(string text) => Command().IsMatch(text) && !Question().IsMatch(text);

    [GeneratedRegex(@"\b(zrób|utwórz|stwórz|zbuduj)\b(\s+\p{L}+){0,3}\s+(dashboard|pulpit)", RegexOptions.IgnoreCase)]
    private static partial Regex Command();

    [GeneratedRegex(@"^\s*(jak|gdzie|kiedy)\b", RegexOptions.IgnoreCase)]
    private static partial Regex Question();
}
```

`ReadConsent` wywołaj w miejscu, przez które przechodzi rozmowa, zanim wiadomość trafi do modelu. U mnie jest to dostawca odpowiedzi czatu.

Wyrażenie regularne wystarcza na początek. W swojej aplikacji zdejmuję też polskie znaki i liczę odległość Levenshteina, bo użytkownicy piszą „dashbord” i dyktują „dasz bord”. Zgodą jest tam również „tak” po propozycji asystenta oraz krótka odpowiedź na pytanie o powiązanie. W tym przykładzie po `status=choice` użytkownik musi powtórzyć polecenie. Zapamiętaj zadane pytanie, jeśli chcesz tego uniknąć.

## Krok 4. Narzędzie dla modelu

```csharp
using System.ComponentModel;
using System.Text.Json;
using DevExpress.AIIntegration;
using DevExpress.ExpressApp;
using DevExpress.ExpressApp.AI.Controllers;
using DevExpress.ExpressApp.Blazor;
using DevExpress.ExpressApp.DC;
using DevExpress.ExpressApp.Editors;
using DevExpress.ExpressApp.Security;

namespace Demo;

public sealed class DashboardAIToolsController : AIToolsControllerBase
{
    [AIIntegrationTool]
    [Description("Creates a dashboard in a new tab: a main list and 1-3 lists filtered by its selection. "
        + "Use it ONLY when the user clearly asks for a dashboard. Pass tables only; the program finds the relations. "
        + "status=choice: ask the user about all relations in one message, then call again with paths. "
        + "Say the dashboard is ready only after status=opened.")]
    public async Task<string> CreateDashboard(
        [Description("Short title.")] string title,
        [Description("Class name of the main list, e.g. Vehicle.")] string mainEntity,
        [Description("Class names of the dependent lists, e.g. Policy, Cost.")] string[] dependents,
        [Description("Paths chosen by the user, written as Invoice:Payer. Omit on the first call.")] string[]? paths = null)
    {
        var result = "";
        // A tool call may arrive on another thread, and views belong to the Blazor circuit.
        await ((BlazorApplication)Application).InvokeAsync(() =>
        {
            result = Create(title, mainEntity, dependents, paths ?? []);
            return Task.CompletedTask;
        });
        return result;
    }

    string Create(string title, string mainEntity, string[] dependents, string[] paths)
    {
        var store = DashboardStore.Of(Application);
        if (!store.MayCreate)
            return Error("The user did not ask for a dashboard. Answer the question and offer one.");
        if (dependents.Length is 0 or > 3 || dependents.Append(mainEntity).Distinct().Count() != dependents.Length + 1)
            return Error("Pass 1 to 3 different dependent lists.");
        if (Resolve(mainEntity) is not { } main)
            return Unknown(mainEntity);

        var panels = new List<Panel> { new(main.Type, null) };
        var choices = new List<object>();
        foreach (var name in dependents)
        {
            if (Resolve(name) is not { } dependent)
                return Unknown(name);
            var candidates = RelationFinder.Find(main, dependent).Where(CanRead).ToList();
            if (candidates.Count == 0)
                return Error($"{name} is not related to {mainEntity}. Suggest another table.");
            var chosen = candidates.FirstOrDefault(relation => paths.Contains($"{name}:{relation.Path}")) ?? RelationFinder.Obvious(candidates);
            if (chosen != null)
                panels.Add(new(dependent.Type, chosen));
            else
                choices.Add(new { entity = name, candidates = candidates.Select(relation => new { path = relation.Path, caption = Caption(relation) }) });
        }
        // All doubts at once, so the user answers one question instead of three.
        if (choices.Count > 0)
            return Json(new { status = "choice", choices });

        var dashboard = new Dashboard(Dashboard.NewId(), title, panels);
        store.Save(dashboard);
        var view = DashboardViews.Create(Application, dashboard);
        Application.ShowViewStrategy.ShowView(new ShowViewParameters(view) { TargetWindow = TargetWindow.NewWindow },
            new ShowViewSource(Application.MainWindow, null));
        // The tab limit can stop XAF without an exception, so check what is really there.
        if (view.Items.OfType<DashboardViewItem>().Count(item => item.InnerView is ListView) != panels.Count)
        {
            store.Forget(dashboard);
            return Error("The program did not show the dashboard. Ask the user to close some tabs.");
        }
        store.UseConsent();
        return Json(new { status = "opened", title, panels = panels.Select(panel => new { entity = panel.Id, path = panel.Relation?.Path }) });
    }

    ITypeInfo? Resolve(string name) => XafTypesInfo.Instance.PersistentTypes.FirstOrDefault(info =>
        info.Name == name && Application.Model.BOModel.GetClass(info.Type)?.DefaultListView != null
        && info.Members.Any(member => member is { IsPublic: true, IsPersistent: true, IsList: false } && CanRead(info, member)));

    bool CanRead(Relation relation) => relation.Steps.All(step => CanRead(step.Owner, step));

    // Asked about a type alone, XAF may say yes although the role can read none of its fields.
    bool CanRead(ITypeInfo type, IMemberInfo member)
    {
        using var space = Application.CreateObjectSpace(type.Type);
        return Application.Security is IRequestSecurityStrategy security && security.CanRead(type.Type, space, member.Name);
    }

    string Caption(Relation relation) => string.Join(" → ", relation.Steps.Select(step =>
        Application.Model.BOModel.GetClass(step.Owner.Type)?.FindMember(step.Name)?.Caption ?? step.Name));

    static string Unknown(string name) => Error($"There is no table {name} that this user can open.");

    static string Error(string message) => Json(new { status = "error", message });

    static string Json(object value) => JsonSerializer.Serialize(value);
}
```

Dwa miejsca w tym kodzie biorą się z konkretnych błędów:

- **Wszystkie pytania naraz.** Pętla zbiera niejasne powiązania do `choices` i dopiero na końcu zwraca odpowiedź.
- **Liczenie list po otwarciu.** Przy limicie kart XAF nie otwiera widoku i nie rzuca wyjątku. Bez tej kontroli asystent napisze „gotowe”, a karty nie będzie.

O prawo do odczytu pytaj dla pola. Dla samego typu XAF potrafi odpowiedzieć „tak”, choć rola nie widzi żadnego jego pola.

## Krok 5. Budowa DashboardView

```csharp
using DevExpress.ExpressApp;
using DevExpress.ExpressApp.Editors;
using DevExpress.ExpressApp.Layout;
using DevExpress.ExpressApp.Model;
using DevExpress.ExpressApp.Model.Core;

namespace Demo;

public static class DashboardViews
{
    public static DashboardView Create(XafApplication application, Dashboard dashboard) =>
        new(BuildModel(application, dashboard), application.CreateObjectSpace(), application, true);

    static IModelDashboardView BuildModel(XafApplication application, Dashboard dashboard)
    {
        // A node added to Application.Model would be saved in the settings of the user, so the layout gets its own empty model.
        var model = (IModelApplication)((ModelNode)application.Model).CreatorInstance.CreateModelApplication();
        ((IModelSources)model).EditorDescriptors = ((IModelSources)application.Model).EditorDescriptors;
        // XAF looks for the class of a panel in the model the view belongs to.
        var panelItem = application.Model.ViewItems.First(item => typeof(DashboardViewItem).IsAssignableFrom(item.DefaultItemType));
        model.AddNode<IModelRegisteredViewItems>("ViewItems").AddNode<IModelRegisteredViewItem>(panelItem.Name).DefaultItemType = panelItem.DefaultItemType;

        var view = model.AddNode<IModelViews>("Views").AddNode<IModelDashboardView>(dashboard.Id);
        view.Caption = dashboard.Title;
        var items = view.AddNode<IModelViewItems>("Items");
        var root = AddGroup(view.AddNode<IModelViewLayout>("Layout"), "Main", FlowDirection.Horizontal, 0);
        var others = AddGroup(root, "Dependents", FlowDirection.Vertical, 1);
        for (var index = 0; index < dashboard.Panels.Count; index++)
        {
            var panel = dashboard.Panels[index];
            var item = items.AddNode<IModelDashboardViewItem>(panel.Id);
            item.Caption = application.Model.BOModel.GetClass(panel.Entity).Caption;
            var cell = (index == 0 ? root : others).AddNode<IModelLayoutViewItem>(panel.Id);
            cell.ViewItem = item;
            cell.Index = index;
            cell.ShowCaption = true;
        }
        return view;
    }

    static IModelLayoutGroup AddGroup(IModelNode parent, string id, FlowDirection direction, int index)
    {
        var group = parent.AddNode<IModelLayoutGroup>(id);
        group.Direction = direction;
        group.ShowCaption = false;
        group.Index = index;
        group.RelativeSize = 50;
        return group;
    }
}
```

Układ powstaje w osobnym, pustym modelu. Węzeł dodany do `Application.Model` trafiłby do ustawień użytkownika w bazie i zostałby tam na stałe.

Każdy dashboard ma własny identyfikator widoku z `Guid`. Przy wspólnym identyfikatorze XAF potraktowałby drugi dashboard jak ten sam widok.

## Krok 6. Współpraca list

```csharp
using DevExpress.ExpressApp;
using DevExpress.ExpressApp.Blazor;
using DevExpress.ExpressApp.Blazor.Editors;
using DevExpress.ExpressApp.Blazor.SystemModule;
using DevExpress.ExpressApp.Editors;

namespace Demo;

/// <summary>Puts the lists on the dashboard and filters the dependent ones by the selection.</summary>
public sealed class DashboardLinkController : ViewController<DashboardView>
{
    // Our own key: the saved filter and other criteria of the list stay untouched.
    const string CriteriaKey = "AssistantDashboard";
    const int MaxSelected = 200;
    readonly List<(Panel Panel, ListView List)> lists = [];

    protected override void OnActivated()
    {
        base.OnActivated();
        if (DashboardStore.Of(Application).Find(View.Id) is not { } dashboard)
            return;
        foreach (var panel in dashboard.Panels)
            lists.Add((panel, Place(panel, (DashboardViewItem)View.FindItem(panel.Id))));
    }

    ListView Place(Panel panel, DashboardViewItem item)
    {
        var space = Application.CreateObjectSpace(panel.Entity);
        var model = Application.Model.BOModel.GetClass(panel.Entity).DefaultListView;
        var source = Application.CreateCollectionSource(space, panel.Entity, model.Id);
        // Set before the list exists, so a dependent list never reads the whole table.
        if (panel.Relation != null)
            source.Criteria[CriteriaKey] = Relation.Nothing;
        var list = Application.CreateListView(model, source, true);
        ((IFrameContainer)item).InitializeFrame();
        item.Frame.SetView(list);
        list.SelectionChanged += OnSelectionChanged;
        // Work on the dashboard must not change the columns of the ordinary list.
        list.ModelSaving += (_, args) => args.Cancel = true;
        // One click selects, a double click opens the record.
        if (list.Editor is DxGridListEditorBase grid)
            grid.RowClickMode = RowClickMode.SelectOnSingleProcessOnDouble;
        return list;
    }

    void OnSelectionChanged(object? sender, EventArgs args)
    {
        var parent = lists.Single(entry => ReferenceEquals(entry.List, sender)).List;
        var selected = parent.SelectedObjects.Cast<object>().Take(MaxSelected + 1).ToList();
        if (selected.Count > MaxSelected)
        {
            Application.ShowViewStrategy.ShowMessage($"Zaznacz najwyżej {MaxSelected} rekordów.", InformationType.Warning);
            selected.Clear();
        }
        var keys = selected.Select(parent.ObjectSpace.GetKeyValue).ToList();
        foreach (var (panel, list) in lists)
            if (panel.Relation is { } relation && relation.Main.Type == parent.ObjectTypeInfo.Type)
                list.CollectionSource.Criteria[CriteriaKey] = relation.ToCriteria(keys);
    }

    protected override void OnDeactivated()
    {
        foreach (var (_, list) in lists)
            list.SelectionChanged -= OnSelectionChanged;
        lists.Clear();
        base.OnDeactivated();
    }
}

/// <summary>F5 and "Back": the address points to a view that is not in the application model.</summary>
public sealed class DashboardShortcutController : WindowController
{
    ProcessViewShortcutController? shortcuts;

    public DashboardShortcutController() => TargetWindowType = WindowType.Main;

    protected override void OnActivated()
    {
        base.OnActivated();
        shortcuts = Frame.GetController<ProcessViewShortcutController>();
        if (shortcuts != null)
            shortcuts.CustomProcessShortcut += OnShortcut;
    }

    void OnShortcut(object? sender, CustomProcessShortcutEventArgs args)
    {
        if (args.Shortcut.ViewId?.StartsWith(Dashboard.IdPrefix, StringComparison.Ordinal) != true)
            return;
        args.Handled = true;
        if (Window is BlazorWindow main && main.FindWindowByViewShortcut(args.Shortcut.ToString()) is { } tab)
            main.SetActiveWindow(tab);
        else
            Application.ShowViewStrategy.ShowMessage("Ten dashboard działał do końca poprzedniej sesji.", InformationType.Info);
    }

    protected override void OnDeactivated()
    {
        if (shortcuts != null)
            shortcuts.CustomProcessShortcut -= OnShortcut;
        base.OnDeactivated();
    }
}
```

Warunek „nic” trafia do `CollectionSource`, zanim powstanie lista. W odwrotnej kolejności lista zależna zdąży wczytać całą tabelę.

Filtr ma własny klucz w `Criteria`. Nie używaj `Criteria.Clear()`, bo skasujesz warunki, które ustawiły inne kontrolery.

W tym przykładzie filtruje tylko lista główna. Łańcuch A → B → C wymaga jeszcze jednej kontroli: po przefiltrowaniu lista B nadal zgłasza zaznaczenie rekordów, których już nie pokazuje. Sprawdź je przez `IObjectSpace.IsObjectFitForCriteria`, zanim przekażesz klucze do C.

## Krok 7. Wykresy, kafelki i tabela przestawna

<!-- DO UZUPEŁNIENIA 2: cały rozdział. Kod i zrzuty dopiero po testach tej części: kafelki z liczbami, wykres w czasie, wykres podziału, tabela przestawna, kliknięcie słupka zawęża listę. -->

*Ten rozdział jest w przygotowaniu.*

## Błędy, które popełniłem

Pierwszą wersję sprawdziłem w przeglądarce jedenastoma poleceniami. Przeszło pięć. Testy na modelu były wtedy zielone.

**Asystent pytał o każdą listę osobno.** Kod odmawiał przy pierwszej niejasności, więc przy trzech listach padały trzy pytania. Teraz odpowiedź zawiera wszystkie wątpliwości.

**Zapisany filtr ukrył dane.** Zwykła lista zadań miała zapisany filtr „Dzisiejsze”. Na dashboardzie działał dalej i zadania zaznaczonego zlecenia znikały. Lista zależna musi startować bez zapisanego filtra. Sprawdź oba źródła: `FilterController.SetFilterAction` oraz `Filter` w modelu listy. Kod z tego wpisu tego nie robi.

**Listy jedna pod drugą nie mieściły się na ekranie.** Siatka główna miała około 850 pikseli wysokości i wypchnęła pozostałe poza widok. Układ obok siebie działa. Pionowy wymaga ograniczenia wysokości siatek w CSS.

**Asystent kończył na złej tabeli.** Wybrał koszty, które nie miały drogi do pojazdu. Odmowa zawiera teraz podobne tabele, które da się połączyć, i model ma spróbować jeszcze raz.

**Trzy tabele to za mało.** Test liczył listy i sprawdzał filtrowanie. Nie sprawdzał, czy ktoś chciałby na to patrzeć. Odbiorca oczekiwał liczb i wykresów, a dostał surowe siatki.

Po poprawkach przeszły testy automatyczne. Powtórki w przeglądarce jeszcze nie było.

<!-- DO UZUPEŁNIENIA 3: wynik powtórzonych 11 poleceń po poprawkach. -->

## Testy

**Na modelu.** Uruchom pełny model aplikacji z magazynem XPO w pamięci. Sprawdź wiersze, ale też zapytania: lista zależna nie może ani razu zapytać o całą tabelę. Każde jej zapytanie powinno mieć `In (…)` albo `1 = 0`.

**W przeglądarce.** Test wpisuje polecenie, czeka na odpowiedź i czyta ekran, a nie słowa asystenta. Klika dwa różne wiersze i porównuje listy. Gdy obie są puste, wynik jest nierozstrzygnięty.

Do poleceń, które tworzą dashboard, dołóż takie, które nie mogą go utworzyć: „Jak zrobić dashboard?”, „Otwórz pulpit”, „Pokaż koszty na wykresie”.

Zanim zaczniesz, puść te same polecenia na obecnej wersji asystenta. Będziesz mieć z czym porównać wynik.

## Kroki do powtórzenia u siebie

1. Zmierz, co asystent robi dziś z poleceniem „zrób mi dashboard”.
2. Dodaj `RelationFinder` i przetestuj go na swoich klasach: jedna droga, kilka, żadna.
3. Dodaj zgodę na utworzenie i podłącz ją przed modelem.
4. Dodaj narzędzie i trzy statusy: `opened`, `choice`, `error`.
5. Dodaj budowę widoku i kontroler, który filtruje listy.
6. Obsłuż F5: adres wskazuje widok, którego nie ma w modelu. Robi to `DashboardShortcutController`.
7. Porównaj kolumny i filtr zwykłych list przed próbą i po niej.
8. Sprawdź użytkownika z ograniczonymi prawami.
9. Powtórz polecenia z punktu 1 w przeglądarce i obejrzyj zrzuty.

Dashboard z tego wpisu żyje do końca sesji. Opis w rekordzie `Dashboard` da się zapisać jako JSON, ale przy otwieraniu trzeba od nowa sprawdzić tabele, ścieżki i prawa.

## Zobacz też

- [Wykresy w rozmowie z asystentem AI](/2026/12/24/xaf-asystent-ai-wykresy.html)
- [Formularze w asystencie AI](/2026/12/24/xaf-asystent-ai-formularze.html)
- [Moduł AI w XAF](https://docs.devexpress.com/eXpressAppFramework/405898/ai-module/ai-module-overview)
