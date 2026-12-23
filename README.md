<a href="https://prismaone.org/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/prisma-dark.svg">
    <img src="assets/prisma-light.svg" width="100%" alt="PRISMA ONE VPN для Android и Windows — открыть сайт">
  </picture>
</a>

<p align="center">
  <a href="https://github.com/Nemat0-0/PRISMA/releases/download/android-v0.2.2/PRISMA-0.2.2.apk"><img src="assets/android.svg" width="252" alt="Скачать PRISMA ONE 0.2.2 для Android 8.0 и новее"></a>
  <a href="https://github.com/Nemat0-0/PRISMA/releases/download/v0.8.2/PRISMA-Setup-0.8.2-win-x64.exe"><img src="assets/windows.svg" width="252" alt="Скачать PRISMA ONE 0.8.2 для Windows x64"></a>
</p>

<p align="center">
  <a href="https://github.com/Nemat0-0/PRISMA/releases">Предварительные версии</a><br>
  Android 0.2.2 · Windows 0.8.2
</p>

<p align="center">
  <a href="https://prismaone.org/">Официальный сайт PRISMA ONE</a><br>
  <a href="https://t.me/PrismaOneVPN_bot?start=apk">APK в Telegram</a> ·
  <a href="https://t.me/PrismaOneVPN">Канал</a>
</p>

## Первое подключение

