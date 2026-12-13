# PS5 XR

Приложение на Unity для осмотра PlayStation 5. Камера распознаёт маркер, после чего приложение показывает 10 шагов инструкции и размещает стрелки рядом с консолью. На Android прогресс сохраняется локально в SQLite через Java.

## Что нужно

- Unity Hub и Unity 6.3 LTS (`6000.3.8f1`).
- Для сборки APK — Android Build Support с SDK, NDK и OpenJDK.
- Для AR — Android-смартфон с поддержкой ARCore.

## Запуск

```powershell
git clone https://github.com/Insania27/XR-equipment-maintenance-instructions.git
cd XR-equipment-maintenance-instructions
```

Добавьте папку `PS5-XR` в Unity Hub.

- **ПК.** Откройте сцену [Maintenance.unity](PS5-XR/Assets/Scenes/Maintenance.unity) и нажмите **Play**, чтобы запустить деморежим.
- **Android.** В Unity выберите **PS5 XR → Собрать APK для Android**. Установите `PS5-XR/Builds/Android/PS5-XR.apk` на телефон и разрешите доступ к камере.

### Сканирование маркера

1. Распечатайте [маркер](PS5-XR/Docs/marker-print.html) в масштабе 100 %. Размер квадрата — **12 × 12 см**.
2. Положите консоль примерно в **50 см от центра маркера** в направлении надписи **TOP**. Выберите в приложении семейство PS5 по номеру CFI на корпусе.
3. Наведите камеру на маркер. После закрепления подсказок его можно убрать из кадра, пока сохраняется трекинг. Положение указателя можно поправить кнопкой **Стрелка**.
4. Подтверждайте каждый шаг и нажимайте **Далее**. На последнем шаге нажмите **Завершить**.

## Тесты

Запускайте команды PowerShell из корня репозитория. Для проверки Java добавьте `javac` и `java` в PATH.

```powershell
.\PS5-XR\Tools\CheckSession.ps1
```

```powershell
$javaTestClasses = Join-Path ([IO.Path]::GetTempPath()) 'ps5-xr-java-tests'
New-Item -ItemType Directory -Path $javaTestClasses -Force | Out-Null
javac -d $javaTestClasses PS5-XR/Assets/Plugins/Android/SessionRules.java PS5-XR/Tools/SessionRulesTest.java
java -cp $javaTestClasses SessionRulesTest
```

## Файлы проекта

- [C#-код Unity](PS5-XR/Assets/Scripts)
- [Java-плагин для Android](PS5-XR/Assets/Plugins/Android)
- [Инструкция PS5 в JSON](PS5-XR/Assets/Resources/ps5-instruction.json)
- [Схема SQLite](PS5-XR/Docs/database.sql)
