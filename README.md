# Stars, galaxies and quasars

A machine learning model that sorts 99,999 objects from a sky survey into three types: stars, galaxies and quasars. It gets 97.9% right on objects it hadn't seen.

Then I took away the one measurement that nearly gives the answer away, and it dropped to 89.0%. That second number is the more useful one.

![Mistakes with and without redshift](without_redshift.png)

## Results

The model is a Random Forest, tested on 20,000 objects kept aside from training.

| What the model can see | Accuracy | Macro F1 | Stars found | Galaxies found | Quasars found |
| --- | --- | --- | --- | --- | --- |
| Everything | 97.9% | 0.976 | 99.95% | 98.7% | 93.3% |
| No redshift | 89.0% | 0.858 | 78.4% | 95.3% | 81.2% |
| Only brightness and colour | 88.4% | 0.851 | 77.5% | 94.9% | 80.4% |

Always guessing "galaxy" would score 59.4%, so accuracy on its own is misleading. Macro F1 counts all three types equally.

**Why redshift matters.** Redshift measures how far light has been stretched on its way here. Stars in our own galaxy have almost none, so one check finds nearly all of them. It also comes from the same detailed reading of the light that was used to label each object. A survey that only takes pictures wouldn't have it.

## What's in the notebook

1. Cleaning: dropping ID columns that say how an object was observed, not what it is, and one row with a failed measurement.
2. Making colour features from the difference between brightness bands.
3. Comparing a Random Forest with a simpler model, k-nearest neighbours (94.4%).
4. Checking with 5-fold cross-validation, then tuning. Tuning 45 combinations changed the test score by only 0.0003, so I say that and don't claim it as a win.
5. The test without redshift.

## Run it

1. Download `star_classification.csv` from [Kaggle](https://www.kaggle.com/datasets/fedesoriano/stellar-classification-dataset-sdss17) and put it next to the notebook. It isn't included here.
2. `pip install -r requirements.txt`
3. `jupyter notebook stellar_classification.ipynb`

A full run took about an hour on my laptop, nearly all of it the tuning step.

## Limits

- One dataset and one split into training and test data.
- I didn't tune the model again without redshift, so it might do slightly better than 89.0%.
- It hasn't been tried on objects from a different survey.

## About this version

This was my final project for a university machine learning course in May 2026. No AI was used for the original code or writing. In December 2026 I used Claude to tidy it, correct a few sentences that didn't match the numbers, rerun it from start to finish and add the test without redshift. The original scores came out the same.

Data: fedesoriano (January 2022), Stellar Classification Dataset - SDSS17, from the Sloan Digital Sky Survey.
