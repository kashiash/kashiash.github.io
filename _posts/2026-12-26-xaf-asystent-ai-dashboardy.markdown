---
layout: post
title: "Jak dodać do XAF Blazor dashboardy, które buduje asystent AI"
description: "Użytkownik pisze „zrób mi dashboard floty”, a asystent otwiera DashboardView z listami i wykresami, które filtrują się nawzajem. Powiązania z metadanych, narzędzie dla modelu, wykresy, kliknięcie słupka i błędy z testów."
date: 2026-12-26
categories: xaf blazor devexpress ai
---

![Kliknięty słupek maja zawęża listę pojazdów i drugi wykres](/assets/images/xaf-ai-dashboardy.png)

Użytkownik pisze „zrób mi dashboard: pojazdy, ich koszty i wykres kosztów”. Otwiera się karta z listami i wykresami. Kliknięcie pojazdu zostawia tylko jego koszty, a kliknięcie słupka maja zostawia na liście pojazdy, które miały koszty w maju.

W kodzie nie ma przygotowanego dashboardu floty. Asystent składa widok z dowolnych tabel, które są ze sobą powiązane.

## Problem

`DashboardView` w XAF robi się w projektancie modelu. Programista wybiera widoki, ustawia układ i pisze kontroler, który przekazuje zaznaczenie. Każde nowe zestawienie to kolejne zlecenie dla programisty.

Asystent AI w XAF tego nie załatwia. Zmierzyłem to przed rozpoczęciem pracy: w 46 próbach utworzenia lub zmiany dashboardu ani razu nie powstały powiązane listy. Model znajdował przycisk o podobnej nazwie i prosił o zgodę na jego kliknięcie.

Drugi kłopot jest groźniejszy. Gdy model sam zgaduje, jak łączą się tabele, wynik wygląda wiarygodnie, a pokazuje cudze rekordy.

## Co widzi użytkownik

| Użytkownik pisze | Co się dzieje |
|---|---|
| „Zrób mi dashboard: pojazdy, polisy i koszty” | otwiera się nowa karta |
| „Zrób mi dashboard: pojazdy, koszty i wykres kosztów według miesiąca” | obok list pojawia się wykres |
| „Jak zrobić dashboard?” | asystent odpowiada, nic nie powstaje |
| „Zrób dashboard: klienci i ich faktury” | pada pytanie: nabywca czy płatnik? |

Jedno kliknięcie zaznacza wiersz, dwuklik otwiera rekord. Bez zaznaczenia listy zależne są puste, a wykresy pokazują całość. Drugie kliknięcie tego samego słupka cofa zawężenie.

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

Przykład składa się z ośmiu plików. Pięć tworzy dashboard z listami: `Relations.cs`, `Store.cs`, `Tools.cs`, `Views.cs` i `Link.cs`. Trzy dokładają wykresy: `Slices.cs`, `ChartState.cs` i `DashboardChart.razor`. **Całość kompiluje się z XAF 26.2.3 i .NET 10.**

Co uruchomiłem:

- szukanie powiązań na XPO i EF Core (baza InMemory),
- wykresy na osobnej stronie Blazor, z XPO InMemory i zmyślonymi danymi: sumy, kliknięcie słupka i cofnięcie.

Narzędzie, budowa widoku i kontroler to uproszczona wersja kodu z mojej aplikacji. W tej postaci sprawdziłem tylko ich kompilację. **Wykresy z tego wpisu działają na XPO.** W EF Core trzeba napisać zapytania grupujące inaczej.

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
    DateTime date;
    string category = "";
    public Vehicle? Vehicle { get => vehicle; set => SetPropertyValue(nameof(Vehicle), ref vehicle, value); }
    public decimal Amount { get => amount; set => SetPropertyValue(nameof(Amount), ref amount, value); }
    public DateTime Date { get => date; set => SetPropertyValue(nameof(Date), ref date, value); }
    public string Category { get => category; set => SetPropertyValue(nameof(Category), ref category, value); }
}
```

Każda klasa potrzebuje listy w modelu aplikacji, na przykład przez `[DefaultClassOptions]`.

## Krok 2. Szukanie powiązań

Ścieżka zawsze zaczyna się w tabeli zależnej. Dla polis to `Vehicle`, dla pozycji faktury `Invoice.Buyer`. Dzięki temu zamienia się wprost na kryterium listy.

```csharp
using DevExpress.Data.Filtering;
using DevExpress.ExpressApp.DC;
using DevExpress.ExpressApp.Security;
using DevExpress.Xpo;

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

    /// <summary>Dependent records whose main record meets the condition. XPO only.</summary>
    public CriteriaOperator WhereMain(CriteriaOperator main)
    {
        var key = Main.KeyMember.Name;
        return new JoinOperand(Main.Type.FullName, CriteriaOperator.And(new OperandProperty(key) == new OperandProperty($"^.{Path}.{key}"), main), Aggregate.Exists, null);
    }

    /// <summary>Main records that have at least one dependent record meeting the condition, e.g. vehicles with costs in May. XPO only.</summary>
    public CriteriaOperator WhereDependent(CriteriaOperator own)
    {
        var key = Main.KeyMember.Name;
        return new JoinOperand(Dependent.Type.FullName, CriteriaOperator.And(new OperandProperty($"{Path}.{key}") == new OperandProperty($"^.{key}"), own), Aggregate.Exists, null);
    }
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

