# Горбилет · Прогулки по воде — карта причалов и тест

Готовый сайт для GitHub Pages: лендинг с картой причалов Петербурга и тестом подбора прогулки.

## Что внутри

```
index.html              ← ГОТОВЫЙ САЙТ (всё внутри: карта, тест, дизайн)
data/piers.json         ← причалы и акции (справочно, данные уже вшиты в index.html)
data/quiz-actions.json  ← акции теста с тегами (справочно)
js/map.js, js/quiz.js   ← модули (справочно)
assets/pin-flame.svg    ← иконка причала
```

Для запуска нужен только index.html — в нём уже всё: карта, тест, данные. Папки data/ и js/ приложены как исходники, их можно не загружать.

## ШАГ 1. Залить на GitHub
1. github.com → + → New repository → имя любое → Public → Create.
2. Add file → Upload files → перетащите index.html (и при желании папки) → Commit changes.

## ШАГ 2. Включить Pages
Settings → Pages → Source: Deploy from a branch → Branch: main → / (root) → Save.
Через минуту появится адрес: https://ВАШ-ЛОГИН.github.io/имя-репозитория/

## ШАГ 3. Подключить карту (ключ Яндекса, бесплатно)
1. developer.tech.yandex.ru/services → подключить «JavaScript API и HTTP Геокодер» → получить ключ.
2. В настройках ключа в «Ограничение по HTTP Referer» впишите адрес сайта из Шага 2.
3. В index.html (через карандаш на GitHub) замените ВАШ_КЛЮЧ в строке:
   <script src="https://api-maps.yandex.ru/2.1/?apikey=ВАШ_КЛЮЧ&lang=ru_RU"></script>
   на ваш ключ → Commit changes.
4. Обновите сайт — появится карта Петербурга с причалами и GPS.

## Обновление цен/акций
Данные вшиты в index.html (блоки PIERS и QUIZ_ACTIONS). Меняйте нужную строку прямо в файле через GitHub и коммитьте.

## Геолокация
GPS «Вы здесь» работает по HTTPS — GitHub Pages даёт его автоматически.
