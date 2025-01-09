Warstwa aplikacji w projekcie EuroCarsUSA jest odpowiedzialna za logikę biznesową aplikacji. To tutaj znajdują się serwisy, które przetwarzają dane, zarządzają operacjami biznesowymi oraz komunikują się z warstwą dostępu do danych. Serwisy w tej warstwie działają głównie na ViewModelach, co pozwala na oddzielenie logiki biznesowej od logiki prezentacji.

- [ViemModele](#viemmodele)
- [Interfejsy](#interfejsy)
- [Serwisy](#serwisy)
  - [CatalogEditingService](#catalogeditingservice)
  - [CookieService](#cookieservice)
  - [CustomOrderService](#customorderservice)
  - [EmailService](#emailservice)
  - [RecommendationService](#recommendationservice)
  - [StatisticsService](#statisticsservice)
  - [RecaptchaService](#recaptchaservice)

## ViemModele

ViewModele są klasami, które reprezentują dane wyświetlane w interfejsie użytkownika. Serwisy w warstwie aplikacji działają głównie na ViewModelach, co pozwala na oddzielenie logiki biznesowej od logiki prezentacji. ViewModele są używane do przekazywania danych między serwisami a widokami.

Przykłady ViewModeli

```c#
public class CustomOrderViewModel
{
    public Guid Id { get; set; }
    public List<FormViewModel> Forms { get; set; }
    public string Email { get; set; }
    public string Name { get; set; }
    public string PhoneNumber { get; set; }
    public OrderStatus Status { get; set; }
    public DateTime TimeStamp { get; set; }
}
```



## Interfejsy
Interfejsy definiują kontrakty dla serwisów, co umożliwia łatwe testowanie i wymienność implementacji. Każdy serwis implementuje odpowiedni interfejs, co zapewnia spójność i zgodność z określonymi wymaganiami.

## Serwisy

Serwisy są klasami, które implementują logikę biznesową aplikacji. Każdy serwis jest odpowiedzialny za określony obszar funkcjonalności. Serwisy są rejestrowane w kontenerze DI w pliku `Program.cs`, co umożliwia ich łatwe wstrzykiwanie do kontrolerów i innych serwisów. Poniżej są zadokumentowane wszystkie serwisy aplikacji

### CatalogEditingService
Klasa: `EuroCarsUSA.Services.CatalogEditingService`
Serwis CatalogEditingService jest odpowiedzialny za zarządzanie katalogiem samochodów, w tym za aktualizację i usuwanie samochodów.
Metody
1. UpdateRange(IEnumerable<Car> cars): Aktualizuje zakres samochodów.

Parametry:
- cars: Kolekcja samochodów do zaktualizowania.

Wyjątki:
- Exception: Rzucany, gdy aktualizacja samochodów nie powiedzie się.
2. DeleteRange(IEnumerable<Guid> carIds): Usuwa zakres samochodów na podstawie ich identyfikatorów.

Parametry:
- carIds: Kolekcja identyfikatorów samochodów do usunięcia.

Wyjątki:
- Exception: Rzucany, gdy usunięcie samochodów nie powiedzie się.
3. GetAll(): Pobiera wszystkie samochody.

Zwraca: Task<IEnumerable<Car>>: Kolekcja wszystkich samochodów.
4. GetRange(): Metoda niezaimplementowana.


### CookieService
Klasa: `EuroCarsUSA.Services.CookieService`
Serwis CookieService jest odpowiedzialny za zarządzanie ciasteczkami użytkownika, w tym za przechowywanie i pobieranie informacji o polubionych i oglądanych samochodach.
Metody
1. GetUserLikedCars(): Pobiera listę identyfikatorów samochodów polubionych przez użytkownika.

Zwraca:
- List<Guid>: Lista identyfikatorów polubionych samochodów.
2. GetUserViewedCars(): Pobiera listę identyfikatorów samochodów oglądanych przez użytkownika.

Zwraca:
- List<Guid>: Lista identyfikatorów oglądanych samochodów.
3. UpdateUserLikedCars(List<Guid> carsIds): Aktualizuje listę polubionych samochodów użytkownika.

Parametry:
- carsIds: Lista identyfikatorów samochodów do zaktualizowania.
4. UpdateUserViewedCars(List<Guid> carsIds): Aktualizuje listę oglądanych samochodów użytkownika.

Parametry:
- carsIds: Lista identyfikatorów samochodów do zaktualizowania.


### CustomOrderService
Klasa: `EuroCarsUSA.Services.CustomOrderService`
Serwis CustomOrderService jest odpowiedzialny za zarządzanie zamówieniami niestandardowymi, w tym za składanie, pobieranie i aktualizowanie zamówień.
Metody
1. SubmitOrderAsync(CustomOrderViewModel customOrderViewModel): Składa nowe zamówienie niestandardowe.

Parametry:
- customOrderViewModel: ViewModel zamówienia niestandardowego.

Zwraca:
- Task<Guid?>: Identyfikator złożonego zamówienia lub null, jeśli operacja się nie powiedzie.
2. GetAll(): Pobiera wszystkie zamówienia niestandardowe.

Zwraca:
- Task<List<CustomOrderViewModel>>: Lista wszystkich zamówień niestandardowych.
3. GetById(Guid id): Pobiera zamówienie niestandardowe na podstawie jego identyfikatora.

Parametry:
- id: Identyfikator zamówienia.

Zwraca:
- Task<CustomOrderViewModel>: ViewModel zamówienia niestandardowego.
4. UpdateStatus(Guid id, OrderStatus status): Aktualizuje status zamówienia niestandardowego.

Parametry:
- id: Identyfikator zamówienia.
- status: Nowy status zamówienia.

Zwraca:
- Task<bool>: true, jeśli operacja się powiedzie, w przeciwnym razie false.

### EmailService
Klasa: `EuroCarsUSA.Services.EmailService`
Serwis EmailService jest odpowiedzialny za wysyłanie wiadomości e-mail.
Metody
1. SendEmail(string to, string subject, string body): Wysyła wiadomość e-mail.

Parametry:
- to: Adres e-mail odbiorcy.
- subject: Temat wiadomości.
- body: Treść wiadomości.

Wyjątki:
- Exception: Rzucany, gdy wysyłanie wiadomości e-mail się nie powiedzie.

### RecommendationService
Klasa: `EuroCarsUSA.Services.RecommendationService`
Serwis RecommendationService jest odpowiedzialny za rekomendowanie samochodów na podstawie historii przeglądania i polubień użytkownika.
Metody
1. GetFirstNCars(int count): Pobiera pierwsze n rekomendowanych samochodów.

Parametry:
- count: Liczba samochodów do pobrania.

Zwraca:
- Task<List<Car>>: Lista rekomendowanych samochodów.
2. GetLastAddedCar(): Pobiera ostatnio dodany samochód.

Zwraca:
- Task<Car>: Ostatnio dodany samochód.

### StatisticsService
Klasa: `EuroCarsUSA.Services.StatisticsService`
Serwis StatisticsService jest odpowiedzialny za zarządzanie statystykami samochodów, takimi jak liczba polubień i wyświetleń.
Metody
1. GetCarsStatistics(int? pageNumber, int? pageSize): Pobiera statystyki samochodów z możliwością paginacji.

Parametry:
- pageNumber: Numer strony.
- pageSize: Rozmiar strony.

Zwraca:
- Task<List<CarStatisticViewModel>>: Lista statystyk samochodów.
2. LikeCar(Guid carId): Dodaje polubienie do samochodu.

Parametry:
- carId: Identyfikator samochodu.
- UnlikeCar(Guid carId): Usuwa polubienie z samochodu.

Parametry:
- carId: Identyfikator samochodu.
3. ViewCar(Guid carId): Dodaje wyświetlenie do samochodu.

Parametry:
- carId: Identyfikator samochodu.

### RecaptchaService
Klasa: `EuroCarsUSA.Services.RecaptchaService`
Serwis RecaptchaService jest odpowiedzialny za weryfikację reCAPTCHA.
Metody
1. IsReCaptchaValid(string recaptchaResponse): Sprawdza, czy odpowiedź reCAPTCHA jest prawidłowa.

Parametry:
- recaptchaResponse: Odpowiedź reCAPTCHA.

Zwraca:
- Task<bool>: true, jeśli odpowiedź reCAPTCHA jest prawidłowa, w przeciwnym razie false.