/// <summary>One list, or a chart when Chart is set. The first panel has no relation: it is the main list.</summary>
public sealed record Panel(Type Entity, Relation? Relation, ChartSpec? Chart = null)
{
    public string Id => Chart == null ? Entity.Name : $"{Entity.Name}_{Chart.DateField ?? Chart.CategoryField}";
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
        + "Charts show sums and narrow the lists when clicked. "
        + "Use it ONLY when the user clearly asks for a dashboard. Pass tables only; the program finds the relations. "
        + "status=choice: ask the user about all relations in one message, then call again with paths. "
        + "Say the dashboard is ready only after status=opened.")]
    public async Task<string> CreateDashboard(
        [Description("Short title.")] string title,
        [Description("Class name of the main list, e.g. Vehicle.")] string mainEntity,
        [Description("Class names of the dependent lists, e.g. Policy, Cost.")] string[] dependents,
        [Description("Charts, written as Table:SumField:GroupField, e.g. Cost:Amount:Date or Cost:Amount:Category. A date gives months.")] string[]? charts = null,
        [Description("Paths chosen by the user, written as Invoice:Payer. Omit on the first call.")] string[]? paths = null)
    {
        var result = "";
        // A tool call may arrive on another thread, and views belong to the Blazor circuit.
        await ((BlazorApplication)Application).InvokeAsync(() =>
        {
            result = Create(title, mainEntity, dependents, charts ?? [], paths ?? []);
            return Task.CompletedTask;
        });
        return result;
    }

    string Create(string title, string mainEntity, string[] dependents, string[] charts, string[] paths)
    {
        var store = DashboardStore.Of(Application);
        if (!store.MayCreate)
            return Error("The user did not ask for a dashboard. Answer the question and offer one.");
        if (charts.Length > 2)
            return Error("Pass at most 2 charts.");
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

        foreach (var text in charts)
        {
            var parts = text.Split(':');
            var list = panels.Skip(1).FirstOrDefault(panel => panel.Entity.Name == parts[0]);
            if (parts.Length != 3 || list == null)
                return Error($"Chart {text}: use Table:SumField:GroupField and put the table in dependents too.");
            if (ChartOf(XafTypesInfo.Instance.FindTypeInfo(list.Entity), parts[1], parts[2]) is not { } chart)
                return Error($"Chart {text}: the sum needs a decimal field, the group a date or a text field, and the user must be allowed to read both.");
            panels.Add(list with { Chart = chart });
        }

        var dashboard = new Dashboard(Dashboard.NewId(), title, panels);
        store.Save(dashboard);
        var view = DashboardViews.Create(Application, dashboard);
        Application.ShowViewStrategy.ShowView(new ShowViewParameters(view) { TargetWindow = TargetWindow.NewWindow },
            new ShowViewSource(Application.MainWindow, null));
        // The tab limit can stop XAF without an exception, so check what is really there.
        if (view.Items.OfType<DashboardViewItem>().Count(item => item.InnerView is ListView) != panels.Count(panel => panel.Chart == null)
            || panels.Any(panel => panel.Chart != null && ChartState.Of(view.FindItem(panel.Id)) == null))
        {
            store.Forget(dashboard);
            return Error("The program did not show the dashboard. Ask the user to close some tabs.");
        }
        store.UseConsent();
        return Json(new { status = "opened", title, panels = panels.Select(panel => new { entity = panel.Id, path = panel.Relation?.Path }) });
    }

    ChartSpec? ChartOf(ITypeInfo type, string sum, string group)
    {
        if (type.FindMember(sum) is not { IsPersistent: true } measure || measure.MemberType != typeof(decimal) || !CanRead(type, measure)
            || type.FindMember(group) is not { IsPersistent: true } field || !CanRead(type, field))
            return null;
        var title = $"{CaptionOf(type, sum)}: {CaptionOf(type, group)}";
        var firstMonth = new DateTime(DateTime.Today.Year, DateTime.Today.Month, 1).AddMonths(-11);
        return field.MemberType == typeof(DateTime) ? new(title, sum, group, null, firstMonth, DateTime.Today)
            : field.MemberType == typeof(string) ? new(title, sum, null, group) : null;
    }

    string CaptionOf(ITypeInfo type, string member) => Application.Model.BOModel.GetClass(type.Type)?.FindMember(member)?.Caption ?? member;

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
using DevExpress.ExpressApp.Blazor.Editors;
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
        var registered = model.AddNode<IModelRegisteredViewItems>("ViewItems");
        Register<DashboardViewItem>(typeof(DashboardViewItem));
        // The registry may point to a base class that draws nothing, so name the Blazor class.
        Register<ControlViewItem>(typeof(BlazorControlViewItem));

        var view = model.AddNode<IModelViews>("Views").AddNode<IModelDashboardView>(dashboard.Id);
        view.Caption = dashboard.Title;
        var items = view.AddNode<IModelViewItems>("Items");
        var root = AddGroup(view.AddNode<IModelViewLayout>("Layout"), "Main", FlowDirection.Horizontal, 0);
        var others = AddGroup(root, "Dependents", FlowDirection.Vertical, 1);
        for (var index = 0; index < dashboard.Panels.Count; index++)
        {
            var panel = dashboard.Panels[index];
            IModelViewItem item;
            if (panel.Chart == null)
                item = items.AddNode<IModelDashboardViewItem>(panel.Id);
            else
            {
                var control = items.AddNode<IModelControlDetailItem>(panel.Id);
                control.ControlTypeName = typeof(DashboardChart).FullName;
                item = control;
            }
            item.Caption = panel.Chart?.Title ?? application.Model.BOModel.GetClass(panel.Entity).Caption;
            var cell = (index == 0 ? root : others).AddNode<IModelLayoutViewItem>(panel.Id);
            cell.ViewItem = item;
            cell.Index = index;
            cell.ShowCaption = panel.Chart == null;
        }
        return view;

        void Register<T>(Type type) => registered.AddNode<IModelRegisteredViewItem>(
            application.Model.ViewItems.First(item => typeof(T).IsAssignableFrom(item.DefaultItemType)).Name).DefaultItemType = type;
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
using DevExpress.Data.Filtering;
using DevExpress.ExpressApp;
using DevExpress.ExpressApp.Blazor;
using DevExpress.ExpressApp.Blazor.Editors;
using DevExpress.ExpressApp.Blazor.SystemModule;
using DevExpress.ExpressApp.Editors;
using DevExpress.ExpressApp.Xpo;

