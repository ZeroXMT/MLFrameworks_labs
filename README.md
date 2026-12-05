# Machine learning notebooks

- [`beer_consumption_sao_paulo.ipynb`](beer_consumption_sao_paulo.ipynb) — analysis and one-day-ahead forecasting of daily beer consumption in São Paulo (`Consumo_cerveja.csv`, 2015, in Russian).
- [`star_classification.ipynb`](star_classification.ipynb) — classification of stars, galaxies, and quasars (`star_classification.csv`) with and without spectroscopic redshift, grouped by `obj_ID`, plus error analysis against SIMBAD/Gaia and SDSS cutouts (in Russian).

## Run

With [uv](https://docs.astral.sh/uv/) installed:

```sh
uv sync --locked
uv run --locked jupyter lab
```

Or execute from the command line:

```sh
uv run --locked jupyter nbconvert --to notebook --execute --inplace beer_consumption_sao_paulo.ipynb
uv run --locked jupyter nbconvert --to notebook --execute --inplace star_classification.ipynb
```
