# HLS Proxy для Android (TV / телефон)

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%D0%BE%D1%82%20%245-EA4AAA?labelColor=24292f&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/davnozdu) [![PayPal](https://img.shields.io/badge/PayPal-%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-00457C?labelColor=0070ba&logo=paypal&logoColor=white)](https://paypal.me/davnozdu) [![ЮMoney](https://davnozdu.github.io/support/badges/yoomoney.svg)](https://yoomoney.ru/to/41001241988579)

APK-обёртка, которая запускает локальный сервис **[HLS Proxy](https://www.hls-proxy.com/) 8.4.8** прямо на Android-устройстве — без Termux, root и ручной настройки. Предназначена для буферизации IPTV-потоков на приставке.

Делает то же, что инструкция для Termux, но в виде обычного приложения:
- запускает встроенный бинарник `hls-proxy` в фоне (foreground-сервис + wake-lock);
- автозапуск после включения устройства;
- интерфейс с пультом (Android TV) и тачем (телефон/планшет).

## Возможности

- **Пуск / Стоп / Перезапуск** прокси.
- **Статус**: «Работает / Остановлен» и текущий адрес `http://IP:порт`.
- **Смена порта** (по умолчанию `9393`).
- **Автозапуск** при загрузке (переключатель).
- Просмотр журнала работы.

Веб-интерфейс самого HLS Proxy (плейлисты, EPG, настройки) открывается в браузере по адресу из статуса: `http://IP_УСТРОЙСТВА:порт`. Плейлист отдаётся по `http://IP_УСТРОЙСТВА:порт/playlist.m3u8`.

## Технические детали

- Встраивается только сборка **`linux-arm64`** (64-битные Android TV приставки / телефоны, напр. Amlogic S905X5M).
- Бинарник статический (musl, Node.js 16) — исполняется на Android нативно, без proot/chroot. DNS работает напрямую.
- Бинарник кладётся в `jniLibs/arm64-v8a/libhlsproxy.so`, чтобы попасть в `nativeLibraryDir` — единственный каталог, откуда Android разрешает запуск исполняемых файлов.
- Рабочие файлы (`local.json`, кэш) хранятся в `filesDir/hls`; бинарник запускается с этой рабочей папкой и аргументами `-address 0.0.0.0 -port <порт>`.

## Сборка

Сборка идёт на **GitHub Actions** (`.github/workflows/build.yml`). Бинарник и конфиги скачиваются с `hls-proxy.com` на этапе сборки (с проверкой SHA-256) и встраиваются в APK — в репозитории их нет.

- Любой push в `main` или запуск workflow вручную → APK в артефактах сборки (`hls-proxy-apk`).
- Push тега `vX.Y` → APK дополнительно публикуется в Release.

Готовый `app-debug.apk` подписан debug-ключом и ставится сайдлоадом (никаких секретов/keystore не требуется).

### Локальная сборка (опционально)

Нужен JDK 17 и Android SDK. Перед сборкой положить файлы вручную:

```
app/src/main/jniLibs/arm64-v8a/libhlsproxy.so   # бинарник hls-proxy (linux-arm64)
app/src/main/assets/hls/default.json
app/src/main/assets/hls/groups.json
app/src/main/assets/hls/favicon.png
app/src/main/assets/hls/plugins/...
```

Затем: `gradle assembleDebug` (APK в `app/build/outputs/apk/debug/`).

## Установка на приставку

1. Скачать APK из Release или артефактов сборки.
2. Включить установку из неизвестных источников.
3. Установить (через файловый менеджер или `adb install`).
4. Открыть приложение → **Пуск**. Разрешить автозапуск/работу в фоне при запросе.
5. На другом устройстве открыть `http://IP_ПРИСТАВКИ:9393` и настроить плейлисты.

## Поддержать проект

Проект делается в свободное время и бесплатно. Если он сэкономил вам время — можно отблагодарить:

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%D0%BE%D1%82%20%245-EA4AAA?labelColor=24292f&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/davnozdu) [![PayPal](https://img.shields.io/badge/PayPal-%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-00457C?labelColor=0070ba&logo=paypal&logoColor=white)](https://paypal.me/davnozdu) [![ЮMoney](https://davnozdu.github.io/support/badges/yoomoney.svg)](https://yoomoney.ru/to/41001241988579)

Спонсорство по желанию: код и релизы остаются открытыми для всех.
