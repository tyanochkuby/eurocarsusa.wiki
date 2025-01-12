## Co to jest?
Warstwa prezentacji odpowiada za interakcję użytkownika z aplikacją. W tym projekcie zaimplementowano ją przy użyciu technologii ASP.NET MVC oraz dodatkowych bibliotek i narzędzi frontendowych, takich jak Bootstrap. Struktura warstwy prezentacji składa się z widoków, komponentów współdzielonych, stylów oraz skryptów.

---

## Struktura katalogów

### Views/
W katalogu `Views/` znajdują się pliki widoków dla różnych obszarów aplikacji.

1. **Account**  
   Zawiera widoki powiązane z zarządzaniem kontem użytkownika, w tym: logowanie a rejestracja. (pliki `Login.cshtml` i `Register.cshtml`)

2. **Admin**  
   Widoki przeznaczone dla panelu administracyjnego. (pliki `Edit Catalog.cshtml`, `Orders.cshtml`, `Statistics.cshtml`)

3. **CustomOrder**  
   Widoki obsługujące proces składania i zarządzania indywidualnymi zamówieniami. (pliki `Index.cshtml`, `Order.cshtml` i dodatkowe `Thanks.cshtml` i `OrderNotFound.cshtml`)

4. **Home**  
   Widoki główne. (pliki `Index.cshtml`, `Catalog.cshtml`, `GetCars.cshtml`, `Detail.cshtml` i dodatkowe `Likes.cshtml` i `Privacy.cshtml`)

5. **Shared**  
   Wspólne widoki używane w wielu miejscach aplikacji, takie jak `_Layout.cshtml` wraz z mniejszymi komponentami aplikacji.

---

### Views/Shared/Components
W katalogu `Views/Shared/Components` przechowywane są komponenty aplikacji. Te komponenty stanowią integralną część aplikacji. Dostarczają elastyczną strukturę i umożliwiają ich użycie w różnych częściach aplikacji bez konieczności ręcznego duplikowania kodu. Rozdzielam je na dwie części:

1. **Proste**  
   Komponenty bazowe, stworzone w oparciu o wytyczne Google Material Design. Są to pliki: `_Icon.cshtml`, `_Button.cshtml`, `_IconButton.cshtml`, `Checkbox.cshtml`, `Switch.cshtml`, `_ListItem.cshtml`, `_LineEdit.cshtml`, `_ExpandButton.cshtml`, `_TextEdit.cshtml`, `_FAB.cshtml`.

2. **Złożone**  
   Komponenty stworzone na własne potrzeby projektu. Są to pliki:  `_CarCard.cshtml`, `_EditCar.cshtml`, `_CustomOrderForm.cshtml`,  `_EditableField.cshtml`,  `_EnumDropdown.cshtml`, `_ImageEditor.cshtml`, `_MultipleChoiceDropdown.cshtml`.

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
