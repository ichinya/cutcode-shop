# CutCode Shop

Интернет-магазин с каталогом товаров, фильтрацией по бренду и цене, корзиной, оформлением заказов и авторизацией пользователей.

Приложение использует Laravel 10, MySQL и шаблоны Blade. За сборку JavaScript и стилей отвечает Vite 8. Для оформления используются Tailwind CSS 3 и Sass. Тесты написаны на PHPUnit 10.

## Требования

- PHP `^8.3` с расширением `pdo_mysql` для подключения к MySQL и расширениями, необходимыми зависимостям Composer.
- Composer для установки PHP-зависимостей.
- MySQL с поддержкой полей JSON и полнотекстовых индексов `FULLTEXT`.
- Node.js `^20.19.0 || >=22.12.0` и npm. Этот диапазон версий Node.js указан для Vite и `laravel-vite-plugin` в `package-lock.json`.

## Установка

Выполняйте команды из корня проекта. Если `.env` уже существует, сохраните его и сверьте переменные с `.env.example`. Следующая команда создаст `.env` только при отсутствии файла.

```sh
test -f .env || cp .env.example .env
composer install
npm ci
```

## Настройка окружения

В `.env` укажите параметры локального окружения:

| Переменные | Назначение |
| --- | --- |
| `APP_ENV` | Для локальной разработки используйте `local`. |
| `APP_URL` | Адрес приложения, например `http://127.0.0.1:8000`. Он используется в том числе для ссылок на изображения. |
| `DB_CONNECTION` | Драйвер базы данных — `mysql`. |
| `DB_HOST`, `DB_PORT` | Адрес и порт сервера MySQL. |
| `DB_DATABASE` | Имя локальной базы магазина. |
| `DB_USERNAME`, `DB_PASSWORD` | Данные для подключения к локальной базе. |

Если `APP_KEY` пуст, сгенерируйте ключ приложения:

```sh
php artisan key:generate
```

Для входа через GitHub предусмотрены `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` и `GITHUB_CLIENT_CALLBACK`. Параметры почты задаются переменными `MAIL_*`. Настраивайте эти интеграции по мере необходимости.

Храните ключи и пароли только в локальных файлах окружения. `.env` и `.env.testing` исключены из Git. Не добавляйте секреты в `.env.example`.

## Подготовка базы данных

Создайте в MySQL пустую базу с именем из `DB_DATABASE` и предоставьте локальному пользователю права на выполнение миграций. Затем запустите:

```sh
php artisan shop:install
```

Команда вызывает `storage:link` для создания ссылки `public/storage` на `storage/app/public`, затем выполняет миграции (`migrate`).

Чтобы дополнительно заполнить каталог демонстрационными данными, выполните:

```sh
php artisan db:seed
```

`DatabaseSeeder` создаёт бренды, категории, товары, свойства и варианты опций. При установке он автоматически не запускается.

## Локальный запуск

В одном терминале запустите сервер Laravel:

```sh
php artisan serve
```

Во втором терминале запустите Vite для разработки:

```sh
npm run dev
```

Откройте адрес, который вывел `php artisan serve`. Главная страница доступна по пути `/`, каталог — по `/catalog`.

Для разовой сборки ресурсов без запущенного сервера Vite выполните:

```sh
npm run build
```

## Тесты

PHPUnit запускает наборы `Unit` и `Feature` из `tests/Unit` и `tests/Feature`. В `phpunit.xml` заданы окружение `testing` и подключение `mysql`.

**Создайте отдельную базу MySQL для тестов.** Часть тестов использует `RefreshDatabase`, поэтому таблицы выбранной базы могут быть пересозданы. Не используйте базу разработки или рабочую базу магазина.

Если `.env.testing` уже существует, сохраните его настройки. Создайте файл только при его отсутствии.

```sh
test -f .env.testing || cp .env.example .env.testing
```

В `.env.testing` задайте `APP_ENV=testing`, `DB_CONNECTION=mysql` и укажите `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` для тестовой базы. Учтите, что переменные системного окружения имеют приоритет над `.env.testing`: если `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` или `DATABASE_URL` заданы на уровне системы или оболочки, Laravel применит их вместо значений файла. Проверьте `DATABASE_URL` в `.env.testing` и в системном окружении: если он задан, Laravel использует его в приоритетном порядке, и он переопределяет `DB_DATABASE` и остальные параметры `DB_*`, даже когда они указаны корректно. Удалите `DATABASE_URL` из `.env.testing` и из переменных системного окружения либо убедитесь, что он указывает на ту же тестовую базу.

