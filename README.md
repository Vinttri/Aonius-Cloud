# Aonius Cloud

Talk, Почта, Файлы и Календарь облака в одном приложении. / Talk, Mail, Files and Calendar of the cloud in one app.

## Установка / Install

| Система / System | Скачать / Download | Как поставить / How to install |
|---|---|---|
| **Mac, процессор Apple (M1 и новее)** | [Aonius Cloud 0.1.389 — Apple silicon (.dmg)](https://github.com/Vinttri/Aonius-Cloud/releases/download/v0.1.389/Aonius-Cloud-0.1.389-mac-arm64.dmg) | Откройте файл, перетащите Aonius Cloud в «Программы», запустите. / Open the file, drag Aonius Cloud to Applications, start it. |
| **Mac, процессор Intel** | [Aonius Cloud 0.1.389 — Intel (.dmg)](https://github.com/Vinttri/Aonius-Cloud/releases/download/v0.1.389/Aonius-Cloud-0.1.389-mac-x64.dmg) | То же. Какой у вас процессор: меню Apple → «Об этом Mac». / The same. Your chip: Apple menu → About This Mac. |
| **Windows 10/11** | [Aonius Cloud 0.1.389 — Windows x64 (.exe)](https://github.com/Vinttri/Aonius-Cloud/releases/download/v0.1.389/Aonius-Cloud-Setup-0.1.389-x64.exe) | При первой установке выберите диск и папку. Обновления сохранят этот путь. Если Windows предупреждает: «Подробнее» → «Выполнить в любом случае». / Choose a drive and folder on first install. Updates keep this location. If Windows warns: More info → Run anyway. |
| **Windows 11 на ARM** | [Aonius Cloud 0.1.389 — Windows ARM64 (.exe)](https://github.com/Vinttri/Aonius-Cloud/releases/download/v0.1.389/Aonius-Cloud-Setup-0.1.389-arm64.exe) | То же. / The same. |
| **Android** | [Aonius Cloud 0.1.365 — Android (.apk)](https://github.com/Vinttri/Aonius-Cloud/releases/download/v0.1.365/Aonius-Cloud-0.1.365-android.apk) | Откройте файл на телефоне и разрешите установку из этого источника. / Open the file on the phone and allow installing from this source. |
| **iPhone, iPad** | [Установить через TestFlight / Install via TestFlight](https://testflight.apple.com/join/sKbYzYBa) | 1. Поставьте из App Store приложение [TestFlight](https://apps.apple.com/app/testflight/id899247664). 2. На iPhone откройте ссылку **https://testflight.apple.com/join/sKbYzYBa** → «Принять» → «Установить». Код не нужен. / 1. Install the [TestFlight](https://apps.apple.com/app/testflight/id899247664) app from the App Store. 2. On the iPhone open **https://testflight.apple.com/join/sKbYzYBa** → Accept → Install. No code is needed. |

## Первый запуск / First start

1. Адрес облака / Cloud address: `cloud.animaccord.com`
2. Войдите своим обычным логином и паролем на странице облака. / Sign in with your usual login and password on the cloud page.
3. Разрешите уведомления, микрофон и камеру — они нужны для звонков. / Allow notifications, microphone and camera — calls need them.

## Обновления / Updates

Приложение обновляется само: «Настройки приложения» → «Обновления». На iPhone обновляет TestFlight.
The app updates itself: App Settings → Updates. On iPhone TestFlight updates it.

Все версии и что в них нового — в [Releases](https://github.com/Vinttri/Aonius-Cloud/releases). Список обновлений (`updates.json`) подписан; приложение ставит только файлы из него с совпадающей контрольной суммой (sha256).
All versions and what is new: [Releases](https://github.com/Vinttri/Aonius-Cloud/releases). The update list (`updates.json`) is signed; the app installs only files from it whose sha256 matches.
