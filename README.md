# Игры для детей — портал

Каталог браузерных игр, опубликованных на GitHub Pages. Одна страница: карточка
каждой игры — постер, описание, проморолик, кнопки «Играть», «Репозиторий» и «Релиз».
Открывается на телефоне прямо в браузере и пересылается одной ссылкой в Telegram или MAX.

Публичная страница: **https://xitromu.github.io/igry/** (репозиторий `xitromu/igry`).

## Игры

| Игра | Страница | Репозиторий |
|---|---|---|
| БОМБИЧЕЛ · Неоновый бомбермэн | https://xitromu.github.io/BOMBI_CHEL/ | https://github.com/xitromu/BOMBI_CHEL |
| Азбука с Манашем | https://xitromu.github.io/azbuka-manash/ | https://github.com/xitromu/azbuka-manash |
| Читаем с Ори | https://xitromu.github.io/azbuka-ori/ | https://github.com/xitromu/azbuka-ori |
| Детишки-шахматишки | https://xitromu.github.io/detishki-chess/ | https://github.com/xitromu/detishki-chess |
| Шахматы с Леоном | https://xitromu.github.io/chess-leon/ | https://github.com/xitromu/chess-leon |
| Волшебные шахматы 2 · Подводный мир | https://xitromu.github.io/chess-2/ | https://github.com/xitromu/chess-2 |
| Chess Kombat · Фантастический зоопарк | https://xitromu.github.io/chess-kombat-3/ | https://github.com/xitromu/chess-kombat-3 |
| Ферма Герасима | https://xitromu.github.io/ferma-gerasim/ | https://github.com/xitromu/ferma-gerasim |

## Как устроено

- `index.html` — вся страница: стили и скрипт внутри, без зависимостей и сборки.
- `assets/` — постеры, которых нет в игровых репозиториях в подходящем виде.
  Постеры и ролики, уже лежащие в игровых репозиториях, подключаются по ссылкам
  с GitHub Pages, чтобы не дублировать файлы.
- Список игр — массив `GAMES` в `index.html`: заголовок, возраст, описание,
  ссылка на игру, постер, ролик, репозиторий. Новая игра = одна запись.

## Публикация

GitHub Pages из ветки `main`, корень репозитория `xitromu/igry`. Обновление портала:
правка `index.html` (и при необходимости `assets/`) и push в `main`.
