# TB treatment outcomes in Zimbabwe, 2019 to 2024

Status: in progress

## Question

How many TB patients were treated in Zimbabwe between 2019 and 2024, and what share had a successful outcome in each province?

## Data

Synthetic TB register covering five southern African countries: 999,998 rows and 22 columns. It contains no real patients, and the results do not describe real provinces. See [data/README.md](data/README.md).

## Methods

1. Load the register and check its structure.
2. Find and remove duplicate patient entries.
3. Clean sex, age, province, HIV status, weight and dates.
4. Define treatment success using the WHO definition.
5. Calculate patient counts and success share by province.
6. Chart the results.

## Data problems found so far

| Problem | Scope | Count | Action |
|---|---|---|---|
| Duplicate entries | All countries | 14,778 rows | Removed, leaving 985,220 |
| Mixed sex labels | Zimbabwe | 257 blank | Standardised labels, kept blanks as missing |
| Impossible or missing ages | Zimbabwe | 15 negative, 26 coded 999, 186 missing | Set all 227 to missing |
| Inconsistent province names | Zimbabwe | 30 of 40 spellings wrong | Cleaning in progress |

## Results

In progress.

## Tools

R: dplyr, data.table, stringr, ggplot2