namespace Demo;

/// <summary>Puts the lists and charts on the dashboard. A selected row and a clicked bar narrow the rest.</summary>
public sealed class DashboardLinkController : ViewController<DashboardView>
{
    // Our own key: the saved filter and other criteria of the list stay untouched.
    const string CriteriaKey = "AssistantDashboard";
    const string PickKey = "AssistantDashboardPick";
    const int MaxSelected = 200;
    readonly List<(Panel Panel, ListView List)> lists = [];
    readonly List<(Panel Panel, ChartState State)> charts = [];

    protected override void OnActivated()
    {
        base.OnActivated();
        if (DashboardStore.Of(Application).Find(View.Id) is not { } dashboard)
            return;
        foreach (var panel in dashboard.Panels)
            if (panel.Chart == null)
                lists.Add((panel, Place(panel, (DashboardViewItem)View.FindItem(panel.Id))));
            else
                charts.Add((panel, PlaceChart(panel, View.FindItem(panel.Id))));
    }

    ChartState PlaceChart(Panel panel, ViewItem item)
    {
        var state = new ChartState(panel.Chart!.Title, scope =>
        {
            // The object space of the signed-in user: the database adds up only the records this user may read.
            using var space = (XPObjectSpace)Application.CreateObjectSpace(panel.Entity);
            return SliceQuery.Read(space.Session, panel.Entity, panel.Chart, scope);
        });
        state.AttachTo(item);
        state.PickChanged += OnPick;
        return state;
    }

