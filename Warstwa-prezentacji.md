## Co to jest?
Warstwa prezentacji odpowiada za interakcję użytkownika z aplikacją. W tym projekcie zaimplementowano ją przy użyciu technologii ASP.NET MVC oraz dodatkowych bibliotek i narzędzi frontendowych, takich jak Bootstrap. Struktura warstwy prezentacji składa się z widoków, komponentów współdzielonych, stylów oraz skryptów.

---

## Struktura katalogów

### Views/
W katalogu `Views/` znajdują się pliki widoków dla różnych obszarów aplikacji.

1. **Account**  
   Zawiera widoki powiązane z zarządzaniem kontem użytkownika, w tym: logowanie a rejestracja. (pliki "Login" i "Register")

2. **Admin**  
   Widoki przeznaczone dla panelu administracyjnego. (pliki "Edit Catalog", "Orders", "Statistics")

3. **CustomOrder**  
   Widoki obsługujące proces składania i zarządzania indywidualnymi zamówieniami. (pliki "Index", "Order" i dodatkowe "Thanks" i "OrderNotFound")

4. **Home**  
   Widoki główne. (pliki "Index", "Catalog", "GetCars", "Detail" i dodatkowe "Likes" i "Privacy")

5. **Shared**  
   Wspólne widoki używane w wielu miejscach aplikacji, takie jak `_Layout.cshtml` wraz z mniejszymi komponentami aplikacji.

---

### Views/Shared/Components
W katalogu `Views/Shared/Components` przechowywane są:

1. **Models**  
   Modele danych używane przez komponenty widoków.

2. **Views**  
   Widoki renderujące konkretne komponenty, np. przyciski, listy rozwijane itp.

---

### wwwroot/
Katalog `wwwroot/` zawiera zasoby statyczne, które są bezpośrednio dostępne dla klienta.

1. **CSS**  
   Pliki stylów, w tym:
   - `site.css` — główne style aplikacji.
   - Style niestandardowe dla różnych komponentów.

2. **JavaScript**  
   Pliki skryptów JavaScript, w tym:
   - `site.js` — główny plik JavaScript.
   - Skrypty odpowiadające za specyficzne funkcje.

3. **Icons**  
   Zasoby graficzne, takie jak ikony SVG, używane w interfejsie użytkownika.

---

## Biblioteki zewnętrzne
W projekcie wykorzystano następujące biblioteki:

1. **Bootstrap**  
   Służy do tworzenia responsywnego układu oraz stylizowania komponentów.

2. **PhotoSwipe**  
   Wykorzystywana do obsługi galerii zdjęć i wyświetlania ich w formie interaktywnego lightboxa.

---

### Uwagi końcowe
Dokumentacja ta opisuje tylko część frontendową projektu. Szczegóły dotyczące backendu i logiki aplikacji znajdują się w osobnych sekcjach.
