<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/home-desktop-dark.png">
    <img src="screenshots/home-desktop-light.png" alt="Axel на Windows" width="820">
  </picture>
</p>

<h1 align="center">Axel</h1>

<p align="center">
  Клиент для подписок Xray на Windows и Android.<br>
  Добавьте ссылку от провайдера и подключайтесь одной кнопкой.
</p>

<p align="center">
  <a href="https://github.com/Alex0neS/axel-releases/releases/latest/download/Axel-setup-x64.exe"><b>Скачать для Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Alex0neS/axel-releases/releases/latest/download/Axel-android.apk"><b>Скачать для Android</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Alex0neS/axel-releases/releases">Все версии</a>
</p>

<p align="center">
  <img alt="Последняя версия" src="https://img.shields.io/github/v/release/Alex0neS/axel-releases?label=версия&color=0b63d6">
  <img alt="Windows 10 и 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0b63d6">
  <img alt="Android 7 и новее" src="https://img.shields.io/badge/Android-7%2B-3ddc84">
  <img alt="Статус" src="https://img.shields.io/badge/статус-бета-f59e0b">
</p>

## Что умеет

- **Подписки провайдера.** Ссылка, файл или текст из буфера. Список серверов, трафик и срок подписки обновляются сами.
- **Одна кнопка.** Подключение, смена сервера на лету, таймер сессии.
- **Задержка до каждого сервера.** В миллисекундах, полосками или точками. Можно проверить все серверы сразу, а при запуске подключаться к самому быстрому.
- **Режимы на Windows.** Системный прокси без прав администратора или TUN для всех приложений. Для TUN можно выбрать движок: Xray, tun2proxy или sing-box. Дополнительные движки скачиваются по запросу и проверяются по контрольной сумме.
- **Приложения через VPN.** Выберите, какие программы идут через подключение (экспериментально).
- **Правила маршрутизации.** Профили правил от провайдера или свои: какие сайты идут напрямую, а какие через подключение.
- **Статистика.** Скорость за минуту и за сессию, сколько ушло через прокси и сколько напрямую.
- **Светлая и тёмная тема**, выбор цвета акцента, масштаб интерфейса.
- **Оформление провайдера.** Провайдер может задать название, логотип и цвета, тогда Axel выглядит как его приложение.
- **Обновления в один клик.** Axel сам сообщает о новой версии. Файл обновлений подписан, установщик проверяется по SHA-256.

## Скриншоты

<table>
  <tr>
    <td width="33%"><img src="screenshots/home-phone-light.png" alt="Android, светлая тема"></td>
    <td width="33%"><img src="screenshots/home-phone-dark.png" alt="Android, тёмная тема"></td>
    <td width="33%" valign="top"><img src="screenshots/stats-desktop-dark.png" alt="Статистика"><br><br><img src="screenshots/home-desktop-dark.png" alt="Windows, тёмная тема"></td>
  </tr>
</table>

## Установка

**Windows 10 и 11 (x64).** Скачайте [Axel-setup-x64.exe](https://github.com/Alex0neS/axel-releases/releases/latest/download/Axel-setup-x64.exe) и запустите. Права администратора для установки не нужны. Для режима TUN Axel один раз попросит разрешение Windows.

**Android 7 и новее.** Скачайте [Axel-android.apk](https://github.com/Alex0neS/axel-releases/releases/latest/download/Axel-android.apk) и откройте файл. Android может попросить разрешить установку из этого источника.

После установки нажмите «+» и вставьте ссылку на подписку от своего провайдера.

Сборки для App Store и Google Play обновляются через магазины.

## Проверка файлов

К каждому релизу приложены `SHA256SUMS.txt` и подписанный манифест `latest.json`. Проверить скачанный файл в PowerShell:

```powershell
Get-FileHash .\Axel-setup-x64.exe -Algorithm SHA256
```

Хэш должен совпасть со строкой в `SHA256SUMS.txt` этого релиза.

Приложение проверяет обновления по адресу `https://github.com/Alex0neS/axel-releases/releases/latest/download/latest.json`.

## О репозитории

Здесь публикуются только готовые сборки Axel и манифест обновлений, исходного кода здесь нет. Axel сейчас в бете: если что-то работает не так, напишите своему провайдеру.

Axel не продаёт и не раздаёт серверы. Нужна подписка от провайдера.
