# RoomDemo — лабораторная работа №5 «Базы данных Room и репозиторий в Compose»

Учебное приложение для инвентаризации товаров: хранение названий и количества в SQLite через библиотеку Room, архитектура с ViewModel и репозиторием, реактивное обновление списка через LiveData.

## Задание

По руководству «A Compose Room Database and Repository Tutorial»:

- создать сущность `Product`, DAO, базу данных Room и репозиторий;
- добавить `MainViewModel` с фабрикой, получающей `Application`;
- реализовать интерфейс: два поля ввода, кнопки Add / Search / Delete / Clear и прокручиваемый список товаров;
- список должен автоматически обновляться при добавлении/удалении записей;
- поиск показывает только найденные товары, Clear сбрасывает поиск и поля.

## Архитектура

| Компонент | Файл | Назначение |
|-----------|------|------------|
| Сущность | `Product.kt` | `@Entity(tableName = "products")`: `productId` (PK, autoGenerate), `productName`, `quantity` |
| DAO | `ProductDao.kt` | `insertProduct`, `findProduct`, `deleteProduct`, `getAllProducts(): LiveData<List<Product>>` |
| База данных | `ProductRoomDatabase.kt` | singleton `Room.databaseBuilder(... "product_database")` |
| Репозиторий | `ProductRepository.kt` | `allProducts: LiveData`, `searchResults: MutableLiveData`, асинхронные операции в корутинах (`Dispatchers.IO`, `async`/`await`) |
| ViewModel | `MainViewModel.kt` | создаёт БД, DAO и репозиторий, предоставляет методы `insertProduct`, `findProduct`, `deleteProduct` |
| Фабрика | `MainActivity.kt` | `MainViewModelFactory(application)` передаёт `Application` в ViewModel |
| UI | `MainActivity.kt` | `ScreenSetup`, `MainScreen`, `TitleRow`, `ProductRow`, `CustomTextField` |

## Что реализовано

- **Room + KSP**: зависимости `room-runtime`, `room-ktx`, `room-compiler` (KSP), `runtime-livedata`, `lifecycle-viewmodel-compose`.
- **KSP и AGP 9**: в `gradle.properties` добавлено `android.disallowKotlinSourceSets=false`, чтобы KSP мог добавлять сгенерированные исходники при встроенной поддержке Kotlin в AGP 9.
- **Реактивность**: `observeAsState` преобразует `LiveData` в состояние Compose; после изменения таблицы `LazyColumn` автоматически перерисовывается.
- **Поиск**: состояние `searching` переключает список между `allProducts` и `searchResults`.
- **Валидация**: количество вводится только цифрами; при пустом названии или нулевом количестве показывается Toast.
- **Клавиатура**: для названия — `KeyboardType.Text`, для количества — `KeyboardType.Number`.

## Запуск

```bash
./gradlew assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`.

Проверка вручную: добавить несколько товаров, убедиться, что они появились в списке; найти товар по названию; нажать Clear; удалить товар по названию и убедиться, что строка исчезла. При наличии Android Studio можно открыть Database Inspector → `product_database` → таблица `products` и наблюдать изменения в реальном времени.

## История коммитов

- `Start project` — стартовый шаблон Empty Activity.
- `Добавлены зависимости Room, KSP, ViewModel и LiveData для Compose`.
- `Создана сущность Product (таблица products)`.
- `Создан DAO ProductDao для операций с базой данных`.
- `Создана база данных Room ProductRoomDatabase`.
- `Создан репозиторий ProductRepository`.
- `Создана ViewModel MainViewModel с инициализацией Room и репозитория`.
- `Настроена совместимость KSP со встроенной поддержкой Kotlin в AGP 9`.
- `Создан интерфейс инвентаризации и подключена MainViewModel`.
- `Обновлён README`.

## Технологии

Kotlin 2.2.10, Jetpack Compose (BOM 2026.02.01), Material 3, Room 2.8.3, KSP 2.2.10-2.0.2, Lifecycle 2.9.4, Gradle 9.6.0, AGP 9.4.1, `compileSdk = 37`, `minSdk = 27`.
