# EuroCarsUSA

EuroCarsUSA to aplikacja internetowa umożliwiająca użytkownikom przeglądanie i zamawianie samochodów z Europy. Aplikacja oferuje funkcje takie jak katalog samochodów, szczegółowe strony produktów, możliwość składania zamówień indywidualnych oraz śledzenie zamówień.

## Użycie

### Przeglądanie katalogu samochodów

Aby przeglądać dostępne samochody, przejdź do sekcji "Katalog" w menu głównym. Możesz filtrować samochody według różnych kryteriów, takich jak marka, model, rok produkcji, cena i inne.

### Składanie zamówienia indywidualnego

Aby złożyć zamówienie indywidualne, przejdź do sekcji "Zamówienie indywidualne" i wypełnij formularz zamówienia, podając preferencje dotyczące samochodu. Po wypełnieniu formularza kliknij przycisk "Wyślij zamówienie".

### Śledzenie zamówienia

Aby śledzić status swojego zamówienia, przejdź do sekcji "Śledzenie zamówienia" i wprowadź numer zamówienia. Aplikacja wyświetli aktualny status zamówienia.

## Rozwój

### Struktura projektu

Projekt składa się z następujących głównych komponentów:
- `Controllers` - kontrolery obsługujące logikę aplikacji.
- `Models` - modele danych używane w aplikacji.
- `Views` - widoki odpowiedzialne za interfejs użytkownika.
- `wwwroot` - zasoby statyczne, takie jak pliki CSS, JavaScript i obrazy.

Architektura projektu
1. Warstwowa architektura
Projekt EuroCarsUSA jest zorganizowany w sposób warstwowy, co ułatwia zarządzanie kodem i jego rozwój. Główne warstwy to:
•	Warstwa prezentacji: Odpowiada za interfejs użytkownika i interakcje z użytkownikiem. W projekcie Blazor, widoki są zorganizowane w katalogu Views.
•	Warstwa logiki biznesowej: Zawiera logikę aplikacji, kontrolery oraz usługi. Kontrolery znajdują się w katalogu Controllers, a usługi w katalogu Services.
•	Warstwa dostępu do danych: Odpowiada za komunikację z bazą danych. Modele danych znajdują się w katalogu Models, a kontekst bazy danych w katalogu Data.
2. Wzorce projektowe
a. Dependency Injection (DI)
Projekt korzysta z wstrzykiwania zależności, co ułatwia zarządzanie zależnościami między komponentami oraz testowanie. Przykładem jest wstrzykiwanie lokalizatora ciągów znaków (IStringLocalizer) oraz innych usług w kontrolerach i widokach.
b. Repository Pattern
W projekcie zastosowano wzorzec repozytorium, który oddziela logikę dostępu do danych od logiki biznesowej. Repozytoria, takie jak ICarRepository i IDetailPageFormRepository, są odpowiedzialne za operacje CRUD na danych.
c. Partial Views
W projekcie używane są widoki częściowe (Partial Views), co pozwala na ponowne wykorzystanie kodu HTML w różnych miejscach aplikacji. Przykładem jest użycie widoku częściowego _Button w różnych widokach.
d. Validation
Projekt korzysta z walidacji po stronie klienta i serwera. Walidacja po stronie klienta jest realizowana za pomocą jQuery Validation Plugin, a po stronie serwera za pomocą atrybutów walidacji w modelach danych.
3. Blazor Components
Projekt wykorzystuje komponenty Blazor, co pozwala na tworzenie interaktywnych i dynamicznych interfejsów użytkownika. Przykładem jest komponent EditableField<int>, który jest renderowany w widoku Index.cshtml.
4. Localization
Projekt wspiera lokalizację, co pozwala na łatwe tłumaczenie interfejsu użytkownika na różne języki. Lokalizator ciągów znaków (IStringLocalizer) jest używany do tłumaczenia tekstów w widokach.
5. AJAX
Projekt wykorzystuje AJAX do dynamicznego ładowania i aktualizowania zawartości strony bez konieczności jej przeładowania. Przykładem jest funkcja addForm(), która dynamicznie dodaje nowe formularze zamówień.

### Technologie

Projekt wykorzystuje następujące technologie:
- ASP.NET Core 8.0
- Blazor
- Entity Framework Core
- Bootstrap
- jQuery

### Dodawanie nowych funkcji

Aby dodać nową funkcję do projektu, wykonaj poniższe kroki:
1. Dodaj nowy kontroler w katalogu `Controllers`.
2. Dodaj odpowiednie modele danych w katalogu `Models`.
3. Dodaj widoki w katalogu `Views`.
4. Zaktualizuj pliki JavaScript i CSS w katalogu `wwwroot`, jeśli to konieczne.

## Licencja

Projekt EuroCarsUSA jest udostępniany na licencji MIT. Szczegółowe informacje na temat licencji można znaleźć w pliku `LICENSE.md`.
