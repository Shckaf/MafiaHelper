# Помощник ведущего Мафии

Офлайн-приложение для Android (Kotlin, Jetpack Compose, Material 3, тёмная тема).
minSdk 24 · targetSdk 34 · интернет не нужен.

## Как получить APK
1. Загрузите весь проект в репозиторий GitHub (ветка `main`).
2. Откройте вкладку **Actions** → дождитесь зелёной галочки.
3. Внутри запуска, внизу в разделе **Artifacts**, скачайте `MafiaHelper-APK`.
4. Распакуйте ZIP и установите `app-debug.apk`.

## Важно: скрытая папка .github
Папка `.github/workflows/build-apk.yml` — это и есть автосборка. Если она не загрузилась,
создайте файл вручную: **Add file → Create new file**, в поле имени введите
`.github/workflows/build-apk.yml` и вставьте содержимое из `WORKFLOW_COPY/build-apk.yml`.

## Версии
Gradle 8.7 · Android Gradle Plugin 8.4.2 · Kotlin 1.9.24 · Compose Compiler 1.5.14 · Compose BOM 2024.06.00 · JDK 17.

## Тесты логики
`app/src/test/.../GameEngineTest.kt` — проверка расчёта ночи и условий победы
(`./gradlew testDebugUnitTest`).
