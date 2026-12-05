# Ноутбуки по машинному обучению

- [`beer_consumption_sao_paulo.ipynb`](beer_consumption_sao_paulo.ipynb) — анализ и прогноз дневного потребления пива в Сан-Паулу на день вперёд (`Consumo_cerveja.csv`, 2015).
- [`star_classification.ipynb`](star_classification.ipynb) — классификация звёзд, галактик и квазаров (`star_classification.csv`) только по фотометрии и с добавлением спектроскопического `redshift`, с групповым разбиением по `obj_ID`, разбором ошибок по SIMBAD/Gaia и локальными снимками SDSS.

## Запуск

При установленном [uv](https://docs.astral.sh/uv/):

```sh
uv sync --locked
uv run --locked jupyter lab
```

Или запуск из командной строки с сохранением выводов:

```sh
uv run --locked jupyter nbconvert --to notebook --execute --inplace beer_consumption_sao_paulo.ipynb
uv run --locked jupyter nbconvert --to notebook --execute --inplace star_classification.ipynb
```

## Сreds

Выполнил Береговин Тимофей; М8О-406Б-23  