Сначала сбросьте кеш конфигурации. Это позволит Laravel прочитать `.env.testing` при генерации ключа. Вторую команду выполняйте только для нового тестового окружения с пустым `APP_KEY`.

```sh
php artisan config:clear
php artisan key:generate --env=testing
```

Шаблоны Blade подключают ресурсы через `@vite`. Если сервер Vite не запущен, перед тестами соберите ресурсы командой `npm run build`.

**Перед запуском тестов проверьте фактическое подключение, а не только файлы настроек.** Часть тестов использует `RefreshDatabase`, поэтому таблицы подключённой базы будут пересозданы при запуске. Сверка `.env.testing` не подтверждает реальное подключение: из-за `DATABASE_URL`, переменных системного окружения (`DB_HOST`, `DB_DATABASE`) или кеша конфигурации Laravel может подключиться к другой базе. Запустите tinker в окружении `testing`:

```sh
php artisan config:clear
php artisan tinker --env=testing
```

и выполните запрос:

```php
DB::select('SELECT DATABASE() AS `database`, @@hostname AS `hostname`, @@port AS `port`');
```

Сверьте `database` с именем выделенной тестовой базы (значение `DB_DATABASE` в `.env.testing` с учётом `DATABASE_URL`). `@@hostname` и `@@port` возвращают внутреннее имя и порт сервера MySQL. В Docker эти значения могут отличаться от адреса и порта, по которым Laravel подключается к MySQL. Учитывайте это при сверке сервера.

Tinker не загружает переменные из `phpunit.xml`, поэтому подключение PHPUnit может отличаться от проверенного в Tinker. **Перед запуском тестов с `RefreshDatabase` сверьте все переопределения `DB_*` и `DATABASE_URL` в `phpunit.xml` с параметрами проверенного подключения к выделенной тестовой базе и устраните расхождения.** Если проверка подключения не подтвердила выделенную тестовую базу или в настройках PHPUnit остались расхождения, запускать тесты нельзя. `RefreshDatabase` может пересоздать таблицы другой базы.

Запустите все тесты:

```sh
php artisan test
```

Для запуска отдельного набора используйте одну из команд:

```sh
php artisan test --testsuite=Unit
php artisan test --testsuite=Feature
```

## Архитектура

[RouteServiceProvider](app/Providers/RouteServiceProvider.php) подключает классы из [app/Routing](app/Routing), которые связывают маршруты с контроллерами. Например, запрос к `/catalog` проходит через следующие части приложения:

1. [CatalogRegistrar](app/Routing/CatalogRegistrar.php) задаёт маршрут с необязательной категорией и подключает `CatalogViewMiddleware`.
2. [CatalogController](app/Http/Controllers/CatalogController.php) передаёт категорию в [CatalogViewModel](app/View/ViewModels/CatalogViewModel.php) и выбирает [шаблон каталога](resources/views/catalog/index.blade.php).
3. `CatalogViewModel` получает категории и формирует список товаров с учётом поиска, категории, фильтров, сортировки и разбивки на страницы.

В [src/Domain](src/Domain) код сгруппирован по областям магазина: `Auth` (авторизация), `Catalog` (каталог), `Product` (товары), `Cart` (корзина) и `Order` (заказы). Например, этапы оформления заказа находятся в [Order/Processes](src/Domain/Order/Processes).

В [src/Services/Telegram](src/Services/Telegram) находится клиент Telegram Bot API, а в [src/Support](src/Support) — общие классы и функции, включая объект цены `Price`. Соответствие пространств имён каталогам задано в разделе `autoload` файла [composer.json](composer.json).

## Участие в разработке

- При редактировании файлов используйте настройки [.editorconfig](.editorconfig): UTF-8, окончания строк LF и отступы в четыре пробела, для YAML — в два пробела.
- Для форматирования PHP-кода в зависимостях для разработки предусмотрен Laravel Pint. Чтобы отформатировать отдельный файл, передайте его путь команде `./vendor/bin/pint`.
- При добавлении тестов ориентируйтесь на существующие примеры: [PriceTest](tests/Unit/Support/ValueObjects/PriceTest.php) для модульных тестов и [CartControllerTest](tests/Feature/App/Http/Controllers/CartControllerTest.php) для тестов HTTP-запросов. Подготовка отдельной базы и команды запуска описаны в разделе [«Тесты»](#тесты).
