

Warstwa dostępu do danych w aplikacji EuroCarsUSA jest odpowiedzialna za komunikację z bazą danych. Obejmuje ona repozytoria, kontekst bazy danych oraz migracje. Poniżej przedstawiono szczegółowy opis poszczególnych elementów tej warstwy.

- [Baza Danych](#baza-danych)
- [Kontekst Bazy Danych](#kontekst-bazy-danych)
- [Repozytorja](#repozytorja)
  - [CarRepository](#carrepository)
  - [CustomOrderRepository](#customorderrepository)
  - [DetailPageFormRepository](#detailpageformrepository)
  - [StatisticsRepository](#statisticsrepository)
- [Migracje](#migracje)


## Baza Danych
Aplikacja EuroCarsUSA korzysta z bazy danych SQL Server. Baza danych przechowuje informacje o samochodach, zamówieniach, użytkownikach oraz innych istotnych danych. Konfiguracja połączenia z bazą danych znajduje się w pliku `appsettings.json`, gdzie określony jest connection string.
Przykład connection stringa w `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "ConnectionString": "Server=(localdb)\\mssqllocaldb;Database=EuroCarsUSA;Trusted_Connection=True;MultipleActiveResultSets=true"
  }
}
```

## Kontekst Bazy Danych

Kontekst bazy danych `AppDbContext` jest klasą, która dziedziczy po `DbContext` i jest odpowiedzialna za zarządzanie połączeniem z bazą danych oraz za mapowanie encji na tabele w bazie danych. Kontekst bazy danych jest zarejestrowany w kontenerze DI w pliku `Program.cs`

```c#
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Car> Cars { get; set; }
    public DbSet<CustomOrder> CustomOrders { get; set; }
    public DbSet<DetailPageForm> DetailPageForms { get; set; }
    public DbSet<Statistics> Statistics { get; set; }
}
```

Rejestracja kontekstu bazy danych w `Program.cs`:

```c#
builder.Services.AddDbContext<AppDbContext>(options =>
{
    options.UseSqlServer(connectionString, options => options.UseCompatibilityLevel(120));
});

```

Używamy `UseCompatibilityLevel(120)`, poniważ `Webio` - nasz hosting, używa SQL Server 2012, który działa z EF Core w nieco inny sposób niż nowe wersje.


Metoda OnModelCreating w klasie AppDbContext jest używana do konfigurowania modelu Entity Framework Core. Pozwala ona na dostosowanie mapowania encji na tabele w bazie danych, definiowanie relacji między encjami oraz konfigurowanie właściwości encji. Poniżej znajduje się szczegółowy opis konfiguracji zawartych w tej metodzie.

```c#
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Wywołanie implementacji klasy bazowej
    base.OnModelCreating(modelBuilder);

    // Mapowanie encji Form na tabelę "Forms"
    modelBuilder.Entity<Form>().ToTable("Forms");

    // Konfiguracja encji CarStatistic
    modelBuilder.Entity<CarStatistic>()
        .HasOne(cs => cs.Car) // Każda encja CarStatistic ma jedną encję Car
        .WithMany() // Encja Car może mieć wiele encji CarStatistic
        .HasForeignKey(cs => cs.CarId); // Klucz obcy w encji CarStatistic to CarId

    // Konfiguracja encji Form
    modelBuilder.Entity<Form>()
        .HasOne(f => f.CustomOrder) // Każda encja Form ma jedną encję CustomOrder
        .WithMany(co => co.Forms) // Encja CustomOrder może mieć wiele encji Form
        .HasForeignKey(f => f.CustomOrderId); // Klucz obcy w encji Form to CustomOrderId

    // Konfiguracja encji FormCarMake
    modelBuilder.Entity<FormCarMake>()
        .HasOne(fcm => fcm.Form) // Każda encja FormCarMake ma jedną encję Form
        .WithMany(f => f.FormCarMakes) // Encja Form może mieć wiele encji FormCarMake
        .HasForeignKey(fcm => fcm.FormId); // Klucz obcy w encji FormCarMake to FormId

    // Konwersja enum CarMake na int w encji FormCarMake
    modelBuilder.Entity<FormCarMake>()
        .Property(fcm => fcm.CarMake)
        .HasConversion<int>();

    // Konfiguracja encji FormCarType
    modelBuilder.Entity<FormCarType>()
        .HasOne(fct => fct.Form) // Każda encja FormCarType ma jedną encję Form
        .WithMany(f => f.FormCarTypes) // Encja Form może mieć wiele encji FormCarType
        .HasForeignKey(fct => fct.FormId); // Klucz obcy w encji FormCarType to FormId

    // Konwersja enum CarType na int w encji FormCarType
    modelBuilder.Entity<FormCarType>()
        .Property(fct => fct.CarType)
        .HasConversion<int>();

    // Konfiguracja encji FormCarColor
    modelBuilder.Entity<FormCarColor>()
        .HasOne(fcc => fcc.Form) // Każda encja FormCarColor ma jedną encję Form
        .WithMany(f => f.FormCarColors) // Encja Form może mieć wiele encji FormCarColor
        .HasForeignKey(fcc => fcc.FormId); // Klucz obcy w encji FormCarColor to FormId

    // Konwersja enum CarColor na int w encji FormCarColor
    modelBuilder.Entity<FormCarColor>()
        .Property(fcc => fcc.CarColor)
        .HasConversion<int>();

    // Konfiguracja encji FormCarFuelType
    modelBuilder.Entity<FormCarFuelType>()
        .HasOne(fcft => fcft.Form) // Każda encja FormCarFuelType ma jedną encję Form
        .WithMany(f => f.FormCarFuelTypes) // Encja Form może mieć wiele encji FormCarFuelType
        .HasForeignKey(fcft => fcft.FormId); // Klucz obcy w encji FormCarFuelType to FormId

    // Konwersja enum CarFuelType na int w encji FormCarFuelType
    modelBuilder.Entity<FormCarFuelType>()
        .Property(fcft => fcft.CarFuelType)
        .HasConversion<int>();

    // Konfiguracja encji FormCarTransmission
    modelBuilder.Entity<FormCarTransmission>()
        .HasOne(fct => fct.Form) // Każda encja FormCarTransmission ma jedną encję Form
        .WithMany(f => f.FormCarTransmissions) // Encja Form może mieć wiele encji FormCarTransmission
        .HasForeignKey(fct => fct.FormId); // Klucz obcy w encji FormCarTransmission to FormId

    // Konwersja enum CarTransmission na int w encji FormCarTransmission
    modelBuilder.Entity<FormCarTransmission>()
        .Property(fct => fct.CarTransmission)
        .HasConversion<int>();
}
```

## Repozytorja

Repozytoria są klasami, które implementują logikę dostępu do danych. Umożliwiają one oddzielenie logiki biznesowej od logiki dostępu do danych, co ułatwia zarządzanie kodem oraz jego testowanie. W aplikacji EuroCarsUSA repozytoria są zarejestrowane jako usługi w kontenerze DI.

Rejestracja repozytorium w `Program.cs`

```c#
builder.Services.AddScoped<ICarRepository, CarRepository>();
```

### CarRepository
Klasa: `EuroCarsUSA.Data.Repositories.CarRepository`
Repozytorium CarRepository jest odpowiedzialne za operacje CRUD na encji Car oraz za filtrowanie, sortowanie i zarządzanie obrazami samochodów.
Metody
- `Add(Car car)`: Dodaje nowy samochód do bazy danych.
- `Delete(Car car)`: Usuwa samochód z bazy danych.
- `Update(Car car)`: Aktualizuje dane samochodu w bazie danych.
- `GetAll(CarStatus? status)`: Pobiera wszystkie samochody, opcjonalnie filtrując je według statusu.
- `GetById(Guid id)`: Pobiera samochód na podstawie jego identyfikatora.
- `GetRange(int start, int count, CarFilter? filters, SortOrderType? sortOrder)`: Pobiera zakres samochodów z możliwością filtrowania i sortowania.
- `GetCount(CarFilter? filters)`: Zwraca liczbę samochodów spełniających określone kryteria filtrowania.
- `GetAvailableFilters(IStringLocalizer localizer)`: Pobiera dostępne opcje filtrów dla samochodów.
- `UpdateRange(IEnumerable cars)`: Aktualizuje zakres samochodów.
- `DeleteRange(IEnumerable carIds)`: Usuwa zakres samochodów na podstawie ich identyfikatorów.
- `AddImage(Guid carId, string imageUrl)`: Dodaje obraz do samochodu.

**Przykład użycia**
```c#
var carRepository = new CarRepository(context);
var cars = await carRepository.GetAll(CarStatus.Available);
```

### CustomOrderRepository
Klasa: `EuroCarsUSA.Data.Repositories.CustomOrderRepository`
Repozytorium CustomOrderRepository jest odpowiedzialne za operacje CRUD na encji CustomOrder oraz za zarządzanie powiązanymi formularzami.
Metody
- `Add(CustomOrder customOrder)`: Dodaje nowe zamówienie niestandardowe do bazy danych.
- `Delete(CustomOrder customOrder)`: Usuwa zamówienie niestandardowe z bazy danych.
- `Update(CustomOrder customOrder)`: Aktualizuje dane zamówienia niestandardowego w bazie danych.
- `GetAll()`: Pobiera wszystkie zamówienia niestandardowe wraz z powiązanymi formularzami.
- `GetById(Guid id)`: Pobiera zamówienie niestandardowe na podstawie jego identyfikatora wraz z powiązanymi formularzami.

**Przykład użycia**
```c#
var customOrderRepository = new CustomOrderRepository(context);
var customOrders = await customOrderRepository.GetAll();
```


### DetailPageFormRepository
Klasa: `EuroCarsUSA.Data.Repositories.DetailPageFormRepository`
Repozytorium DetailPageFormRepository jest odpowiedzialne za operacje CRUD na encji DetailPageForm.
Metody
- `Add(DetailPageForm detailPageForm)`: Dodaje nowy formularz szczegółowy do bazy danych.
- `Delete(int id)`: Usuwa formularz szczegółowy z bazy danych na podstawie identyfikatora.
- `Update(DetailPageForm detailPageForm)`: Aktualizuje dane formularza szczegółowego w bazie danych.
- `GetAll()`: Pobiera wszystkie formularze szczegółowe.
- `GetById(Guid id)`: Pobiera formularz szczegółowy na podstawie jego identyfikatora.

**Przykład użycia**
```c#
var detailPageFormRepository = new DetailPageFormRepository(context);
var forms = await detailPageFormRepository.GetAll();

```

### StatisticsRepository
Klasa: `EuroCarsUSA.Data.Repositories.StatisticsRepository`
Repozytorium StatisticsRepository jest odpowiedzialne za zarządzanie statystykami samochodów, takimi jak liczba polubień i wyświetleń.
Metody
- `ExecuteUpdateLikeCount(Guid carId, bool increment)`: Aktualizuje liczbę polubień samochodu.
- `ExecuteUpdateViewsCount(Guid carId)`: Aktualizuje liczbę wyświetleń samochodu.
- `GetCarsStatistics(int? pageNumber, int? pageSize)`: Pobiera statystyki samochodów z możliwością paginacji.

**Przykład użycia**
```c#
var statisticsRepository = new StatisticsRepository(context);
await statisticsRepository.ExecuteUpdateLikeCount(carId, true);
```

## Migracje
Migracje są mechanizmem umożliwiającym zarządzanie zmianami w schemacie bazy danych. Dzięki migracjom można łatwo tworzyć, modyfikować i usuwać tabele oraz kolumny w bazie danych. W aplikacji EuroCarUSA migracje są zarządzane za pomocą narzędzia Entity Framework Core. Aby uspójnić różne bazy danych, przechowyjemu wszelkie zmiany procedur składowanych również w migracjach. Dbamy także o to, żeby metoda Down również działała, żeby w każdej chwili można było przywrócić zmiany. Właśnie po to przechowyjemy procedury w postaci `DROP and CREATE`

Najpierw trzeba zainstalować EF Tools

Aby utworzyć nową migrację, należy użyć polecenia:

```bash
dotnet ef migrations add InitialCreate
```

Aby zastosować migracje do bazy danych, należy użyć polecenia:

```bash
dotnet ef database update
```

Przykład migracji z aktualizowaniem procedury składowanej:

```c#
public partial class FixGerCarsCount : Migration
{
    /// <inheritdoc />
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        var basePath = Path.Combine(AppContext.BaseDirectory, "Migrations", "Procedures");

        // Execute GetFilteredCars.sql
        var getFilteredCarsCountPath = Path.Combine(basePath, "GetFilteredCarsCount1.sql");
        if (File.Exists(getFilteredCarsCountPath))
        {
            var getFilteredCarsSql = File.ReadAllText(getFilteredCarsCountPath);
            migrationBuilder.Sql(getFilteredCarsSql);
        }
        else
        {
            throw new FileNotFoundException($"SQL file '{getFilteredCarsCountPath}' not found.");
        }
    }

    /// <inheritdoc />
    protected override void Down(MigrationBuilder migrationBuilder)
    {
        var basePath = Path.Combine(AppContext.BaseDirectory, "Migrations", "Procedures");
        var getFilteredCarsCountPath = Path.Combine(basePath, "GetFilteredCarsCount.sql");
        if (File.Exists(getFilteredCarsCountPath))
        {
            var getFilteredCarsCountSql = File.ReadAllText(getFilteredCarsCountPath);
            migrationBuilder.Sql(getFilteredCarsCountSql);
        }
        else
        {
            throw new FileNotFoundException($"SQL file '{getFilteredCarsCountPath}' not found.");
        }
    }
}
```

![image](https://github.com/user-attachments/assets/32e385b3-7f95-4119-8f67-90976a6c9bd7)


