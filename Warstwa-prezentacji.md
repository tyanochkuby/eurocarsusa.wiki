# CI/CD

//co to jest

1. **Production (prod)** - obsługiwane przez branch `main`, z deploymentem na serwer **eurocarusa.eu**.
2. **Development (dev)** - obsługiwane przez branch `dev`, z deploymentem na współdzielony serwer IIS za pomocą VPN. Aktualnie wykorzystuje serwer WMI UAM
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


## Views/
1) **Account**
2) **Admin**
3) **CustomOrder**
4) **Home**
5) **Shared**

### Views/Shared/Components
1) Models
2) Views

---

## wwwroot/
1) CSS: 
2) JavaScript:
3) Icons:

## biblioteki:
1) bootstrap
2) PhotoSwipe