    // The bar of a chart narrows the main list to records that have something in this bar.
    void OnPick(ChartState source)
    {
        foreach (var (_, other) in charts.Where(entry => entry.State != source))
            other.ClearPick();
        var main = lists.Single(entry => entry.Panel.Relation == null).List;
        var relation = charts.Single(entry => entry.State == source).Panel.Relation!;
        // A row selected before may disappear from the narrowed list, so start with nothing selected.
        (main.Editor as DxGridListEditorBase)?.UnselectAll();
        if (source.Picked is { } picked)
            main.CollectionSource.Criteria[PickKey] = relation.WhereDependent(picked.Own!);
        else
            main.CollectionSource.Criteria.Remove(PickKey);
        NarrowCharts([]);
    }

    void NarrowCharts(List<object> keys)
    {
        var source = charts.FirstOrDefault(entry => entry.State.Picked != null);
        foreach (var (panel, state) in charts)
        {
            // Nothing selected means the whole table, unlike a dependent list.
            var scope = keys.Count == 0 ? null : panel.Relation!.ToCriteria(keys);
            // The clicked chart keeps all its bars. Otherwise there would be only one left.
            if (source.State != null && source.State != state)
                scope = CriteriaOperator.And(scope, panel.Entity == source.Panel.Entity ? source.State.Picked!.Own
                    : keys.Count == 0 ? panel.Relation!.WhereMain(source.Panel.Relation!.WhereDependent(source.State.Picked!.Own!)) : null);
            state.Narrow(scope);
        }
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
        if (ReferenceEquals(parent, lists.Single(entry => entry.Panel.Relation == null).List))
            NarrowCharts(keys);
    }

