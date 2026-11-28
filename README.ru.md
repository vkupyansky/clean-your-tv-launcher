[![English](https://img.shields.io/badge/English-181717?style=for-the-badge)](README.md)

# Сборки лаунчера Clean Your TV

Архивные сборки лаунчера Clean Your TV для Android TV с индикатором заряда Bluetooth-пульта. Более свежая сборка работает в паре с отдельным приложением Remote Battery.

[Скачать APK и контрольные суммы](https://github.com/vkupyansky/clean-your-tv-launcher/releases/tag/v3.1)

## Какую сборку выбрать

| APK | Что делает |
| --- | --- |
| `clean-your-tv-launcher-3.1.apk` | Показывает заряд из Remote Battery в верхней строке, если индикатор включён в теме. |
| `remote-battery-1.0.apk` | Читает заряд сопряжённого Bluetooth LE-пульта и показывает его в отдельной панели. |
| `clean-your-tv-launcher-3.0.apk` | Ранняя сборка в одном APK, которая читает заряд напрямую. |

## Установка

Понадобится Android TV или Google TV с Android 8.0 и новее, сопряжённый Bluetooth LE-пульт и [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools). Подключитесь по ADB через настройки отладки на устройстве и проверьте, что оно отображается в `adb devices`.

В папке со скачанными файлами установите лаунчер 3.1 и дополнение:

```sh
adb install -r remote-battery-1.0.apk
adb install -r clean-your-tv-launcher-3.1.apk
adb shell am start -n io.github.vkupyansky.remotebattery/.BatteryActivity
```

Откройте панель и разрешите доступ к ближайшим устройствам, если Android спросит. Нажмите **Read now**, пока пульт активен. В Clean Your TV подтвердите отображение карточки Remote Battery, если лаунчер предложит её добавить.

Чтобы добавить индикатор в верхнюю строку 3.1, внесите этот ключ в JSON-объект существующей темы, сохранив остальные настройки. Примените тему по [инструкции Clean Your TV](https://github.com/Gathin23/cleanyourtv/tree/095b71ad93d99ea28d94d97b06385709d354b795/themes).

```json
{
  "remote_battery": "io.github.vkupyansky.remotebattery"
}
```

Для пробного запуска лаунчера выполните `adb shell am start -n com.gathin.tvhome/.MainActivity`. По завершении отключите отладку в настройках ТВ.

## Совместимость и проверка

- Пульт должен предоставлять заряд через стандартный Bluetooth LE Battery Service. Спящий или неподдерживаемый пульт может не ответить.
- Архивные APK подписаны отладочным сертификатом Android. Поверх приложения с тем же именем пакета и другим сертификатом они не установятся. Лаунчер 3.0 служит альтернативой 3.1, у обеих сборок одно имя пакета.
- Проверены целостность ZIP, метаданные пакетов и подписи всех трёх APK. Установку на реальном устройстве и чтение заряда повторно не проверяли.
- Для проверки скачанных файлов запустите `shasum -a 256 -c SHA256SUMS` в папке с тремя APK и файлом контрольных сумм.

## Авторы и лицензии

Сборки лаунчера основаны на [Clean Your TV от Gathin](https://github.com/Gathin23/cleanyourtv) под [лицензией MIT](LICENSE). Условия использования [Outfit](licenses/Outfit-OFL.txt) и [AndroidX](licenses/AndroidX-Apache-2.0.txt) приложены отдельно.
