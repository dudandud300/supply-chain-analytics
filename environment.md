# DataCo Supply Chain. Задержки отправки заказов

1. Поместите учебную базу `dataco.duckdb` в папку `data/`. [Как получить данные](data/README.md)
2. Откройте терминал в папке проекта. В окружении Python 3.12 выполните `python -m pip install -r requirements.txt`.
3. Запустите `python -m jupyterlab`, откройте [analysis.ipynb](analysis.ipynb) и выберите ядро того же окружения.
4. Выберите **Kernel > Restart Kernel and Run All Cells**. Ноутбук открывает базу в режиме чтения.

В папке `output/` появятся две витрины Parquet и 12 сводных таблиц CSV. Файл [forest_cv.csv](output/forest_cv.csv) содержит метрики трех прогнозов на пяти разбиениях обучающей выборки. В [same_day_standard_gaps.csv](output/same_day_standard_gaps.csv) приведены различия между Same Day и Standard Class по рынкам, а в [shap_groups.csv](output/shap_groups.csv) приведены вклады групп признаков в прогноз случайного леса.

Для просмотра сводных результатов без исходной базы можно открыть [summary.sqlite](data/summary.sqlite). Эта база собрана отдельно из 12 CSV и не перезаписывается при запуске ноутбука.