    protected override void OnDeactivated()
    {
        foreach (var (_, list) in lists)
            list.SelectionChanged -= OnSelectionChanged;
        foreach (var (_, state) in charts)
            state.PickChanged -= OnPick;
        lists.Clear();
        charts.Clear();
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

Same listy to za mało. Wykres pokazuje, gdzie szukać, a lista pokazuje konkretne rekordy.

Model podaje wykres jako krótki tekst: `Cost:Amount:Date` albo `Cost:Amount:Category`. Kod sprawdza, czy pola istnieją, mają właściwy typ i czy użytkownik może je czytać. Data daje słupki miesięcy, a tekst daje siedem największych grup.

### Sumy liczy baza

```csharp
using System.Globalization;
using DevExpress.Data.Filtering;
using DevExpress.Xpo;
using DevExpress.Xpo.DB;

namespace Demo;

/// <summary>What the chart shows: a sum over months, or a sum per category.</summary>
public sealed record ChartSpec(string Title, string SumOf, string? DateField, string? CategoryField, DateTime? From = null, DateTime? To = null);

/// <summary>One bar. Own finds exactly the records counted in it. Null: the "other" bar, which cannot be clicked.</summary>
public sealed record Slice(string Caption, decimal Value, CriteriaOperator? Own);

/// <summary>Groups in the database. Never loads the records to add them up in memory.</summary>
public static class SliceQuery
{
    const int MaxBars = 7;

    public static List<Slice> Read(Session session, Type type, ChartSpec spec, CriteriaOperator? scope)
    {
        var period = Period(spec);
        var where = CriteriaOperator.And(period, scope);
        return spec.DateField is { } date
            ? ByMonth(session, type, spec, date, where, period)
            : ByCategory(session, type, spec, spec.CategoryField!, where, period);
    }

    // The last day counts as a whole.
    static CriteriaOperator? Period(ChartSpec spec)
    {
        if (spec.DateField is not { } name)
            return null;
        var date = new OperandProperty(name);
        CriteriaOperator? from = spec.From is { } first ? date >= first : null;
        CriteriaOperator? to = spec.To is { } last ? date < last.AddDays(1) : null;
        return CriteriaOperator.And(from, to);
    }

    static List<Slice> ByMonth(Session session, Type type, ChartSpec spec, string date, CriteriaOperator? where, CriteriaOperator? period)
    {
        // Year and month are separate columns: an expression with constants can fail in GROUP BY on SQL Server.
        var year = new FunctionOperator(FunctionOperatorType.GetYear, new OperandProperty(date));
        var month = new FunctionOperator(FunctionOperatorType.GetMonth, new OperandProperty(date));
        using var view = new XPView(session, type) { Criteria = where };
        view.Properties.Add(new ViewProperty("Year", SortDirection.Ascending, year, true, true));
        view.Properties.Add(new ViewProperty("Month", SortDirection.Ascending, month, true, true));
        view.Properties.Add(new ViewProperty("Value", SortDirection.None, $"Sum([{spec.SumOf}])", false, true));
        return [.. view.Cast<ViewRecord>().Where(row => row["Year"] != null).Select(row =>
        {
            int y = Convert.ToInt32(row["Year"]), m = Convert.ToInt32(row["Month"]);
            // The period belongs to the condition. Without it, clicking the current month also shows days the bar did not count.
            var own = CriteriaOperator.And(period, year == new OperandValue(y), month == new OperandValue(m));
            return new Slice(new DateTime(y, m, 1).ToString("MMM yyyy", CultureInfo.CurrentCulture), Convert.ToDecimal(row["Value"]), own);
        })];
    }

    static List<Slice> ByCategory(Session session, Type type, ChartSpec spec, string category, CriteriaOperator? where, CriteriaOperator? period)
    {
        // The database returns only the largest groups, so thousands of customers are not a problem.
        using var view = new XPView(session, type) { Criteria = where, TopReturnedRecords = MaxBars };
        view.Properties.Add(new ViewProperty("Key", SortDirection.None, new OperandProperty(category), true, true));
        view.Properties.Add(new ViewProperty("Value", SortDirection.Descending, $"Sum([{spec.SumOf}])", false, true));
        var slices = view.Cast<ViewRecord>().Select(row => new Slice(row["Key"]?.ToString() ?? "(brak)", Convert.ToDecimal(row["Value"]),
            CriteriaOperator.And(period, row["Key"] is { } key ? new OperandProperty(category) == new OperandValue(key) : new OperandProperty(category).IsNull()))).ToList();
        var total = Convert.ToDecimal(session.Evaluate(type, CriteriaOperator.Parse($"Sum([{spec.SumOf}])"), where) ?? 0m);
        var other = total - slices.Sum(slice => slice.Value);
        if (slices.Count == MaxBars && other != 0)
            slices.Add(new Slice("pozostałe", other, null));
        return slices;
    }
}
```

Każdy słupek niesie własny warunek `Own`. Znajduje on dokładnie te rekordy, które słupek policzył. Dlatego jest w nim także okres wykresu. Bez niego kliknięcie bieżącego miesiąca pokaże również dni, których słupek nie objął.

Suma „pozostałe” to różnica między całością a siedmioma słupkami. Nie trzeba wczytywać tysięcy klientów, żeby ją policzyć.

### Stan wykresu

```csharp
using System.Runtime.CompilerServices;
using DevExpress.Data.Filtering;
using DevExpress.ExpressApp.Editors;

namespace Demo;

/// <summary>State of one chart. The controller says what narrows it; the component asks for the numbers.</summary>
public sealed class ChartState(string title, Func<CriteriaOperator?, List<Slice>> read)
{
    static readonly ConditionalWeakTable<ViewItem, ChartState> States = new();
    CriteriaOperator? scope;

    public static ChartState? Of(ViewItem? item) => item != null && States.TryGetValue(item, out var state) ? state : null;
    public void AttachTo(ViewItem item) => States.AddOrUpdate(item, this);

    public string Title => title;
    public IReadOnlyList<Slice> Slices { get; private set; } = [];
    /// <summary>The clicked bar. It narrows the others; this chart only highlights it.</summary>
    public Slice? Picked { get; private set; }
    /// <summary>Grows with every change, so a component can tell that its waiting query is out of date.</summary>
    public int Version { get; private set; } = 1;

    public event Action? Changed;
    public event Action<ChartState>? PickChanged;

    public void Narrow(CriteriaOperator? criteria)
    {
        if (Equals(scope, criteria))
            return;
        scope = criteria;
        Version++;
        Changed?.Invoke();
    }

    public void Load() => Slices = read(scope);

    /// <summary>The first click narrows the other elements, the second one brings everything back.</summary>
    public void Pick(string caption)
    {
        var clicked = Slices.FirstOrDefault(slice => slice.Caption == caption && slice.Own is not null);
        if (clicked == null)
            return;
        Picked = Picked?.Caption == caption ? null : clicked;
        Changed?.Invoke();
        PickChanged?.Invoke(this);
    }

    public void ClearPick()
    {
        if (Picked == null)
            return;
        Picked = null;
        Changed?.Invoke();
    }
}
```

Kontroler mówi, co zawęża wykres. Komponent prosi o liczby. Numer `Version` rośnie przy każdej zmianie, więc szybkie przejście po wierszach listy liczy tylko ostatni stan.

### Komponent

```razor
@namespace Demo
@using DevExpress.Blazor
@using DevExpress.ExpressApp.Blazor.Editors
@implements IDisposable

@if (State != null)
{
    <section class="dashboard-chart" aria-busy="@(busy ? "true" : "false")">
        <h4>@State.Title</h4>
        @if (State.Slices.Count == 0)
        {
            <p role="status">@(busy ? "Liczę dane…" : "Brak danych dla tego zakresu.")</p>
        }
        else
        {
            @* CustomizeSeriesPoint runs only when the chart is drawn, so a new pick needs a new chart. *@
            <DxChart @key="@State.Picked" Data="@State.Slices" Width="100%" Height="100%" SeriesClick="@Clicked" CustomizeSeriesPoint="@Highlight">
                <DxChartBarSeries ArgumentField="@((Slice slice) => slice.Caption)" ValueField="@((Slice slice) => slice.Value)" />
                <DxChartLegend Visible="false" />
            </DxChart>
        }
    </section>
}

@code {
    int loaded;
    bool busy, disposed;

    /// <summary>XAF passes the view item that hosts the component.</summary>
    [CascadingParameter] public BlazorControlViewItem? Owner { get; set; }
    [Parameter] public ChartState? State { get; set; }

    protected override async Task OnInitializedAsync()
    {
        State ??= ChartState.Of(Owner);
        if (State == null)
            return;
        State.Changed += OnChanged;
        await LoadAsync();
    }

    void OnChanged() => _ = InvokeAsync(LoadAsync);

    async Task LoadAsync()
    {
        var version = State!.Version;
        busy = version != loaded;
        StateHasChanged();
        if (!busy)
            return;
        // Moving quickly over the rows of the list calculates only the last one.
        await Task.Delay(150);
        if (disposed || version != State.Version || version == loaded)
            return;
        loaded = version;
        State.Load();
        busy = false;
        StateHasChanged();
    }

    void Clicked(ChartSeriesClickEventArgs args) => State!.Pick(args.Point.Argument.ToString()!);

    void Highlight(ChartSeriesPointCustomizationSettings point)
    {
        if (State!.Picked is { } picked && point.Point.Argument.ToString() != picked.Caption)
            point.PointAppearance.Color = System.Drawing.Color.FromArgb(0xC5, 0xDC, 0xF7);
    }

    public void Dispose()
    {
        disposed = true;
        if (State != null)
            State.Changed -= OnChanged;
    }
}
```

Dopisz w `_Imports.razor` przestrzenie `Microsoft.AspNetCore.Components` i `Microsoft.AspNetCore.Components.Web`.

XAF umieszcza komponent na dashboardzie przez `IModelControlDetailItem` i `ControlTypeName`. Tę część widać w kroku 5. Komponent dostaje swój element widoku jako parametr kaskadowy `Owner` i po nim znajduje stan.

### Kliknięcie słupka

Robi to `OnPick` z kroku 6. Kierunek jest odwrotny niż przy zaznaczeniu wiersza: warunek na koszty trzeba zamienić na warunek na pojazdy. Służy do tego `Relation.WhereDependent`, czyli `JoinOperand` z XPO: „pojazdy, które mają co najmniej jeden taki koszt”.

Kliknięty wykres sam się nie zawęża. Inaczej zostałby na nim jeden słupek i nie dałoby się wybrać innego miesiąca.

![Po zaznaczeniu pojazdu oba wykresy pokazują tylko jego koszty](/assets/images/xaf-ai-dashboardy-wiersz.png)

Na zrzutach są zmyślone dane i osobna strona Blazor z tymi samymi klasami. W XAF lista jest zwykłym `ListView`.

### Kafelki i tabela przestawna

Kafelek to to samo zapytanie bez grupowania: jedna suma i podpis. Tabela przestawna to zapytanie z dwiema grupami i `DxPivotTable`. Oba elementy podłącz tak jak wykres: własny stan, ten sam `Narrow`. W mojej aplikacji działają, w tym przykładzie ich nie ma.

## Błędy, które popełniłem

Pierwszą wersję sprawdziłem w przeglądarce jedenastoma poleceniami. Przeszło pięć. Testy na modelu były wtedy zielone.

**Asystent pytał o każdą listę osobno.** Kod odmawiał przy pierwszej niejasności, więc przy trzech listach padały trzy pytania. Teraz odpowiedź zawiera wszystkie wątpliwości.

**Zapisany filtr ukrył dane.** Zwykła lista zadań miała zapisany filtr „Dzisiejsze”. Na dashboardzie działał dalej i zadania zaznaczonego zlecenia znikały. Lista zależna musi startować bez zapisanego filtra. Sprawdź oba źródła: `FilterController.SetFilterAction` oraz `Filter` w modelu listy. Kod z tego wpisu tego nie robi.

**Listy jedna pod drugą nie mieściły się na ekranie.** Siatka główna miała około 850 pikseli wysokości i wypchnęła pozostałe poza widok. Układ obok siebie działa. Pionowy wymaga ograniczenia wysokości siatek w CSS.

**Asystent kończył na złej tabeli.** Wybrał koszty, które nie miały drogi do pojazdu. Odmowa zawiera teraz podobne tabele, które da się połączyć, i model ma spróbować jeszcze raz.

**Trzy tabele to za mało.** Test liczył listy i sprawdzał filtrowanie. Nie sprawdzał, czy ktoś chciałby na to patrzeć. Odbiorca oczekiwał liczb i wykresów, a dostał surowe siatki.

Po poprawkach dołożyłem wykresy i powtórzyłem próby na prawdziwych danych. Pięć prostych poleceń „zrób mi dashboard …” dało pięć dashboardów, każdy w 15–27 sekund, a trzy przeszły test w całości. Z jedenastu trudniejszych poleceń znów przeszło pięć. Wyszły nowe błędy.

**Data, której nikt nie wypełnia.** Kod wybrał pole „Data transakcji”, bo pasowało z nazwy. W bazie było puste, więc koszty wyszły 0 zł. Zanim użyjesz pola daty, zapytaj bazę, czy ma w nim jakieś wartości.

**Słupek i lista pokazywały różne liczby.** Wykres kończył się 26 dnia miesiąca, a kliknięcie filtrowało cały miesiąc. Stąd okres w warunku `Own`.

**Wykres kołowy z jedną wartością.** Lista była już zawężona do aktywnych pojazdów, więc podział według statusu nic nie mówił. Pomijaj kategorię, która w danym zakresie ma mniej niż dwie wartości.

**Asystent nadal za dużo pytał.** Przy kilku drogach czekał na odpowiedź i nie budował nic. Zmieniam to: program wybierze najprostszą drogę, od razu pokaże dashboard i napisze, co wybrał. Kod w tym wpisie jeszcze pyta.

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
6. Dodaj wykresy i sprawdź, że lista po kliknięciu słupka ma dokładnie te rekordy, które słupek policzył.
7. Obsłuż F5: adres wskazuje widok, którego nie ma w modelu. Robi to `DashboardShortcutController`.
8. Porównaj kolumny i filtr zwykłych list przed próbą i po niej.
9. Sprawdź użytkownika z ograniczonymi prawami.
10. Powtórz polecenia z punktu 1 w przeglądarce i obejrzyj zrzuty.

Dashboard z tego wpisu żyje do końca sesji. Opis w rekordzie `Dashboard` da się zapisać jako JSON, ale przy otwieraniu trzeba od nowa sprawdzić tabele, ścieżki i prawa.

## Zobacz też

- [Wykresy w rozmowie z asystentem AI](/2026/12/24/xaf-asystent-ai-wykresy.html)
- [Formularze w asystencie AI](/2026/12/24/xaf-asystent-ai-formularze.html)
- [Moduł AI w XAF](https://docs.devexpress.com/eXpressAppFramework/405898/ai-module/ai-module-overview)
