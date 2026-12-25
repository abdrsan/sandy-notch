# Contributing to Sandy

[Русский](#разработка-sandy) · [Build instructions](README.md#install-on-a-mac) · [Release checklist](docs/release-checklist.md)

## Reproduce the issue

Start with the [troubleshooting guide](README.md#troubleshooting). For agent monitoring, check whether the session is missing from the panel or only the notification is missing. These symptoms have different causes.

[Report a bug](https://github.com/abdrsan/sandy-notch/issues/new?template=reproduction.yml) with a minimal example. Use synthetic data. For security concerns, see [SECURITY.md](SECURITY.md) before sharing details.

## Test a change

Create a branch from `main`. From the repository root on macOS, run these checks in order. The helper test needs the app built in the preceding step.

```sh
./Scripts/test.sh
./Scripts/bundle.sh
./Scripts/test-helper.sh
```

For UI changes, open and close the panel, switch tabs and try the changed control. Include the macOS version and display setup in your pull request. State what changed, how you verified it and which checks you could not run.

## Review before submitting

- Update all eight `Resources/*.lproj/Localizable.strings` tables for UI text and `InfoPlist.strings` for permission prompts. Run `python3 Scripts/check-localizations.py` to check keys and placeholders.
- Keep startup free of permission prompts. Verify that disabling a tab stops its background work.
- Document changes to storage or network access in [SECURITY.md](SECURITY.md). Mention new permissions in the pull request.
- Preserve [LICENSE](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md) in source and packaged builds.

# Разработка Sandy

Вносите изменения отдельными ветками от `main`. В описании изменения укажите,
какое поведение меняется, как оно проверено и нужны ли новые разрешения macOS
или сетевые подключения.

Перед отправкой изменений:

```sh
./Scripts/test.sh
./Scripts/bundle.sh
./Scripts/test-helper.sh
```

Если менялась панель, проверьте открытие, закрытие, переключение вкладок и
изменённые элементы управления вручную. Перед выпуском пройдите
[список проверок](docs/release-checklist.md).

Обновляйте все таблицы `Resources/*.lproj/Localizable.strings`, когда меняете
текст интерфейса. Поддерживаются английский, русский, казахский, немецкий,
французский, испанский, упрощённый китайский и японский. Запросы системных разрешений переводятся в
`Resources/*.lproj/InfoPlist.strings`. Проверка ключей, дубликатов и подстановок
запускается через `python3 Scripts/check-localizations.py`, а также автоматически
перед тестами и сборкой. Номер версии хранится в `Scripts/version`.

Приложение не должно запрашивать разрешения при запуске. Отключённые вкладки
останавливают свою фоновую работу. Новые сетевые обращения и изменения хранения
данных описывайте в `SECURITY.md`.

Сохраняйте `LICENSE` и `THIRD_PARTY_NOTICES.md` в исходниках и сборках.
