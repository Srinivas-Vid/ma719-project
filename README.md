# ma719-project
# Penguin Analysis

My MA719-7-AU/AT project. It looks at body mass and flipper
length for three penguin species.

## What is in here

- analysis.ipynb  - the notebook with all the code
- penguins.csv    - the data

## Main finding

Gentoo penguins are about 1.4 kg heavier on average
than the other two species.
# MA719 Project: Penguin Body Mass by Sex

Individual project for MA719 Programming for Data Scientists: a small data analysis of the penguin dataset using Python and pandas.

## Question

Do male penguins weigh more than female penguins, and by how much?

## Main finding

Yes. After removing 8 rows with missing values, the 74 males average 4513.2 g and the 58 females 3844.0 g, a difference of about 669 g (17.4% of the female average). Males are also heavier within each of the three species, so the gap is not just a species effect.

## Files

- `analysis.ipynb` - the analysis: loading and checking the data, cleaning, comparing the sexes, charts and results. The outputs are saved in the notebook.
- `my_functions.py` - my two functions, `average` and `percent_gap`, each with a docstring. The notebook writes this file.
- `test_my_functions.py` - six pytest tests for those functions, including edge cases. The notebook writes this file and runs it.
- `penguins.csv` - the data: 140 rows and 7 columns.
- `README.md` - this file.

## Data

`penguins.csv` is the penguin dataset from the MA719 labs. It was downloaded from the module's public data page on GitHub (https://github.com/FelipeMaldonado/ma719-data) and has not been edited. All cleaning is done in the notebook.

## How to run

Open `analysis.ipynb` in Colab and choose Runtime > Restart session and run all. To run only the tests: `pytest test_my_functions.py -q`.
