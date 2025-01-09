Warstwą infrastruktury nazwaliśmy wszystko, co jest odpowiedzialna za zarządzanie konfiguracją aplikacji, zarządzanie sesjami, integrację z zewnętrznymi usługami oraz inne zadania wspierające działanie aplikacji.

## Konfiguracja serwera
Konfiguracja serwera jest zarządzana w pliku `Program.cs`, gdzie rejestrowane są wszystkie niezbędne usługi oraz middleware. Poniżej znajduje się fragment kodu z pliku Program.cs, który pokazuje, jak konfigurowane są usługi i middleware w aplikacji.
Przykład konfiguracji serwera w Program.cs

### Zarządzanie Sesjami
Sesje są zarządzane za pomocą middleware Session. Sesje pozwalają na przechowywanie danych użytkownika między różnymi żądaniami HTTP. W powyższym przykładzie sesje są konfigurowane z czasem bezczynności wynoszącym 30 minut oraz z ustawieniem HttpOnly dla ciasteczek sesji.

## Lokalizacja
Lokalizacja jest zarządzana za pomocą usługi Localization. W powyższym przykładzie lokalizacja jest konfigurowana z domyślną kulturą pl-PL oraz obsługą kultur pl-PL i en. Lokalizacja jest używana do tłumaczenia tekstów w aplikacji na różne języki.

`EuroCarsUSA.Resources.Localizer`
Klasa Localizer jest odpowiedzialna za zarządzanie lokalizacją tekstów w aplikacji. Umożliwia tłumaczenie tekstów na różne języki za pomocą kluczy lokalizacyjnych.

`EuroCarsUSA.Extensions.EnumHelper`
Klasa EnumHelper zawiera metody pomocnicze do pracy z enum. Umożliwia konwersję ciągów znaków na listy wartości wyliczeniowych oraz tłumaczenie wartości wyliczeniowych na zlokalizowane ciągi znaków.

`EuroCarsUSA.Extensions.EmailSettings`
Klasa EmailSettings jest używana do przechowywania ustawień konfiguracyjnych dla usługi e-mail. Ustawienia te są pobierane z pliku konfiguracyjnego appsettings.json.

##Pobieranie Danych z Konfiguracji

Dane konfiguracyjne są pobierane z pliku appsettings.json za pomocą metody Configure w Program.cs. Poniżej znajduje się przykład, jak pobierane są ustawienia dla ciasteczek, e-mail oraz klucza reCAPTCHA.
Przykład pobierania danych z konfiguracji w `Program.cs`

```c#
builder.Services.Configure<CookieNames>(
            builder.Configuration.GetSection("CookieNames")
        );
builder.Services.Configure<EmailSettings>(
               builder.Configuration.GetSection("EmailSettings")
        );
builder.Services.Configure<string>(
    builder.Configuration.GetSection("CaptchaSecretKey")
);
```

