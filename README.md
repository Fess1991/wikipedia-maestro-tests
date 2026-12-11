# Автотесты Maestro для мобильного приложения Wikipedia (Android)

Учебный проект: 7 UI/E2E-сценариев на [Maestro](https://maestro.mobile.dev) для открытого приложения Wikipedia (`org.wikipedia`).

## Что внутри
| Файл | Что проверяет |
|---|---|
| `flows/01_launch_and_skip_onboarding.yaml` | Запуск, пропуск онбординга, нижняя навигация |
| `flows/02_search_article.yaml` | Поиск статьи и её открытие |
| `flows/03_search_no_results.yaml` | Негативный поиск без результатов |
| `flows/04_scroll_article.yaml` | Скролл статьи (WebView) |
| `flows/05_bottom_navigation.yaml` | Переключение вкладок |
| `flows/06_open_settings.yaml` | Открытие настроек и возврат |
| `flows/07_search_persists_after_restart.yaml` | Перезапуск приложения без сбоев |
| `flows/_common/` | Переиспользуемые под-флоу (аналог Page Object) |

Селекторы заданы по видимому тексту на английском и русском (`"Search|Поиск"`), чтобы тесты не зависели от языка устройства.

## Запуск локально
1. Установите Android Studio, создайте эмулятор (Device Manager → образ **с Google Play**, API 34).
2. Установите Maestro: `curl -Ls "https://get.maestro.mobile.dev" | bash`, проверьте `maestro --version`.
3. Установите приложение Wikipedia на эмулятор (из Google Play или `adb install wikipedia.apk`).
4. Запустите: `maestro test flows/`  (один сценарий: `maestro test flows/02_search_article.yaml`).
5. Если элемент не находится — `maestro studio` покажет дерево элементов; поправьте текст в YAML.

## Запуск на облачной ферме устройств
Пример: BrowserStack App Automate (поддерживает Maestro) или Maestro Cloud. Условия бесплатных тарифов меняются — проверьте на сайте. Общая схема: загрузить APK и папку `flows`, выбрать устройства, запустить, сохранить скриншот/ссылку отчёта в раздел «Результаты» ниже.

## Результаты запусков
_Заполните после своих запусков: дата, устройство/версия ОС, сколько сценариев прошло, найденные проблемы._

## Запуск на BrowserStack из GitHub Actions
1. Зарегистрируйтесь на BrowserStack, возьмите Username и Access Key (Account & Profile).
2. В репозитории: Settings -> Secrets and variables -> Actions -> New repository secret. Добавьте `BROWSERSTACK_USERNAME` и `BROWSERSTACK_ACCESS_KEY`.
3. Положите `wikipedia.apk` в папку `apk/` и закоммитьте.
4. Вкладка Actions -> BrowserStack Maestro -> Run workflow.
5. Результаты смотрите в дашборде App Automate.

## CI
`.github/workflows/maestro.yml` — черновик запуска на эмуляторе в GitHub Actions (ручной запуск).
