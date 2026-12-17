# Задержки отправки заказов DataCo

**Python, DuckDB, SHAP**

**Данные** · [DataCo](https://data.mendeley.com/datasets/8gx2fvg2k6/5)

В проекте есть [12 таблиц CSV](output/) и [база SQLite](data/summary.sqlite). Учебная база DuckDB доступна по запросу. [Файлы и условия доступа](data/README.md)

У какого способа доставки больше всего поздних отправок? В Standard Class задерживаются 39,85% заказов. Это самый низкий показатель среди четырех классов, но из-за объема на этот класс приходится 41,6% всех опозданий.

| Способ | Заказов | Поздних отправок |
|---|---:|---:|
| First Class | 9 602 | 9 602 |
| Second Class | 12 256 | 9 803 |
| Same Day | 3 407 | 1 648 |
| Standard Class | 37 632 | 14 995 |

[Ноутбук](analysis.ipynb) показывает, как проверялись сроки, различия между рынками и прогноз риска при оформлении. Средний ROC-AUC случайного леса составил 0,72. [Сводные таблицы](output/) доступны отдельно.

## Как повторить расчет

[Инструкция по окружению](environment.md). Положите рабочую базу в data и запустите ноутбук. Для проверки сводки в SQLite выполните `SELECT * FROM by_mode;`.

Из папки проекта выполните `python -m pip install -r requirements.txt`, затем `python -m jupyterlab`.

<details>
<summary>Источники данных и цитирование</summary>

**DataCo**

Constante, F., Silva, F., & Pereira, A. (2019). [DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS](https://data.mendeley.com/datasets/8gx2fvg2k6/5). Mendeley Data, версия 5. DOI [10.17632/8gx2fvg2k6.5](https://doi.org/10.17632/8gx2fvg2k6.5). Лицензия исходного набора [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

В работе использована учебная база. Я сгруппировал данные по заказам, рассчитал задержки отправки и подготовил сводные таблицы.

</details>
