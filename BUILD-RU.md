# Русская сборка dsh-go

Перевод интерфейса на русский язык: 8 996 строк из 79 разделов, плюс нативные
строки Android (`values-ru/`, 403 строки) и русский в `AppStrings.kt`.
Каталог собирается штатным инструментом репозитория, руками ARB не правятся.

Проверка перед сборкой (должна быть зелёной):

```sh
python3 app/tool/l10n_merge.py --check --locale ru
```

Сборка на телефоне невозможна: Flutter не выпускает SDK для Linux ARM64,
а `aapt2` из Android build-tools существует только для x86_64. Собирать нужно
на компьютере или в CI.

## Вариант A: GitHub Actions

1. Форк `ccch1mneyyy/dsh-Go` на своём аккаунте.
2. Залейте ветку с этой работой:

```sh
git checkout -b ru
git add -A
git commit -m "Русская локализация"
git push -u origin ru
```

3. Вкладка **Actions → Build Russian APK → Run workflow** (ветка `ru`).
4. Через ~40–60 минут скачайте артефакт `dsh-go-ru-arm64` — внутри APK.

Workflow: `.github/workflows/build-ru-apk.yml`. Он собирает Linux-рантайм
(`runtime/build-runtime.sh arm64-v8a`), генерирует локализации
(`l10n_merge.py --locale ru`, внутри вызывается `flutter gen-l10n`) и собирает
`tooling/build-apk.sh --side --no-companion --no-star`.

## Вариант Б: свой компьютер (Linux x86_64)

Нужно: JDK 17, Flutter stable, Android SDK (platform + build-tools).

```sh
# 1. Зависимости приложения
cd app && flutter pub get && cd ..

# 2. Рантайм, который кладётся в APK (один раз, ~20 минут)
runtime/build-runtime.sh arm64-v8a

# 3. Локализации
python3 app/tool/l10n_merge.py --locale ru

# 4. APK
tooling/build-apk.sh --side --no-companion --no-star
# результат: app/build/app/outputs/flutter-apk/
```

## Что даёт `--side`

Сборка ставится **рядом** с официальным приложением: другой пакет
(`io.github.ccch1mneyyy.dsh_app.test`), свои данные. Текущий dsh-go, его чаты и
Linux-окружение не трогаются. Подпись — debug-ключ, потому что release-keystore
проекта не публикуется; для личной сборки этого достаточно.

## Как включить русский в приложении

Настройки → **Language** → **Русский**. Пункт добавлен в
`app/lib/ui/settings/language_tile.dart`; при системном языке «Как в системе»
русский подхватывается автоматически (`AppLocale.resolve`).

## Если что-то осталось на английском

Код вне ARB местами содержит пары «китайский/английский». Для русского выбран
английский вариант (`AppLocale.isEnglish` — любая не-китайская локаль), поэтому
китайский в интерфейс не просачивается. Такие места — следующий шаг, если нужно
дотереть до конца.
