# Умные часы — Avalonia + .NET for Android

> Код написан без сборки: в среде, где он создавался, нет .NET SDK. Первая сборка может выдать ошибки компиляции —
> пришлите их текст целиком, они исправляются по строкам из лога.

## План и структура
```
src/SmartWatch/            общий UI и логика
  Core/Schedule.cs         расписание, предметы, расчёт слотов, дата
  Core/Services.cs         погода, фразы, интерфейс платформы
  Controls/                небо, часы, кольцо таймера, гирлянда, ёлка, салют, ripple
  App.axaml(.cs), MainView.axaml(.cs)
src/SmartWatch.Android/    APK: манифест, MainActivity, звук/вибрация/фуллскрин
src/SmartWatch.Desktop/    запуск на ПК для проверки (dotnet run --project src/SmartWatch.Desktop)
.github/workflows/apk.yml  сборка APK в облаке
```

## Сборка APK без установки программ (GitHub)
1. Создайте репозиторий на github.com и загрузите содержимое этой папки, включая `.github`.
2. Вкладка **Actions** → **Build APK** → **Run workflow**.
3. После зелёной галочки скачайте артефакт **SmartWatch-apk**, распакуйте, перенесите APK на телефон и откройте.
   Разрешите установку из этого источника.

## Сборка на компьютере
Нужны .NET 10 SDK, JDK 21 и Android SDK (проще всего поставить вместе с Android Studio).
```
dotnet workload install android
dotnet build src/SmartWatch.Android -t:InstallAndroidDependencies -f net10.0-android -p:AcceptAndroidSDKLicenses=True -p:AndroidSdkDirectory=<путь к SDK>
dotnet publish src/SmartWatch.Android -c Release -f net10.0-android -p:AndroidSdkDirectory=<путь к SDK>
```
APK: `src/SmartWatch.Android/bin/Release/net10.0-android/publish/com.smartwatch.school-Signed.apk`
(если папки publish нет, ищите `*-Signed.apk` внутри `bin/Release`).

## Установка через USB
1. Телефон: Настройки → О телефоне → 7 раз нажать «Номер сборки».
2. Для разработчиков → включить «Отладка по USB».
3. Подключить кабель, подтвердить запрос на телефоне.
4. `adb devices`, затем `adb install -r путь/к/com.smartwatch.school-Signed.apk`

Разрешения INTERNET и VIBRATE выдаются при установке автоматически. Нужен Android 8.0 или новее.

## Подпись своим ключом
Без настроек APK подписан debug-ключом, для себя этого достаточно. Ключ GitHub-сборки меняется от запуска к запуску,
поэтому перед обновлением удаляйте старую версию либо используйте свой keystore:
```
keytool -genkeypair -v -keystore watch.keystore -alias watch -keyalg RSA -keysize 2048 -validity 10000
dotnet publish src/SmartWatch.Android -c Release -f net10.0-android -p:AndroidKeyStore=true -p:AndroidSigningKeyStore=$PWD/watch.keystore -p:AndroidSigningKeyAlias=watch -p:AndroidSigningStorePass=ПАРОЛЬ -p:AndroidSigningKeyPass=ПАРОЛЬ
```
Keystore и пароли не кладите в репозиторий.

## Управление
- Двойной тап по часам — мотивашка; перетаскивание двигает часы.
- ⛶ — полный экран; «Назад» (на ПК Esc) — выход.
- Ползунок — прозрачность карточек. 🎨 — темы. Тап по дню — предметы этого дня.

## Новогодние фичи
- [x] Режим 🎄 (включён сам с 15 декабря по 14 января), снег ×2
- [x] Гирлянда по верхнему краю
- [x] Ёлка: 3 яруса, шары, звезда с лучами, гирлянда-змейка
- [x] 4 подарка с лентами, покачиваются
- [x] Отсчёт «До НГ», с 1 по 7 января — «С Новым годом!»
- [x] Салют по кнопке 🎆 и в 00:00 1 января (если приложение открыто), со звуком
- [x] Пролетающие ❄️🎄🎁⭐
- [x] Новогодние мотивашки
- [x] Jingle bells на звонке
- [x] Тап по ёлке — встряхивание и предсказание

## Отличия от задания и допущения
- .NET 10 вместо .NET 8: поддержка .NET 8 закончилась 10 ноября 2026.
- Настоящего blur фона нет: «стекло» сделано градиентами, бликами и обводкой.
- Исходный WPF/PowerShell-код не прилагался: тексты статусов, 10 мотивашек и темы придуманы заново —
  замените в `Core/Services.cs` и `SkyControl.cs`.
- Прозрачность окна заменена прозрачностью карточек, drag двигает циферблат.
- Звонок играет только пока приложение открыто (экран не гаснет); фоновых уведомлений нет.