1. Установите PRISMA ONE и нажмите **Войти через Telegram**.
2. Сверьте шесть цифр в приложении и [в чате с ботом](https://t.me/PrismaOneVPN_bot). Подтвердите только свой запрос.
3. Вернитесь в PRISMA ONE. На Android нажмите **Подключить**, на Windows выберите **Системный VPN** и нажмите на призму.

При первом запуске бота вы получите 10 ГБ на 24 часа для одного устройства.

<details>
<summary><strong>Android 8.0+</strong>　Как установить APK</summary>

1. Скачайте [PRISMA ONE 0.2.2](https://github.com/Nemat0-0/PRISMA/releases/download/android-v0.2.2/PRISMA-0.2.2.apk) для Android 8.0 и новее или выберите **Получить APK в Telegram** в [меню бота](https://t.me/PrismaOneVPN_bot?start=apps). Откройте файл `PRISMA-0.2.2.apk` из папки **Загрузки**.
2. Нажмите **Установить**. Если Google Play Защита предложит проверить приложение, запустите проверку и дождитесь результата.
3. Войдите через Telegram и нажмите **Подключить**. При первом подключении Android запросит разрешение на VPN.

Уже есть 0.1.0? Откройте APK и нажмите **Обновить**. Вход и настройки сохранятся. С версии 0.1.1 PRISMA ONE ищет обновления при запуске. Для ручной проверки откройте **Настройки → Проверить обновления**. Установку подтверждает владелец телефона.

Если установка прервётся, проверьте размер файла — **38 502 150 байт**. Для обращения в [поддержку](https://t.me/PrismaOneVPN_bot?start=support) пригодятся модель телефона, версия Android и точный текст ошибки.

[Установка, обновление и ошибки подключения на Android](https://prismaone.org/android/)

</details>

<details>
<summary><strong>Windows x64</strong>　Как выбрать режим</summary>

1. Скачайте [PRISMA ONE 0.8.2 для Windows x64](https://github.com/Nemat0-0/PRISMA/releases/download/v0.8.2/PRISMA-Setup-0.8.2-win-x64.exe). У этого выпуска пока нет подписи издателя Windows. Сверьте контрольную сумму перед запуском.
2. Установите приложение с правами администратора. Во время установки PRISMA ONE скачает [сетевой компонент](https://github.com/SagerNet/sing-box/releases/tag/v1.14.9) с GitHub и проверит его.
3. После входа выберите **Системный VPN** и нажмите на призму. Этот режим подключает весь компьютер. Для отдельных программ выберите режим **Для приложений** и укажите в них адрес прокси из PRISMA ONE.

**Обновление.** Начиная с версии 0.6.7 откройте **Настройки → Обновления**. Для перезапуска отключите VPN. Более раннюю версию закройте через значок в трее и установите новую поверх неё.

[Режимы VPN и блокировка сети в Windows](https://prismaone.org/windows/)

</details>

<details>
<summary><strong>Проверка файлов</strong>　SHA-256</summary>

Сравните хеш скачанного файла с контрольной суммой для своей версии. При несовпадении не запускайте файл.

| Предварительные выпуски | Файл | SHA-256 |
| --- | --- | --- |
| [Android 0.2.2](https://github.com/Nemat0-0/PRISMA/releases/tag/android-v0.2.2) | APK · 38,5 МБ | [Сумма APK](https://github.com/Nemat0-0/PRISMA/releases/download/android-v0.2.2/PRISMA-0.2.2.apk.sha256) |
| [Windows 0.8.2](https://github.com/Nemat0-0/PRISMA/releases/tag/v0.8.2) | EXE · 55,5 МБ | [Сумма EXE](https://github.com/Nemat0-0/PRISMA/releases/download/v0.8.2/SHA256SUMS.txt) |

В Windows откройте PowerShell в папке с файлом и выполните команду для своей платформы.

```powershell
Get-FileHash .\PRISMA-0.2.2.apk -Algorithm SHA256
Get-FileHash .\PRISMA-Setup-0.8.2-win-x64.exe -Algorithm SHA256
```
</details>

## Второе устройство

На телефоне и компьютере используйте один аккаунт Telegram. Если мест нет, откройте на компьютере **Аккаунт → Устройства** и отключите старое устройство.

[Как войти с ключом, QR-кодом или через Telegram](https://prismaone.org/help/login/)

<details>
<summary><strong>Без Telegram</strong>　QR-код или восемь цифр</summary>

Подтвердите вход на устройстве, где вы уже вошли в PRISMA ONE. Обновите оба приложения и убедитесь, что на тарифе есть свободное место.

1. На новом устройстве выберите **Через другое устройство**. Появятся QR-код и восемь цифр.
2. На устройстве с действующим входом откройте **Аккаунт → Подтвердить вход**. Отсканируйте QR телефоном или введите цифры вручную.
3. Сверьте цифры и платформу. Подтвердите только свой запрос и дождитесь завершения входа. Код действует пять минут. Никому его не отправляйте.

</details>

<details>
<summary><strong>С ключом</strong>　Telegram на другом устройстве</summary>

Откройте в боте **Ключ входа → Получить ключ**. В PRISMA ONE выберите **Войти с ключом** и введите его в течение пяти минут. Сверьте цифры на двух экранах и подтвердите запрос в Telegram.

Если у вас есть номер аккаунта без привязки к Telegram, на компьютере выберите **Вход по номеру**, затем **Аккаунт → Telegram → Привязать Telegram**.
</details>

## Доступ и оплата

В [меню тарифов](https://t.me/PrismaOneVPN_bot?start=plans) можно один раз добавить к пробному периоду три дня и 10 ГБ. «Базовый» действует 30 дней и позволяет подключить три устройства. Автосписаний нет.

[Условия и возвраты](https://prismaone.org/terms/) · [Какие данные использует PRISMA ONE](https://prismaone.org/privacy/)

<details>
<summary><strong>Как получить три дня за приглашение</strong></summary>

Отправьте другу [свою ссылку](https://t.me/PrismaOneVPN_bot?start=ref) до его первого запуска бота. После первой оплаты «Базового» вы оба получите по три дня. Продление пробного периода не учитывается. При возврате оплаты бонус отменяется.
</details>

По вопросам оплаты отправьте [боту](https://t.me/PrismaOneVPN_bot) команду `/paysupport`. Ключи входа и коды подтверждения никому не передавайте.

<a href="https://prismaone.org/#faq"><img src="assets/manta.svg" width="100%" alt="Открыть частые вопросы на сайте PRISMA ONE"></a>

<p align="center">
  <a href="https://prismaone.org/#faq">Частые вопросы</a> ·
  <a href="https://t.me/PrismaOneVPN_bot?start=support">Поддержка</a> ·
  <a href="https://t.me/PrismaOneVPN">Канал</a>
</p>
