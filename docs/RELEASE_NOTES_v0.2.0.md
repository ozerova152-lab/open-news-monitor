# Open News Monitor v0.2.0

## Русский

В этом выпуске улучшены работа по расписанию и защита от отправки устаревших публикаций.

- Для новых профилей мастер включает проверку свежести: по умолчанию учитываются публикации не старше 48 часов. Для существующих профилей настройка не включается автоматически.
- Публикации с устаревшей или сомнительной датой удерживаются для проверки; их можно посмотреть командой `withheld`.
- Улучшены история запусков и диагностика, а также поддержка скрытого запуска задач Windows.
- Добавлено необязательное уведомление в Telegram об отсутствии новостей. Оно не гарантируется, например при ошибках источников или сомнительных датах.
- Обновлены инструкции по настройке источников и автономной работе, добавлены примеры systemd для Linux.

Проверки текущей версии: автоматические тесты прошли локально в Windows и на GitHub Actions. На тестовом компьютере задача Windows запускалась по расписанию, а отдельное тестовое сообщение дошло в Telegram. Настройку расписания необходимо проверить на своём компьютере; примеры Linux не подтверждают работу на каждом сервере.

Open News Monitor сохраняет ссылки на первоисточники и не публикует материалы самостоятельно. Если ответ внешнего сервиса потерян, повторная отправка может привести к дублю.

[Установка и документация](https://github.com/ozerova152-lab/open-news-monitor/blob/main/README.md)

## English

This release improves scheduled operation and protection against sending outdated publications.

- New profiles default to a 48-hour freshness limit; existing profiles are not changed automatically.
- Publications with outdated or uncertain dates are withheld for review using `withheld`.
- Run history and diagnostics were improved, along with support for hidden Windows tasks.
- An optional Telegram notice can report no news; it is not guaranteed when sources fail or dates are uncertain.
- Source setup and unattended operation guides were updated, with systemd examples for Linux.

The current version passed automated tests locally on Windows and in GitHub Actions. A scheduled Windows task ran on the test computer, and a separate Telegram test message was received. Verify scheduling on your own system; the Linux examples do not guarantee operation on every server.

Open News Monitor preserves source links and does not publish content itself. A lost response from an external service can result in duplicate delivery on retry.

[Setup and documentation](https://github.com/ozerova152-lab/open-news-monitor/blob/main/README.en.md)
