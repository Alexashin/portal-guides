# Перепрошивка

!!! warning "Осторожно"
    Не отключай питание и кабель во время прошивки.

## Вариант A: через ADB (установка APK)
```bash
adb install -r /path/to/VD.apk
adb install -r /path/to/VD34.apk
```
Проверь версии:
```bash
adb shell dumpsys package --user 0 VirtualDesktop.Quest | grep -E "version(Code|Name)"
```

## Вариант B: через fastboot (если требуется)
```bash
adb reboot bootloader
fastboot devices
fastboot flash <partition> <image>
fastboot reboot
```

## Логи
Собери логи после установки:
```bash
adb logcat -d > logs/after_install_$(date +%F).log
```