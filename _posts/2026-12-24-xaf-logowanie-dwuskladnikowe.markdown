---
layout: post
title: "Jak dodać logowanie dwuskładnikowe (kod z telefonu) w XAF"
description: "TOTP w aplikacji XAF Blazor i WinForms, także z Middle Tier: pola użytkownika, szyfrowanie sekretu, limit prób, okno z kodem QR i test."
date: 2026-12-24
categories: xaf blazor winforms security
---

Ten artykuł pokazuje, jak dodać do aplikacji XAF drugi składnik logowania: 6-cyfrowy kod z aplikacji Microsoft Authenticator lub Google Authenticator (standard TOTP, [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238)). Rozwiązanie działa w Blazor i WinForms, także z Middle Tier.

![Okno konfiguracji kodu z telefonu w przeglądarce](/assets/images/xaf-mfa-konfiguracja-web.png)

*Cel w rozbudowanej wersji: trzy kroki w jednym oknie. Kod QR i klucz zasłonięte.*

Przy logowaniu przez zewnętrznego dostawcę (np. Microsoft Entra ID) drugi składnik obsługuje dostawca, nie XAF: [OAuth2 i 2FA](https://docs.devexpress.com/eXpressAppFramework/405221). Ten artykuł dotyczy logowania hasłem.

## Co otrzymasz

- pole na kod w oknie logowania,
- akcję „Włącz kod z telefonu” z kodem QR i kluczem do ręcznego wpisania,
- sekret zaszyfrowany w bazie kluczem z konfiguracji,
- blokadę na 15 minut po 5 błędnych kodach,
- jednorazowość kodu,
- akcję dla administratora na wypadek zgubionego telefonu.

Przy Middle Tier kod sprawdza serwer, a 2FA włącza się w aplikacji Blazor (dlaczego: krok 5).

## Czego potrzebujesz

- XAF 26.2, .NET 10, XPO. Dla EF Core zmień klasę użytkownika, reszta zostaje.
- Skonfigurowany Security System z logowaniem hasłem.
- Pakiety [Otp.NET](https://github.com/kspearrin/Otp.NET) 1.4.1 i [QRCoder](https://github.com/Shane32/QRCoder) 1.8.0.
- Klucz szyfrujący: 32 losowe bajty w Base64.

```powershell
[Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
```

Klucz trzymaj poza repozytorium: w zmiennej środowiskowej, `dotnet user-secrets` lub magazynie sekretów. Kopię przechowaj osobno. Po utracie klucza wszyscy muszą włączyć 2FA od nowa.

## Kroki

1. Dodaj pola do klasy użytkownika.
2. Napisz sprawdzanie kodu.
3. Rozszerz parametry logowania.
4. Zarejestruj uwierzytelnianie.
5. Dodaj okno włączania i reset.
6. Przetestuj.

### 1. Pola użytkownika

**Plik:** *Module/ApplicationUser.cs*

```csharp
using System.ComponentModel;
using DevExpress.Persistent.BaseImpl.PermissionPolicy;
using DevExpress.Xpo;

namespace App.Module;

public class ApplicationUser : PermissionPolicyUser, ITwoFactorUser {
    public ApplicationUser(Session session) : base(session) { }

    string secret; long lastStep; int failed; DateTime? lockedUntil;

    [Size(SizeAttribute.Unlimited), Browsable(false)]
    public string TwoFactorSecret { get => secret; set => SetPropertyValue(nameof(TwoFactorSecret), ref secret, value); }
    [Browsable(false)]
    public long TwoFactorLastStep { get => lastStep; set => SetPropertyValue(nameof(TwoFactorLastStep), ref lastStep, value); }
    [Browsable(false)]
    public int TwoFactorFailedCount { get => failed; set => SetPropertyValue(nameof(TwoFactorFailedCount), ref failed, value); }
    [Browsable(false)]
    public DateTime? TwoFactorLockedUntil { get => lockedUntil; set => SetPropertyValue(nameof(TwoFactorLockedUntil), ref lockedUntil, value); }
}
```

XAF doda kolumny przy aktualizacji bazy. Nie dawaj rolom prawa odczytu `TwoFactorSecret` cudzych kont.

### 2. Sprawdzanie kodu

**Plik:** *Module/TwoFactor.cs*

```csharp
using System.Security.Cryptography;
using System.Text;
using OtpNet;
using QRCoder;

namespace App.Module;

public interface ITwoFactorUser {
    string UserName { get; }
    string TwoFactorSecret { get; set; }
    long TwoFactorLastStep { get; set; }
    int TwoFactorFailedCount { get; set; }
    DateTime? TwoFactorLockedUntil { get; set; }
}

public enum CodeResult { Ok, Wrong, Locked }

public static class TwoFactor {
    public const int MaxAttempts = 5;
    public static readonly TimeSpan LockTime = TimeSpan.FromMinutes(15);
    static byte[] key;
    static string issuer = "MojaAplikacja";

    // Klucz: 32 bajty w Base64, z konfiguracji. Nigdy w kodzie ani w repozytorium.
    public static void Configure(string base64Key, string issuerName) {
        var bytes = Convert.FromBase64String(base64Key ?? throw new InvalidOperationException("Brak klucza 2FA w konfiguracji."));
        if (bytes.Length != 32) throw new InvalidOperationException("Klucz 2FA musi mieć 32 bajty.");
        key = bytes;
        issuer = issuerName;
    }

    public static bool IsConfigured => key != null;

    public static string NewSecret() => Base32Encoding.ToString(KeyGeneration.GenerateRandomKey(20));

    public static byte[] QrCode(string userName, string secret) {
        var uri = new OtpUri(OtpType.Totp, secret, userName, issuer).ToString();
        return PngByteQRCodeHelper.GetQRCode(uri, QRCodeGenerator.ECCLevel.M, 6);
    }

    public static bool Matches(string secret, string code, DateTime utcNow, out long step) {
        step = 0;
        if (string.IsNullOrWhiteSpace(code)) return false;
        var totp = new Totp(Base32Encoding.ToBytes(secret));   // SHA-1, 6 cyfr, 30 s
        return totp.VerifyTotp(utcNow, code.Replace(" ", ""), out step, new VerificationWindow(previous: 1, future: 1));
    }

    // Liczy próby, blokuje konto i nie przyjmuje drugi raz tego samego kodu.
    // Po wywołaniu zawsze zapisz użytkownika, także po złym kodzie.
    public static CodeResult Check(ITwoFactorUser user, string code, DateTime utcNow) {
        if (user.TwoFactorLockedUntil > utcNow) return CodeResult.Locked;
        if (Matches(Unprotect(user.TwoFactorSecret, user.UserName), code, utcNow, out var step) && step > user.TwoFactorLastStep) {
            user.TwoFactorLastStep = step;
            user.TwoFactorFailedCount = 0;
            user.TwoFactorLockedUntil = null;
            return CodeResult.Ok;
        }
        if (++user.TwoFactorFailedCount < MaxAttempts) return CodeResult.Wrong;
        user.TwoFactorFailedCount = 0;
        user.TwoFactorLockedUntil = utcNow + LockTime;
        return CodeResult.Locked;
    }

    // AES-GCM. Nazwa użytkownika jako dane dodatkowe: szyfrogram przeniesiony na inne konto się nie odszyfruje.
    public static string Protect(string secret, string userName) {
        var plain = Encoding.UTF8.GetBytes(secret);
        var nonce = RandomNumberGenerator.GetBytes(12);
        var tag = new byte[16];
        var cipher = new byte[plain.Length];
        using var aes = new AesGcm(key, tag.Length);
        aes.Encrypt(nonce, plain, cipher, tag, Encoding.UTF8.GetBytes(userName));
        return Convert.ToBase64String([.. nonce, .. tag, .. cipher]);
    }

    public static string Unprotect(string value, string userName) {
        var data = Convert.FromBase64String(value);
        var plain = new byte[data.Length - 28];
        using var aes = new AesGcm(key, 16);
        aes.Decrypt(data.AsSpan(0, 12), data.AsSpan(28), data.AsSpan(12, 16), plain, Encoding.UTF8.GetBytes(userName));
        return Encoding.UTF8.GetString(plain);
    }
}
```

- Okno ±1 krok (30 s) toleruje niedokładny zegar telefonu. Szersze okno ułatwia zgadywanie.
- `TwoFactorLastStep` sprawia, że podejrzany przez ramię kod nie zadziała drugi raz.
- Licznik prób chroni przed zgadywaniem: kod ma tylko milion kombinacji.
- Możesz użyć [ASP.NET Core Data Protection](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/introduction) zamiast własnego klucza. Wtedy utrwal i zabezpiecz pierścień kluczy.

### 3. Parametry logowania

**Plik:** *Module/Logon.cs*

```csharp
using System.ComponentModel;
using System.Runtime.Serialization;
using DevExpress.ExpressApp;
using DevExpress.ExpressApp.DC;
using DevExpress.ExpressApp.Security;
using DevExpress.Persistent.Base;

namespace App.Module;

[DomainComponent, DataContract, Serializable, DisplayName("Logowanie")]
public class TwoFactorLogonParameters : AuthenticationStandardLogonParameters {
    string code;
    [DataMember, XafDisplayName("Kod z telefonu (jeśli włączony)")]
    public string Code { get => code; set { code = value; RaisePropertyChanged(nameof(Code)); } }
}

public static class TwoFactorLogon {
    public static ApplicationUser Authenticate(IObjectSpace os, TwoFactorLogonParameters logon) {
        var user = os.FirstOrDefault<ApplicationUser>(u => u.UserName == logon.UserName);
        if (user == null || !user.IsActive || !user.ComparePassword(logon.Password))
            throw new AuthenticationException(logon.UserName, "Błędny login lub hasło.");
        if (string.IsNullOrEmpty(user.TwoFactorSecret)) return user;

        var result = TwoFactor.Check(user, logon.Code, DateTime.UtcNow);
        os.CommitChanges();   // licznik prób musi zostać w bazie także po błędzie
        if (result != CodeResult.Ok)
            throw new AuthenticationException(logon.UserName, result == CodeResult.Locked
                ? "Za dużo błędnych kodów. Spróbuj później." : "Podaj aktualny kod z telefonu.");
        return user;
    }
}

// Dla WinForms bez hosta: klasyczna strategia uwierzytelniania.
public class TwoFactorAuthenticationStandard : AuthenticationStandard {
    public TwoFactorAuthenticationStandard() => LogonParametersType = typeof(TwoFactorLogonParameters);
    public override object Authenticate(IObjectSpace objectSpace) =>
        TwoFactorLogon.Authenticate(objectSpace, (TwoFactorLogonParameters)LogonParameters);
}
```

**Uwaga**

- `os.CommitChanges()` stoi przed wyjątkiem. Inaczej licznik błędnych prób nie trafi do bazy.
- Komunikat o kodzie pojawia się dopiero po dobrym haśle.

Opis mechanizmu w dokumentacji: [Customize Standard Authentication Behavior and Supply Additional Logon Parameters](https://docs.devexpress.com/eXpressAppFramework/404264).

![Okno logowania z polem na kod](/assets/images/xaf-mfa-logowanie.png)

*Pole na kod w oknie logowania (interfejs ukraiński). Pole wyboru „nie pytaj przez 14 dni” to rozszerzenie, którego kod poniżej nie zawiera.*

### 4. Rejestracja

#### Blazor

**Plik:** *Blazor.Server/Startup.cs*. Wywołaj w `services.AddXaf(...)` zamiast dotychczasowej konfiguracji `builder.Security`.

```csharp
using App.Module;
using DevExpress.ExpressApp.ApplicationBuilder;
using DevExpress.ExpressApp.Blazor.ApplicationBuilder;
using DevExpress.ExpressApp.Security;
using DevExpress.Persistent.BaseImpl.PermissionPolicy;

namespace App.Blazor;

public static class Registration {
    public static void Add(IBlazorApplicationBuilder builder, IConfiguration configuration) {
        TwoFactor.Configure(configuration["TwoFactor:Key"], configuration["TwoFactor:Issuer"] ?? "MojaAplikacja");
        builder.Security
            .UseIntegratedMode(options => {
                options.RoleType = typeof(PermissionPolicyRole);
                options.UserType = typeof(ApplicationUser);
            })
            .AddPasswordAuthentication(options => {
                options.IsSupportChangePassword = true;
                options.LogonParametersType = typeof(TwoFactorLogonParameters);
                options.Events.OnAuthenticate += context => context.User =
                    TwoFactorLogon.Authenticate(context.ObjectSpace, (TwoFactorLogonParameters)context.LogonParameters);
            });
    }
}
```

```json
{
  "TwoFactor": {
    "Issuer": "MojaAplikacja"
  }
}
```

Klucz `TwoFactor:Key` podaj przez zmienną środowiskową `TwoFactor__Key` lub user secrets.

#### Middle Tier

**Plik:** *MiddleTier/Startup.cs*. Klucz potrzebny jest tylko serwerowi i procesowi, który włącza 2FA (uwaga w kroku 5).

```csharp
using App.Module;
using DevExpress.ExpressApp.ApplicationBuilder;
using DevExpress.ExpressApp.MiddleTier;
using DevExpress.ExpressApp.Security;
using DevExpress.ExpressApp.Security.ClientServer;
using DevExpress.Persistent.BaseImpl.PermissionPolicy;

namespace App.MiddleTier;

public static class Registration {
    public static void Add(IServiceCollection services, IConfiguration configuration) {
        TwoFactor.Configure(configuration["TwoFactor:Key"], configuration["TwoFactor:Issuer"] ?? "MojaAplikacja");
        DevExpress.ExpressApp.Security.ClientServer.WebApi.WebApiDataServerHelper.AddKnownType(typeof(TwoFactorLogonParameters));

        services.AddXafMiddleTier(configuration, builder => {
            builder.ConfigureDataServer(options => options.UseConnectionString(configuration.GetConnectionString("ConnectionString")));
            builder.Security
                .UseIntegratedMode(options => {
                    options.RoleType = typeof(PermissionPolicyRole);
                    options.UserType = typeof(ApplicationUser);
                })
                .AddPasswordAuthentication(options => {
                    options.IsSupportChangePassword = true;
                    options.LogonParametersType = typeof(TwoFactorLogonParameters);
                    options.Events.OnAuthenticate += context => context.User =
                        TwoFactorLogon.Authenticate(context.ObjectSpace, (TwoFactorLogonParameters)context.LogonParameters);
                });
        });
    }
}
```

#### WinForms

**Plik:** *Win/Registration.cs*

```csharp
using App.Module;
using DevExpress.ExpressApp.Security;
using DevExpress.Persistent.BaseImpl.PermissionPolicy;

namespace App.Win;

public static class Registration {
    // Bezpośrednie połączenie z bazą.
    public static SecurityStrategyComplex Direct() =>
        new(typeof(ApplicationUser), typeof(PermissionPolicyRole), new TwoFactorAuthenticationStandard());

    // Middle Tier: klient tylko rejestruje typ parametrów, kod sprawdza serwer.
    public static void MiddleTierClient() =>
        DevExpress.ExpressApp.Security.ClientServer.WebApi.WebApiDataServerHelper.AddKnownType(typeof(TwoFactorLogonParameters));
}
```

W trybie bezpośrednim przypisz tę strategię w `Program.cs` (`winApplication.Security = Registration.Direct();`) i wywołaj `TwoFactor.Configure`. W Middle Tier wywołaj `MiddleTierClient()` przed połączeniem z serwerem. Typ parametrów musi być znany po obu stronach: [Middle Tier Security](https://docs.devexpress.com/eXpressAppFramework/113439).

**Ważne.** W trybie bezpośrednim kod sprawdza program na komputerze użytkownika, który ma dostęp do bazy i klucza. To utrudnienie, nie granica bezpieczeństwa. Jeśli drugi składnik ma naprawdę chronić dane, użyj Middle Tier lub Blazor.

### 5. Włączanie i reset

**Plik:** *Module/Setup.cs*

```csharp
using System.ComponentModel;
using DevExpress.ExpressApp;
using DevExpress.ExpressApp.Actions;
using DevExpress.ExpressApp.Core;
using DevExpress.ExpressApp.DC;
using DevExpress.Persistent.Base;
using Microsoft.Extensions.DependencyInjection;

namespace App.Module;

[DomainComponent, XafDisplayName("Kod z telefonu przy logowaniu")]
public class TwoFactorSetup {
    [ImageEditor(DetailViewImageEditorFixedHeight = 250, DetailViewImageEditorFixedWidth = 250)]
    [XafDisplayName("1. Zeskanuj w aplikacji Authenticator")]
    public byte[] QrCode { get; set; }
    [XafDisplayName("Albo wpisz ten klucz"), DevExpress.ExpressApp.Model.ModelDefault("AllowEdit", "False")]
    public string ManualKey { get; set; }
    [XafDisplayName("2. Przepisz 6-cyfrowy kod")]
    public string Code { get; set; }
    [Browsable(false)] public string Secret { get; set; }
}

public class TwoFactorSetupController : ObjectViewController<DetailView, ApplicationUser> {
    public TwoFactorSetupController() {
        var setup = new PopupWindowShowAction(this, "SetupTwoFactor", PredefinedCategory.Edit) { Caption = "Włącz kod z telefonu" };
        setup.CustomizePopupWindowParams += (_, e) => {
            var os = e.Application.CreateObjectSpace(typeof(TwoFactorSetup));
            var data = os.CreateObject<TwoFactorSetup>();
            data.Secret = data.ManualKey = TwoFactor.NewSecret();
            data.QrCode = TwoFactor.QrCode(ViewCurrentObject.UserName, data.Secret);
            e.View = e.Application.CreateDetailView(os, data);
            e.DialogController.SaveOnAccept = false;
        };
        setup.Execute += (_, e) => {
            var data = (TwoFactorSetup)e.PopupWindowViewCurrentObject;
            if (!TwoFactor.Matches(data.Secret, data.Code, DateTime.UtcNow, out var step))
                throw new UserFriendlyException("Kod się nie zgadza. Sprawdź godzinę w telefonie i wpisz nowy kod.");
            Save(ViewCurrentObject.Oid, user => {
                user.TwoFactorSecret = TwoFactor.Protect(data.Secret, user.UserName);
                user.TwoFactorLastStep = step;   // kod użyty przy włączaniu nie zadziała drugi raz
            });
        };
    }

    protected override void OnActivated() {
        base.OnActivated();
        View.CurrentObjectChanged += Update;
        Update(null, EventArgs.Empty);
    }
    protected override void OnDeactivated() {
        View.CurrentObjectChanged -= Update;
        base.OnDeactivated();
    }
    void Update(object sender, EventArgs e) {
        // Tylko na własnym koncie i tylko gdy 2FA jest wyłączone.
        Actions["SetupTwoFactor"].Active["OwnAccount"] = ViewCurrentObject != null
            && Equals(ViewCurrentObject.Oid, Application.Security.UserId)
            && string.IsNullOrEmpty(ViewCurrentObject.TwoFactorSecret)
            && TwoFactor.IsConfigured;   // proces bez klucza (np. klient Middle Tier) nie włącza 2FA
    }

    void Save(Guid userId, Action<ApplicationUser> change) {
        // Na serwerze (Blazor) zapisujemy bez filtra uprawnień, więc użytkownik nie potrzebuje prawa zapisu do tych pól.
        var factory = Application.ServiceProvider?.GetService<INonSecuredObjectSpaceFactory>();
        using var os = factory?.CreateNonSecuredObjectSpace(typeof(ApplicationUser))
            ?? Application.CreateObjectSpace(typeof(ApplicationUser));
        change(os.GetObjectByKey<ApplicationUser>(userId));
        os.CommitChanges();
        ObjectSpace.Refresh();
    }
}
```

**Plik:** *Module/Reset.cs*

```csharp
using DevExpress.ExpressApp;
using DevExpress.ExpressApp.Actions;
using DevExpress.ExpressApp.Core;
using DevExpress.Persistent.Base;
using Microsoft.Extensions.DependencyInjection;

namespace App.Module;

// Zgubiony telefon: administrator wyłącza 2FA, użytkownik włącza je od nowa.
public class TwoFactorResetController : ObjectViewController<DetailView, ApplicationUser> {
    public TwoFactorResetController() {
        var reset = new SimpleAction(this, "ResetTwoFactor", PredefinedCategory.Edit) {
            Caption = "Wyłącz kod z telefonu",
            ConfirmationMessage = "Wyłączyć kod z telefonu dla tego użytkownika?"
        };
        reset.Execute += (_, _) => {
            if (!IsAdministrator()) throw new UserFriendlyException("Brak uprawnień.");
            var factory = Application.ServiceProvider?.GetService<INonSecuredObjectSpaceFactory>();
            using var os = factory?.CreateNonSecuredObjectSpace(typeof(ApplicationUser))
                ?? Application.CreateObjectSpace(typeof(ApplicationUser));
            var user = os.GetObjectByKey<ApplicationUser>(ViewCurrentObject.Oid);
            user.TwoFactorSecret = null;
            user.TwoFactorLastStep = 0;
            user.TwoFactorFailedCount = 0;
            user.TwoFactorLockedUntil = null;
            os.CommitChanges();
            ObjectSpace.Refresh();
        };
    }
    static bool IsAdministrator() =>
        SecuritySystem.CurrentUser is ApplicationUser user && user.Roles.Any(r => r.IsAdministrative);
    protected override void OnActivated() {
        base.OnActivated();
        Actions["ResetTwoFactor"].Active["Administrator"] = IsAdministrator();
    }
}
```

**Uwaga o uprawnieniach i kluczu**

- Blazor zapisuje pola 2FA przez niefiltrowany `ObjectSpace` na serwerze. Zwykłe role nie potrzebują prawa zapisu do tych pól i nie powinny go mieć.
- WinForms z Middle Tier szyfruje i zapisuje po stronie klienta. Żeby nie dawać klientowi klucza ani prawa zapisu, włączaj 2FA w aplikacji Blazor albo przenieś zapis do własnego endpointu na serwerze.
- WinForms bezpośredni wymaga klucza w konfiguracji klienta i prawa zapisu pól własnego konta.

Ekran włączania w tym kodzie to zwykły DetailView [obiektu nietrwałego](https://docs.devexpress.com/eXpressAppFramework/116516). Widok z numerowanymi krokami ze zrzutów wymaga własnych kontrolek w [Blazor i WinForms](https://docs.devexpress.com/eXpressAppFramework/113610).

![To samo okno w WinForms, ciemny motyw](/assets/images/xaf-mfa-konfiguracja-win.png)

*Wersja rozbudowana w WinForms. Kod QR i klucz zasłonięte.*

### 6. Test

**Plik:** *Tests/TwoFactorTests.cs*

```csharp
using System.Security.Cryptography;
using System.Text;
using App.Module;
using OtpNet;
using Xunit;

public class TwoFactorTests {
    // Sekret i czas z załącznika do RFC 6238; oczekiwany kod to 6 ostatnich cyfr wektora 94287082.
    static readonly string Secret = Base32Encoding.ToString(Encoding.ASCII.GetBytes("12345678901234567890"));
    static readonly DateTime Now = DateTime.UnixEpoch.AddSeconds(59);

    sealed class User : ITwoFactorUser {
        public string UserName { get; set; } = "jan";
        public string TwoFactorSecret { get; set; }
        public long TwoFactorLastStep { get; set; }
        public int TwoFactorFailedCount { get; set; }
        public DateTime? TwoFactorLockedUntil { get; set; }
    }

    static User NewUser() {
        TwoFactor.Configure(Convert.ToBase64String(RandomNumberGenerator.GetBytes(32)), "Test");
        return new User { TwoFactorSecret = TwoFactor.Protect(Secret, "jan") };
    }

    [Fact]
    public void Kod_z_RFC_przechodzi_tylko_raz() {
        var user = NewUser();
        Assert.Equal(CodeResult.Ok, TwoFactor.Check(user, "287082", Now));
        Assert.Equal(CodeResult.Wrong, TwoFactor.Check(user, "287082", Now));
    }

    [Fact]
    public void Kod_sprzed_kilku_minut_nie_przechodzi() =>
        Assert.Equal(CodeResult.Wrong, TwoFactor.Check(NewUser(), "287082", Now.AddMinutes(5)));

    [Fact]
    public void Po_pieciu_bledach_blokada_takze_dla_dobrego_kodu() {
        var user = NewUser();
        for (int i = 1; i < TwoFactor.MaxAttempts; i++) Assert.Equal(CodeResult.Wrong, TwoFactor.Check(user, "000000", Now));
        Assert.Equal(CodeResult.Locked, TwoFactor.Check(user, "000000", Now));
        Assert.Equal(CodeResult.Locked, TwoFactor.Check(user, "287082", Now));
    }

    [Fact]
    public void Sekret_innego_konta_sie_nie_odszyfruje() {
        var user = NewUser();
        user.UserName = "ewa";
        Assert.ThrowsAny<CryptographicException>(() => TwoFactor.Check(user, "287082", Now));
    }
}
```

```
dotnet test
```

Oczekiwany wynik: 4 testy zaliczone.

## Uruchom aplikację

1. Ustaw klucz i uruchom aktualizację bazy.
2. Zaloguj się hasłem, otwórz swoje dane (My Details) i wybierz „Włącz kod z telefonu”.
3. Zeskanuj kod QR i przepisz kod z telefonu.
4. Wyloguj się. Zaloguj się hasłem i nowym kodem (nie tym z kroku 3).

## Wymuszenie 2FA

Kod powyżej włącza 2FA na życzenie użytkownika. Jeśli ma być obowiązkowe, samo okno z przypomnieniem nie wystarczy. Ogranicz uprawnienia konta bez drugiego składnika po stronie serwera. Sprawdź też inne drogi logowania (Windows, OAuth, Web API): każda omija kod, jeśli go nie sprawdza.

## Rozwiązywanie problemów

| Objaw | Przyczyna i rozwiązanie |
|---|---|
| Świeży kod jest odrzucany | Zegar telefonu lub serwera się spóźnia. Włącz automatyczny czas. |
| „Brak klucza 2FA w konfiguracji” | Proces nie widzi `TwoFactor:Key`. |
| `CryptographicException` przy logowaniu | Inny klucz niż przy włączaniu albo zmieniona nazwa użytkownika. Zresetuj 2FA. |
| Błąd serializacji w Middle Tier | Brak `AddKnownType` po stronie klienta lub serwera. |
| Klient WinForms po aktualizacji nie widzi nowego własnego typu w modelu | XAF może użyć starego `ModelAssembly.dll`. Usuń go lub podnieś wersję modułu. |
| Użytkownik zgubił telefon | Administrator: „Wyłącz kod z telefonu”. Najpierw potwierdź tożsamość. |

## Zobacz też

- [Customize Standard Authentication Behavior and Supply Additional Logon Parameters](https://docs.devexpress.com/eXpressAppFramework/404264)
- [Przykład DevExpress: xaf-custom-logon-parameters](https://github.com/DevExpress-Examples/xaf-custom-logon-parameters)
- [Customize the Logon Window](https://docs.devexpress.com/eXpressAppFramework/113151)
- [Middle Tier Security with XPO](https://docs.devexpress.com/eXpressAppFramework/113439)
- [Middle Tier Security with EF Core](https://docs.devexpress.com/eXpressAppFramework/404389)
- [Add Actions to a Pop-up Window](https://docs.devexpress.com/eXpressAppFramework/112804)
