# Регистратор каналов 1.00.2

Патч поверх 1.00 / 1.00.1.

**Скачать:** [релизы](https://github.com/nickstokes215/registrator-channels/releases) · `registrator-channels_1.00.2.apk`  
**Репозиторий:** [github.com/nickstokes215/registrator-channels](https://github.com/nickstokes215/registrator-channels)

## Исправление

- Убран дублирующий `activity-alias` (`LauncherAlias`): на лаунчере больше не две одинаковые иконки.
- versionName **1.00.2**, versionCode **27** (обновление поверх 1.00 / 1.00.1 с той же подписью).

После установки, если остался старый второй ярлык, удалите его с рабочего стола вручную — в манифесте остался один MAIN/LAUNCHER.

## Назначение (без изменений)

Диагностика каналов уведомлений и предварительная настройка. Модуль **не** включает рассылку уведомлений приложения.

## Требования

- Root (Magisk / KernelSU)
- LSPosed (или совместимый Xposed-стек)
- Цель в области действия модуля
- minSdk 31
