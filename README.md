# Лабораторные работы по машинному обучению

| Работа | Алгоритм | Ноутбук |
|---|---|---|
| 1 | Метод ближайших соседей (KNN) | [ЛР №1](lab01_knn.ipynb) |
| 2 | Логистическая и линейная регрессия | [ЛР №2](lab02_linear_logistic.ipynb) |
| 3 | Решающее дерево | [ЛР №3](lab03_decision_tree.ipynb) |
| 4 | Случайный лес | [ЛР №4](lab04_random_forest.ipynb) |
| 5 | Градиентный бустинг | [ЛР №5](lab05_gradient_boosting.ipynb) |

[Итоговое сравнение пяти алгоритмов](lab_summary.ipynb)

Во всех работах решаются две общие задачи на одинаковых разбиениях и метриках:
- **Классификация (`star_classification.csv`):** разделение звёзд, галактик и квазаров по фотометрии SDSS (9 признаков: `u, g, r, i, z` и цветовые индексы), групповое разбиение по `obj_ID`, метрики **Macro-F1** и **Accuracy**.
- **Регрессия (`Consumo_cerveja.csv`):** прогноз дневного потребления пива в Сан-Паулу по погоде и флагу выходных (5 признаков), хронологическое разбиение 80/20, метрики **MAE**, **RMSE** и **R²**.

## Запуск

При установленном [uv](https://docs.astral.sh/uv/):

```sh
uv sync --locked
uv run --locked jupyter lab
```

Или запуск из командной строки с сохранением выводов:

```sh
uv run --locked jupyter nbconvert --to notebook --execute --inplace lab01_knn.ipynb
```

## Датасеты

классификация: https://www.kaggle.com/datasets/fedesoriano/stellar-classification-dataset-sdss17

регрессия: https://www.kaggle.com/datasets/dongeorge/beer-consumption-sao-paulo