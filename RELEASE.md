# Регистратор каналов 1.00

Первый публичный выпуск модуля для Android (LSPosed).

**Скачать:** [релизы](https://github.com/nickstokes215/registrator-channels/releases) · `registrator-channels_1.00.apk`  
**Репозиторий:** [github.com/nickstokes215/registrator-channels](https://github.com/nickstokes215/registrator-channels)

## Назначение

Диагностика каналов уведомлений и их предварительная настройка: просмотр возможных id, регистрация каналов от имени выбранного приложения, тестовая проверка существования канала и удаление.

Модуль **не** включает рассылку уведомлений самого приложения и не подменяет серверную логику.

## Требования

- Root (Magisk / KernelSU)
- LSPosed (или совместимый Xposed-стек)
- Целевое приложение добавлено в область действия модуля
- minSdk 31

## Состав релиза

- `registrator-channels_1.00.apk` — подписанный APK
- Подробности: [README.md](https://github.com/nickstokes215/registrator-channels/blob/main/README.md)
- История: [CHANGELOG.md](https://github.com/nickstokes215/registrator-channels/blob/main/CHANGELOG.md)

## Кратко по 1.00

- Диагностика (dumpsys + статический разбор APK)
- Предварительная регистрация каналов
- Тестовое уведомление (проверка канала, не рассылка приложения)
- Удаление каналов
- Pretty-имена, Compose UI, тема, индикаторы root/LSPosed
- Явно зафиксировано: модуль — диагностика и преднастройка, а не «включение» пушей
