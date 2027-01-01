# Life Insurance Pricing and Reserving Model

A Python model that prices term, whole life and endowment insurance and
calculates reserves, using Canadian mortality data.

## Main results

Yearly premiums for $100,000 of cover (Canadian males, 4% interest).
Net covers claims only. Gross adds expenses and profit.

| Age | Term 20 net | Term 20 gross | Whole life net | Whole life gross | Endowment 20 net | Endowment 20 gross |
|---|---|---|---|---|---|---|
| 25 | $110 | $174 | $573 | $693 | $3,290 | $3,837 |
| 35 | $186 | $261 | $856 | $1,017 | $3,321 | $3,874 |
| 45 | $420 | $532 | $1,327 | $1,557 | $3,423 | $3,993 |

Change in the net premium at age 35 when one assumption changes:

| Test | Term 20 | Whole life | Endowment 20 |
|---|---|---|---|
| Interest 3% | +3.2% | +25.2% | +11.5% |
| Interest 5% | -3.0% | -19.5% | -10.4% |
| Death rates +10% | +10.0% | +4.6% | +0.3% |
| Death rates -10% | -10.0% | -4.8% | -0.3% |

- Death rates are the main risk for term insurance.
- Interest is the main risk for whole life, because the money is held
  for decades.
- The term reserve peaks at $734 in year 13 and returns to 0. The whole
  life reserve keeps rising and is $21,386 after 20 years.

![Term reserve](term_reserve.png)

![Whole life reserve](whole_life_reserve.png)

## Method

1. **Life table:** built px, lx and dx from published qx values.
2. **Actuarial values:** discounted each possible payment and multiplied
   it by the chance that it is paid.
3. **Net premiums:** equivalence principle.
4. **Gross premiums:** added expenses, commission and profit.
5. **Reserves:** value of future claims minus value of future net premiums.
6. **Sensitivity:** interest +/-1%, death rates +/-10%.

## Checks

- lx is within 5 per 100,000 of the HMD table (rounding in qx).
- Endowment value equals 1 - d x annuity value.
- Value of gross premiums equals claims plus expenses plus profit.
- Term reserves balance year by year: reserve plus premium plus interest
  covers expected claims and the next reserve.
- Whole life reserve matches a second formula.

## Assumptions and limitations

- 2019 death rates: recent, but before COVID-19. No future improvement.
- Whole population, not insured lives, who usually have lower death rates.
- Males only. Nobody stops paying premiums early.
- Death benefit paid at the end of the year of death.
- Expense and profit values are my own examples, not company data:
  $150 setup, $30 a year, 50% first and 5% later commission, 5% profit.

## How to run

1. Create a free account at www.mortality.org and download the Canadian
   male period life table (1x1). Save it as `data/mltper_1x1.txt`.
2. `pip install pandas matplotlib jupyter`
3. Open the notebooks in the `notebooks` folder in number order.

## Next step

Lee-Carter mortality forecast, to compare premiums with future death rates.

## Data source

Human Mortality Database, www.mortality.org
