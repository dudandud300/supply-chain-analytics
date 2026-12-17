# Задержки отправки заказов DataCo

**Python · DuckDB · SHAP**

У Standard Class самая низкая доля задержек. Почему тогда на этот способ доставки приходится **41,6% всех опозданий**?

![Доля поздних отправок по классам доставки и рынкам. У Standard Class она самая низкая на каждом из пяти рынков.](assets/late-shipments.png)

У Standard Class больше всего заказов. Из **37 632** заказов с задержкой отправили **14 995**. По числу опозданий этот класс оказался на первом месте.

На графике показана доля задержек в каждом классе по рынкам. У Standard Class по всем рынкам вместе она составила 39,85%.

[Ноутбук](analysis.ipynb) · [Заказы по классам](output/by_mode.csv) · [SQLite](data/summary.sqlite)

<details>
<summary>Сроки отправки и прогноз задержек</summary>

| Способ | Заказов | Поздних отправок |
|---|---:|---:|
| First Class | 9 602 | 9 602 |
| Second Class | 12 256 | 9 803 |
| Same Day | 3 407 | 1 648 |
| Standard Class | 37 632 | 14 995 |

[Ноутбук](analysis.ipynb) показывает, как проверялись сроки, различия между рынками и прогноз риска при оформлении. Средний ROC-AUC случайного леса составил 0,72. [Сводные таблицы](output/) доступны отдельно.

</details>

**Данные** · [DataCo](https://data.mendeley.com/datasets/8gx2fvg2k6/5)

В проекте есть [12 таблиц CSV](output/) и [база SQLite](data/summary.sqlite). Учебная база DuckDB доступна по запросу. [Файлы и условия доступа](data/README.md)

<details>
<summary>Как повторить расчет</summary>

[Инструкция по окружению](environment.md). Положите рабочую базу в data и запустите ноутбук. Для проверки сводки в SQLite выполните `SELECT * FROM by_mode;`.

Из папки проекта выполните `python -m pip install -r requirements.txt`, затем `python -m jupyterlab`.

</details>

<details>
<summary>Источники данных и цитирование</summary>

**DataCo**

Constante, F., Silva, F., & Pereira, A. (2019). [DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS](https://data.mendeley.com/datasets/8gx2fvg2k6/5). Mendeley Data, версия 5. DOI [10.17632/8gx2fvg2k6.5](https://doi.org/10.17632/8gx2fvg2k6.5). Лицензия исходного набора [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

В работе использована учебная база. Я сгруппировал данные по заказам, рассчитал задержки отправки и подготовил сводные таблицы.

</details>
