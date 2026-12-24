# NkwaPay Loan Prediction

Predicts whether a borrower will repay a loan and how much to lend, using machine learning.

![A customer visits NkwaPay bank and is checked for a loan](how-it-works.svg)

**Status:** In progress. The repository has just been set up; no models have been trained here yet.

## Why this project

A lender can make two costly mistakes:

| Mistake | What the lender loses |
|---|---|
| Lends to someone who never pays back | The money it lent |
| Refuses someone who would have paid back | A customer and the interest |

These do not cost the same, so a model should be judged on *which* mistakes it makes, not only on how many.

## Questions the model answers

1. **Will this borrower repay?** (classification: picking one of two answers)
2. **How much should we lend?** (regression: predicting a number)

## Data

The data comes from the African Credit Scoring Challenge. **It is not included in this repository.**

| File | Contents |
|---|---|
| `Train.csv` | 68,654 past loan records from Kenya, with the outcome of each |
| `Test.csv` | 18,594 records from Kenya and Ghana, without the outcome |
| `economic_indicators.csv` | Yearly country figures such as inflation and exchange rates |

Only about 1.8% of the training records are defaults (loans not paid back). A model that always says "will repay" would look accurate while catching no defaulters.

## Roadmap

- [x] Understand the problem
- [ ] Explore the data
- [ ] Clean and prepare it, and check for columns that reveal the answer in advance
- [ ] Predict default
- [ ] Predict the loan amount
- [ ] Test the models fairly, including on later time periods and different groups of borrowers
- [ ] Use the model to score a new loan application

## Results

None yet.

## Limitations

- The training data is from Kenya only, so performance in Ghana cannot be assumed.
- The data only covers people who received a loan. It says little about people who were refused or never applied.

## Background

This began as a group project (Prosit 2) in the MSc Intelligent Computing Systems programme at Ashesi University. This repository is my own rebuild of it.

## Disclaimer

A learning project. It must not be used to make real lending decisions.

## Author

Henry Kofi Brandoh ([@henryhkb](https://github.com/henryhkb))
