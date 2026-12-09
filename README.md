# Privacy Policy — Cartoon Traffic Racing

Статический сайт с политикой конфиденциальности для мобильной игры.
Публикуется через GitHub Pages, без сборки и зависимостей.

**URL:** https://rileex.github.io/privacy-policy-cartoon-traffic-racing/

## Файлы

| Файл | Назначение |
| --- | --- |
| `index.html` | Политика (английский язык, единственная версия) |
| `assets/style.css` | Стили: светлая и тёмная тема, адаптив, печать |
| `.nojekyll` | Отключает обработку Jekyll на GitHub Pages |

## Подтверждённые данные

Взято из ответов владельца и проверено по проекту `E:\_EG\Cartoon Cardboard`.
Ничего сверх этого в тексте нет.

| Параметр | Значение |
| --- | --- |
| Игра | Cartoon Traffic Racing |
| Разработчик | Extereme Games |
| Страна | Украина |
| Магазин | Google Play |
| Целевая аудитория | 13–15 лет |
| Программа «Семьи» | не участвует |
| Реклама | только Google AdMob, **без персонализации** |
| Аккаунт | не требуется |
| Сохранения | только на устройстве |
| Покупки | отсутствуют |
| Аналитика | отсутствует |
| Отчёты о сбоях | отсутствуют |
| Разрешения | только `INTERNET` (проверено в манифесте) |
| Email | xlabsgames@gmail.com |
| Хранение обращений | 12 месяцев |

## Где смотреть настройки приложения

Чтобы сверить политику с реальностью, проверяйте пять мест:

1. `Assets/Plugins/Android/AndroidManifest.xml` — основной манифест проекта, если он есть.
   В этом проекте его нет: единственный манифест — `Assets/Plugins/Android/GoogleMobileAdsPlugin.androidlib/AndroidManifest.xml`, и в нём только `INTERNET`.
2. `ProjectSettings/ProjectSettings.asset` — Player Settings: имя, пакет, min/target SDK.
   В этом проекте файл сохранён в бинарном виде, текстом не читается.
3. `Assets/GoogleMobileAds/Resources/GoogleMobileAdsSettings.asset` — App ID и тестовый режим AdMob.
4. **Player Settings → Publishing Settings** — флаги `Custom Main Manifest` и `Custom Main Gradle Template`.
5. Собранный `build.apk` — итоговый объединённый манифест:
   ```powershell
   & "$env:LOCALAPPDATA\Android\Sdk\build-tools\<версия>\aapt2.exe" dump permissions build.apk
   ```

Если добавите разрешение или SDK — обновите раздел 2.3 и `Data safety` в Play Console.

## Публикация

```powershell
cd C:\Users\User\privacy-policy-cartoon-traffic-racing
git add -A
git commit -m "Update privacy policy"
git push
```

Pages настроен на ветку `main`, каталог `/`. Изменения появляются через 1–2 минуты.

## Ссылка для Google Play

Play Console → App content → Privacy policy → указать URL сайта.
