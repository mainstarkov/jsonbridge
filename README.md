# JSON Bridge

**[Попробовать демо](https://mainstarkov.github.io/portfolio/play/?project=jsonbridge)**

Конвертирует массивы объектов JSON в CSV и таблицы CSV обратно в JSON. Удобно для локальной подготовки выгрузки.

[Открыть демо](https://mainstarkov.github.io/jsonbridge/)

## Возможности

- Выбирает направление по расширениям входного и выходного файлов.
- При переводе JSON в CSV собирает названия полей из всех объектов.
- Работает с UTF-8. Пустые CSV-ячейки и числа в направлении CSV → JSON остаются строками.

## Скачать и запустить

**Требования.** Python 3.10+. Внешние пакеты не требуются.

Скачайте [ZIP исходников](https://github.com/mainstarkov/jsonbridge/archive/refs/heads/main.zip) и откройте папку `jsonbridge-main` **или** клонируйте репозиторий:

```sh
git clone https://github.com/mainstarkov/jsonbridge.git
cd jsonbridge
```

Выполните в этой папке:

```sh
python3 jsonbridge.py data.json data.csv
python3 jsonbridge.py data.csv restored.json
```

В Windows PowerShell замените `python3` на `py -3`, если используете стандартный установщик Python.

Команды выполняются в терминале. Проект не запускает HTTP-сервер.

## Проверить работу

Создайте `data.json` с содержимым `[{"name":"Ада","city":"Лондон"}]`. Первая команда создаст CSV с заголовком `name,city`, вторая вернёт массив объектов. Укажите свободные имена для выходных файлов, поскольку существующие будут перезаписаны.

## Как устроено

`jsonbridge.py` содержит оба преобразования и проверку расширений.
