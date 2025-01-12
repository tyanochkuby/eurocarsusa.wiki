## Co to jest?
Warstwa prezentacji odpowiada za interakcję użytkownika z aplikacją. W tym projekcie zaimplementowano ją przy użyciu technologii ASP.NET MVC oraz dodatkowych bibliotek i narzędzi frontendowych, takich jak Bootstrap. Struktura warstwy prezentacji składa się z widoków, komponentów współdzielonych, stylów oraz skryptów.

---

## Struktura katalogów

### Views/
W katalogu `Views/` znajdują się pliki widoków dla różnych obszarów aplikacji.

1. **Account**  
   Zawiera widoki powiązane z zarządzaniem kontem użytkownika, w tym: logowanie a rejestracja. (pliki `Login` i `Register`)

2. **Admin**  
   Widoki przeznaczone dla panelu administracyjnego. (pliki `Edit Catalog`, `Orders`, `Statistics`)

3. **CustomOrder**  
   Widoki obsługujące proces składania i zarządzania indywidualnymi zamówieniami. (pliki `Index`, `Order` i dodatkowe `Thanks` i `OrderNotFound`)

4. **Home**  
   Widoki główne. (pliki `Index`, `Catalog`, `GetCars`, `Detail` i dodatkowe `Likes` i `Privacy`)

5. **Shared**  
   Wspólne widoki używane w wielu miejscach aplikacji, takie jak `_Layout.cshtml` wraz z mniejszymi komponentami aplikacji.

---

### Views/Shared/Components
W katalogu `Views/Shared/Components` przechowywane są komponenty aplikacji. Te komponenty stanowią integralną część aplikacji. Dostarczają elastyczną strukturę i umożliwiają ich użycie w różnych częściach aplikacji bez konieczności ręcznego duplikowania kodu. Rozdzielam je na dwie części:

1. **Proste**  
   Komponenty bazowe, stworzone w oparciu o wytyczne Google Material Design. Są to pliki: `_Icon`, `_Button`, `_IconButton`, `Checkbox`, `Switch`, `_ListItem`, `_LineEdit`, `_ExpandButton`, `_TextEdit`, `_FAB`, ``,

2. **Złożone**  
   Komponenty stworzone na własne potrzeby projektu. Są to pliki:  `_CarCard`, `_EditCar`, `_CustomOrderForm`,  `_EditableField`,  `_EnumDropdown`, `_ImageEditor`, `_MultipleChoiceDropdown` 

---

### wwwroot/
Katalog `wwwroot/` zawiera zasoby statyczne, które są bezpośrednio dostępne dla klienta.

1. **CSS**  
   Pliki stylów, w tym:
   - `site.css` — główne style aplikacji.

2. **JavaScript**  
   Pliki skryptów JavaScript, w tym:
   - `site.js` — nieduży plik JavaScript w którym znajdują się niektóre specyficzne funkcje używane w różnych miejscach. Większość JavaScript skryptów znajduje się bezpośrednią kolo w miejscach je używania w plikach `.cshtml`

3. **Icons**  
   Zasoby graficzne, takie jak ikony SVG, używane w interfejsie użytkownika.

---

## Biblioteki zewnętrzne
W projekcie wykorzystano następujące biblioteki:

1. **Bootstrap**  
   Służy do tworzenia responsywnego układu oraz stylizowania komponentów. Wykorzystuje się w 95% HTML.

2. **PhotoSwipe**  
   Wykorzystywana do obsługi galerii zdjęć w `Detail.cshtml`.

---

### Uwagi końcowe

Warto dodać, że część komponentów posiada własne modele i nie wymaga inicjalizacji wszystkich pól. Natomiast inne używają modelu typu "dynamic" i wymagają podania wartości dla wszystkich pól.

Dokumentacja ta opisuje tylko część frontendową projektu!
