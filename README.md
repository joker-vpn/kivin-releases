<p align="center"><img src="art/hero.png" width="800" alt="Kivin — VPN-клиент для Android и Windows"></p>
<p align="center">
  <a href="https://github.com/joker-vpn/kivin-releases/releases/latest"><img alt="Версия" src="https://img.shields.io/github/v/release/joker-vpn/kivin-releases?label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=7051c5"></a>
</p>
<p align="center">
  <a href="https://github.com/joker-vpn/kivin-releases/releases/latest/download/Kivin-android-arm64.apk"><img src="art/b-android.png" width="250" alt="Скачать для Android 7.0+ ARM64"></a>
  <a href="https://github.com/joker-vpn/kivin-releases/releases/latest/download/Kivin-windows-setup.exe"><img src="art/b-windows.png" width="250" alt="Скачать для Windows 10 и 11, 64 бита"></a>
</p>
<p align="center"><a href="https://github.com/joker-vpn/kivin-releases/releases/latest">Другие сборки</a> · <a href="#start">Инструкция</a> · <a href="https://t.me/JokerVPN_help_bot">Поддержка</a></p>

<details>
<summary><strong>Как выглядит Kivin на Android</strong></summary>

<table>
<tr>
<td align="center" width="33%"><a href="screens/android-home.png"><img src="screens/android-home.png" width="232" alt="Kivin на Android — главный экран"></a><br><sub>Главный экран: трафик, срок подписки и кнопка подключения</sub></td>
<td align="center" width="33%"><a href="screens/android-apps.png"><img src="screens/android-apps.png" width="232" alt="Kivin на Android — выбор приложений"></a><br><sub>Выбор приложений: все, только отмеченные или все, кроме отмеченных</sub></td>
<td align="center" width="33%"><a href="screens/android-games.png"><img src="screens/android-games.png" width="232" alt="Kivin на Android — игровой режим"></a><br><sub>Игровой режим: игры идут напрямую, мимо VPN</sub></td>
</tr>
</table>

</details>

<a name="start"></a>

## <img src="art/connect.png" width="26" alt=""> Как подключиться

1. **Установите Kivin.** На Android откройте скачанный APK и, если система спросит, разрешите установку. На Windows запустите установщик.
2. **Скопируйте ссылку** в личном кабинете или боте своего сервиса. В боте Joker KVN Club откройте «Моя подписка» и нажмите на ссылку.
3. **Добавьте подписку в Kivin.** Нажмите «Добавить» или «+», вставьте ссылку и подтвердите добавление.
4. **Нажмите кнопку подключения.** При первом запуске Android попросит разрешение на VPN.

**Нет ссылки?** [Как получить подписку в Joker KVN Club](https://joker-kvn.club/connect/) · [Где найти свою ссылку](https://joker-kvn.club/instrukcii/ssylka-podpiska/)

Не публикуйте ссылку на подписку в чате или на скриншоте. Она даёт доступ к вашей подписке.

<details>
<summary><b>Другие сборки и помощь с установкой</b></summary>

Откройте [последний выпуск](https://github.com/joker-vpn/kivin-releases/releases/latest) и найдите раздел **Assets**. Номер версии в имени файла меняется.

- **Android ARM64** — основной вариант для современных телефонов. Файл `Kivin-android-arm64.apk` совпадает со сборкой `arm64-v8a.apk`.
- **Android ARM 32 бита** — выберите файл с окончанием `armeabi-v7a.apk`.
- **Android x86-64** — для совместимых эмуляторов и Chromebook выберите `x86_64.apk`.
- **Windows с установкой** — `Kivin-windows-setup.exe`. Для установки сетевого адаптера нужны права администратора.
- **Windows без установки** — распакуйте архив с окончанием `windows-x64.zip` и запустите `Kivin.exe`. В этой версии ссылки из браузера и Telegram нужно вставлять вручную.

Windows может показать окно «Система Windows защитила ваш компьютер»: у установщика пока нет цифровой подписи. Если файл скачан с этой страницы, нажмите «Подробнее» → «Выполнить в любом случае». Сомневаетесь — сверьте SHA-256 файла с суммой, указанной в **Assets**, или напишите в поддержку.

</details>

## <img src="art/features.png" width="26" alt=""> Возможности

- **Игровой режим.** Добавьте игру в «Мои игры», чтобы она подключалась напрямую.
- **Умный режим.** Банки, игры и российские сайты могут открываться напрямую. Для других сайтов можно задать свои правила.
- **Выбор приложений.** Укажите, какие приложения на телефоне или программы на компьютере будут использовать VPN.
- **Управление подпиской.** В Kivin видны остаток трафика и срок действия. Приложение напомнит о продлении и сообщит о новой версии.

<details>
<summary><b>Дополнительные настройки и совместимость</b></summary>

- **Соединение.** Автоматический выбор сервера, повторное подключение при обрыве и проверка сети.
- **Домашние устройства.** Через «Раздать VPN по Wi-Fi» можно подключить другие устройства с помощью логина и пароля.
- **Фильтры и оформление.** Режим «Без рекламы», тёмная тема, фоны и резервная копия подписок.
- **Android.** Плитка в шторке, уведомление о подключении и системный режим «Постоянная VPN».
- **Windows.** Системный прокси, горячие клавиши, запуск вместе с Windows и режим «Без VPN — без интернета». При закрытии окна Kivin остаётся в области уведомлений.
- **Протоколы.** VLESS, Reality и XHTTP на ядре sing-box. Поддерживаются подписки 3x-ui и Marzban.

</details>

## <img src="art/help.png" width="26" alt=""> Помощь

Если подключение не работает, проверьте, не запущен ли другой VPN-клиент. В Kivin откройте **Настройки → Помощь**. Оттуда можно проверить сеть и отправить отчёт в поддержку.

[Написать в поддержку в Telegram](https://t.me/JokerVPN_help_bot)

<details>
<summary><b>Проверка файлов и лицензия</b></summary>

Отпечаток сертификата подписи APK (SHA-256):

```
B4:32:6C:2D:28:E3:E0:6F:CC:17:07:93:CE:3F:10:E6:63:F6:0E:5F:7F:1C:FD:9C:DB:9D:CA:59:6F:63:8D:93
```

Контрольные суммы отдельных файлов приведены в разделе **Assets** [последнего выпуска](https://github.com/joker-vpn/kivin-releases/releases/latest).

Kivin использует ядро [sing-box](https://github.com/SagerNet/sing-box) и распространяется по лицензии GPL-3.0. Исходный код можно получить по запросу.
Флаги стран в версии для Windows — [Twemoji](https://github.com/jdecked/twemoji), лицензия [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).

</details>

