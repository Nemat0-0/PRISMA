<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/prisma-dark.svg">
  <img src="assets/prisma-light.svg" width="100%" alt="PRISMA VPN для Android и Windows">
</picture>

<p align="center">
  <a href="https://github.com/Nemat0-0/PRISMA/releases/download/android-v0.1.2/PRISMA-0.1.2.apk"><img src="assets/android.svg" width="244" alt="Скачать для Android"></a>
  <a href="https://github.com/Nemat0-0/PRISMA/releases/download/v0.7.2/PRISMA-Setup-0.7.2-win-x64.exe"><img src="assets/windows.svg" width="244" alt="Скачать для Windows"></a>
</p>

<p align="center">
  <a href="https://t.me/PrismaOneVPN_bot?start=apk">APK в Telegram</a> · <a href="https://github.com/Nemat0-0/PRISMA/releases">Версии</a> · <a href="https://t.me/PrismaOneVPN_bot?start=support">Поддержка</a>
</p>

## Как подключиться

В PRISMA нажмите **Войти через Telegram**. Сверьте шесть цифр в приложении и в [чате с ботом](https://t.me/PrismaOneVPN_bot). Подтвердите свой вход и вернитесь в приложение. На телефоне и компьютере используйте один аккаунт Telegram.

**Если Telegram недоступен**, а на телефоне или компьютере вы уже вошли в PRISMA, обновите оба приложения. На новом устройстве нажмите **Через другое устройство**. На том, где сохранился вход, откройте **Аккаунт → Подтвердить вход**, введите код с нового устройства и убедитесь, что подтверждаете свой вход. Код действует пять минут. Лимит устройств зависит от тарифа.

<details>
<summary><strong>Android</strong>　Установка APK и первый запуск</summary>

1. Скачайте [PRISMA 0.1.2](https://github.com/Nemat0-0/PRISMA/releases/download/android-v0.1.2/PRISMA-0.1.2.apk) для Android 8.0 и новее или выберите **Получить APK в Telegram** в [меню бота](https://t.me/PrismaOneVPN_bot?start=apps). Откройте файл `PRISMA-0.1.2.apk` из папки **Загрузки**.
2. Нажмите **Установить**. Если Google Play Защита предложит проверить приложение, запустите проверку и дождитесь результата.
3. Войдите через Telegram и нажмите **Подключить**. При первом подключении Android запросит разрешение на VPN.

Уже есть 0.1.0? Откройте APK и нажмите **Обновить**. Вход и настройки сохранятся. С версии 0.1.1 PRISMA ищет обновления при запуске. Для ручной проверки откройте **Настройки → Проверить обновления**. Установку подтверждает владелец телефона.

Если установка прервётся, проверьте размер файла — **29 199 742 байт**. Для обращения в [поддержку](https://t.me/PrismaOneVPN_bot?start=support) пригодятся модель телефона, версия Android и точный текст ошибки.

</details>

<details>
<summary><strong>Windows</strong>　Установка и выбор режима</summary>

1. Скачайте [PRISMA 0.7.2 для Windows x64](https://github.com/Nemat0-0/PRISMA/releases/download/v0.7.2/PRISMA-Setup-0.7.2-win-x64.exe). У этого выпуска пока нет подписи издателя Windows. Сверьте контрольную сумму перед запуском.
2. Установите приложение с правами администратора. Во время установки PRISMA скачает [сетевой компонент](https://github.com/SagerNet/sing-box/releases/tag/v1.14.9) с GitHub и проверит его.
3. После входа выберите **Системный VPN** и нажмите на призму. Этот режим подключает весь компьютер. Для отдельных программ выберите режим **Для приложений** и укажите в них адрес прокси из PRISMA.

**Обновление.** Начиная с версии 0.6.7 откройте **Настройки → Обновления**. Для перезапуска отключите VPN. Более раннюю версию закройте через значок в трее и установите новую поверх неё.

</details>

<details>
<summary><strong>Вход</strong>　Если Telegram на другом устройстве</summary>

Откройте в боте **Ключ входа → Получить ключ**. В PRISMA выберите **Войти с ключом** и введите его в течение пяти минут. Сверьте цифры на двух экранах и подтвердите запрос в Telegram.

Если у вас есть номер аккаунта без привязки к Telegram, на компьютере выберите **Вход по номеру**, затем **Аккаунт → Telegram → Привязать Telegram**.

</details>

<details>
<summary><strong>Файлы</strong>　Как проверить SHA-256</summary>

Сравните хеш скачанного файла с контрольной суммой для своей версии. При несовпадении не запускайте файл.

| Предварительные выпуски | Файл | SHA-256 |
| --- | --- | --- |
| [Android 0.1.2](https://github.com/Nemat0-0/PRISMA/releases/tag/android-v0.1.2) | APK · 29,2 МБ | [Сумма APK](https://github.com/Nemat0-0/PRISMA/releases/download/android-v0.1.2/PRISMA-0.1.2.apk.sha256) |
| [Windows 0.7.2](https://github.com/Nemat0-0/PRISMA/releases/tag/v0.7.2) | EXE · 55,2 МБ | [Сумма EXE](https://github.com/Nemat0-0/PRISMA/releases/download/v0.7.2/SHA256SUMS.txt) |

В Windows откройте PowerShell в папке с файлом и выполните команду для своей платформы.

```powershell
Get-FileHash .\PRISMA-0.1.2.apk -Algorithm SHA256
Get-FileHash .\PRISMA-Setup-0.7.2-win-x64.exe -Algorithm SHA256
```

</details>

## Доступ и устройства

Пробный доступ на 24 часа включает 10 ГБ на одном устройстве. В [тарифах](https://t.me/PrismaOneVPN_bot?start=plans) можно один раз добавить три дня и 10 ГБ или подключить «Базовый» на 30 дней для трёх устройств. Автосписаний нет.

<details>
<summary>Как получить три дня за приглашение</summary>

Отправьте другу [свою ссылку](https://t.me/PrismaOneVPN_bot?start=ref) до его первого запуска бота. После первой оплаты «Базового» вы оба получите по три дня. Продление пробного периода не учитывается. При возврате оплаты бонус отменяется.

</details>

Если закончились места, откройте **Аккаунт → Устройства** на компьютере и отключите старое устройство. По вопросам оплаты отправьте [боту](https://t.me/PrismaOneVPN_bot) команду `/paysupport`. Ключи входа и коды подтверждения никому не передавайте.
