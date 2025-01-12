# CI/CD

<<co to jest>>

1. **Production (prod)** - obsługiwane przez branch `main`, z deploymentem na serwer **eurocarusa.eu**.
2. **Development (dev)** - obsługiwane przez branch `dev`, z deploymentem na współdzielony serwer IIS za pomocą VPN. Aktualnie wykorzystuje serwer WMI UAM

## Workflow 1: Deployment na produkcję

### Konfiguracja
Ten workflow jest uruchamiany przy:
- **Push** na branch `main`.
- **Manualne wywołanie** (opcja `workflow_dispatch`).

### Kroki
1. **Checkout kodu** - Pobiera najnowsze zmiany z repozytorium.
2. **Konfiguracja .NET** - Ustawia wersję .NET Core 8.0.x.
3. **Instalacja Web Deploy** - Narzędzie do synchronizacji plików z serwerem produkcyjnym.
4. **Restore zależności** - Przywraca zależności projektu.
5. **Build aplikacji** - Tworzy wersję Release.
6. **Publikacja** - Generuje pliki gotowe do wdrożenia.
7. **Deploy do serwera produkcyjnego** - Wysyła pliki na serwer za pomocą Web Deploy.

### Kluczowe zmienne
- `DEPLOY_PASSWORD` - Hasło do autoryzacji Web Deploy.

---

## Workflow 2: Deployment na środowisko deweloperskie (z VPN)

### Konfiguracja
Ten workflow jest uruchamiany przy:
- **Push** na branch `main` lub `dev`.

### Kroki
1. **Checkout kodu** - Pobiera zmiany z repozytorium.
2. **Konfiguracja VPN** - Tworzy tymczasowy plik konfiguracji i nawiązuje połączenie.
3. **Weryfikacja VPN** - Sprawdza połączenie za pomocą `curl`.
4. **Montaż zasobu SMB** - Tworzy połączenie z współdzielonym serwerem IIS.
5. **Przygotowanie środowiska offline** - Tworzy plik `app_offline.htm`, aby serwer przełączyć w tryb konserwacji.
6. **Restore zależności i build** - Przywraca zależności i kompiluje aplikację w trybie Debug.
7. **Publikacja i deployment** - Kopiuje pliki na współdzielony serwer IIS.
8. **Czyszczenie** - Usuwa plik `app_offline.htm`, odmontowuje zasób SMB i czyści pliki VPN.

### Kluczowe zmienne
- `OPEN_VPN_CONFIG`, `OPEN_VPN_LOGIN`, `OPEN_VPN_PASSWORD` - Dane do połączenia VPN.
- `IIS_LOGIN`, `IIS_PASSWORD` - Dane logowania do zasobu SMB.

---

## Zasady działania
- **Production**: Działa na Windows i używa **Web Deploy**.
- **Development**: Działa na Ubuntu i używa **VPN** oraz **SMB** do połączenia z serwerem.

## Zalety
- Automatyzacja deploymentu redukuje ryzyko błędów manualnych.
- Oddzielenie środowisk prod i dev umożliwia testowanie nowych funkcji przed ich wprowadzeniem na produkcję.

## Ważne uwagi
- Dane wrażliwe (hasła, konfiguracje VPN) są przechowywane w **GitHub Secrets**.
- Wersje frameworków i narzędzi powinny być regularnie aktualizowane.

Dzięki tej konfiguracji proces CI/CD jest zautomatyzowany i dostosowany do różnych środowisk pracy.


Views/
1) Account
2) Admin
3) CustomOrder
4) Home
5) Shared

Views/Shared/Components
1) Models
2) Views

wwwroot/
1) CSS: 
2) JavaScript:
3) Icons:

libraries:
1) bootstrap
2) PhotoSwipe

