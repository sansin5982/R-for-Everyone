Lesson 30: Stacking Tables, Duplicates and Missing Data, Plus a Quality
Report
================
Dr. Sandeep Kumar Singh

> **The real question for today:** The Pima study came as **two files**,
> a training set (200 women) and a test set (332 women), collected the
> same way. We want one table of 532 women. Are there duplicated women?
> Are there missing values, and what do they mean? And can we build a
> small “quality report” that tells us the state of **any** new table in
> one command?

------------------------------------------------------------------------

## 1. Why this lesson matters

Joining (Lesson 29) adds **columns**. Often we need to add **rows**
instead: monthly files, hospital sites, batches from a lab. Combining
them is easy; combining them *safely* means checking for duplicates,
mismatched columns and missing data. A good analyst runs these checks
**before** looking at any result, because every number built on a faulty
table is faulty too.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 Stacking: `bind_rows()`

Imagine two registers of the same form, one from Clinic A and one from
Clinic B. `bind_rows()` staples Clinic B’s pages under Clinic A’s. It
matches columns **by name**, not by position, and adds a column for any
name that exists in only one of them.

### 2.2 Duplicates

A **duplicate** is a row that appears twice. It can be an honest repeat
(the same woman exported in two files) or a mistake that doubles her
weight in every average. `distinct()` removes exact repeats and
`duplicated()` finds them.

### 2.3 Missing values: three different meanings

An empty cell can mean very different things:

| The cell is empty because… | What to do |
|----|----|
| The value is **truly zero** but nobody wrote the 0 | Replace with 0 (carefully) |
| The value **was not measured** (as the skin fold for 98 Pima women) | Keep `NA`; decide per analysis |
| The row **should exist but is absent** (a country-year not reported) | Make it visible with `complete()` |

Treating the second kind as if it were the first is one of the most
common errors in health data.

------------------------------------------------------------------------

## 3. The code, line by line

### 3.1 Setting up: two real files

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
pima_train <- as_tibble(MASS::Pima.tr)     # 200 women
pima_test  <- as_tibble(MASS::Pima.te)     # 332 women

dim(pima_train)
```

    ## [1] 200   8

``` r
dim(pima_test)
```

    ## [1] 332   8

Both tables have 8 columns with the same names; 200 + 332 = 532 rows
should come out.

### 3.2 Stacking with `bind_rows()`

``` r
pima_all <- bind_rows(pima_train, pima_test)
dim(pima_all)
```

    ## [1] 532   8

**How to read the output:** 532 rows and 8 columns, as expected. The
number of rows is the **sum** of the two, and no columns were added
because the names match exactly.

### 3.3 Remembering where each row came from: `.id`

``` r
pima_all <- bind_rows(train = pima_train, test = pima_test, .id = "source")

pima_all |> count(source)
```

    ## # A tibble: 2 × 2
    ##   source     n
    ##   <chr>  <int>
    ## 1 test     332
    ## 2 train    200

``` r
pima_all |> slice(c(1, 201))
```

    ## # A tibble: 2 × 9
    ##   source npreg   glu    bp  skin   bmi   ped   age type 
    ##   <chr>  <int> <int> <int> <int> <dbl> <dbl> <int> <fct>
    ## 1 train      5    86    68    28  30.2 0.364    24 No   
    ## 2 test       6   148    72    35  33.6 0.627    50 Yes

- Naming the inputs (`train = ..., test = ...`) and giving
  `.id = "source"` adds a new column called `source` that holds the name
  of the table each row came from.
- Row 1 comes from `train`, and row 201, the first row after the 200
  training rows, from `test`.

Always keep such a column when you stack different batches or sites:
batches often differ, and you need to be able to check.

### 3.4 What happens when columns do not match?

``` r
a <- tibble(id = 1:2, glu = c(100, 120))
b <- tibble(id = 3:4, bmi = c(25.1, 31.4))

bind_rows(a, b)
```

    ## # A tibble: 4 × 3
    ##      id   glu   bmi
    ##   <int> <dbl> <dbl>
    ## 1     1   100  NA  
    ## 2     2   120  NA  
    ## 3     3    NA  25.1
    ## 4     4    NA  31.4

R keeps **every** column and fills the gaps with `NA`: rows 1 and 2 have
no `bmi`, rows 3 and 4 have no `glu`. That is the correct behaviour for
files with different columns, but it also means a **typo in a column
name** (`glu` vs `gluc`) silently creates two half-empty columns. After
`bind_rows()`, always check `names()` and `dim()`.

### 3.5 Looking for duplicates

``` r
sum(duplicated(pima_all |> select(-source)))      # exact duplicate rows
```

    ## [1] 0

``` r
nrow(distinct(pima_all |> select(-source)))        # rows left after removing them
```

    ## [1] 532

`duplicated()` marks every row that is an **exact copy of an earlier
row**; `sum()` counts them. Here the answer is **0**: all 532 women are
different records. `distinct()` would have kept one copy of each.

We removed `source` before checking, since a woman duplicated across the
two files would have different `source` values and look “different”.
**Decide which columns define “the same record” before you test.**

A second check: could two *different* women just happen to be identical?
With 7 measurements, very unlikely, but a quick `count()` over all
columns shows it directly:

``` r
pima_all |>
  count(across(-source)) |>
  filter(n > 1)
```

    ## # A tibble: 0 × 9
    ## # ℹ 9 variables: npreg <int>, glu <int>, bp <int>, skin <int>, bmi <dbl>,
    ## #   ped <dbl>, age <int>, type <fct>, n <int>

No row appears twice.

### 3.6 Counting missing values in the stacked table

``` r
colSums(is.na(pima_all))
```

    ## source  npreg    glu     bp   skin    bmi    ped    age   type 
    ##      0      0      0      0      0      0      0      0      0

**How to read the output:** **no missing values at all** in these 532
women. Compare with `Pima.tr2`, the version used in the earlier lessons:

``` r
colSums(is.na(MASS::Pima.tr2))
```

    ## npreg   glu    bp  skin   bmi   ped   age  type 
    ##     0     0    13    98     3     0     0     0

`Pima.tr2` has the same 200 women as `Pima.tr` plus 100 more, and for
those extra women glucose, blood pressure, skin fold and BMI are
sometimes **missing**. Two files describing “the Pima women” can differ
in a way that changes every analysis, so know which one you are using.

### 3.7 Stacking by a loop-free pattern: many files at once

Real projects have a file per month or per site. The tidy pattern is:

``` r
# Create three small files, one per "site", from real Pima rows.
dir <- file.path(tempdir(), "sites")
dir.create(dir, showWarnings = FALSE)

pima_all |>
  select(-source) |>
  mutate(site = rep(c("A", "B", "C"), length.out = n())) |>
  group_split(site) |>
  walk(\(d) write_csv(d, file.path(dir, paste0("site_", d$site[1], ".csv"))))

files <- list.files(dir, full.names = TRUE)
basename(files)
```

    ## [1] "site_A.csv" "site_B.csv" "site_C.csv"

``` r
all_sites <- files |>
  set_names(basename(files)) |>
  map(read_csv, show_col_types = FALSE) |>
  bind_rows(.id = "file")

all_sites |> count(file)
```

    ## # A tibble: 3 × 2
    ##   file           n
    ##   <chr>      <int>
    ## 1 site_A.csv   178
    ## 2 site_B.csv   177
    ## 3 site_C.csv   177

**What each line does**

- `group_split(site)` cuts the table into three tables, one per site,
  and `walk()` writes each one to its own CSV (`walk` is like `map` but
  for actions with no result).
- `list.files(dir, full.names = TRUE)` finds the three file paths.
- `set_names(basename(files))` names each path by its file name.
- `map(read_csv, ...)` reads every file into a list of tibbles (Lesson
  22’s `lapply`, tidy version).
- `bind_rows(.id = "file")` stacks the three and records which file each
  row came from.

**How to read the output:** three files of 178, 177 and 177 rows, 532 in
total, the same as before: a good check that nothing was lost.

### 3.8 Missing values: replace, drop or keep?

``` r
tibble(site = c("A", "B", NA, "C"),
       n_visits = c(3, NA, 2, 5)) |>
  mutate(site     = replace_na(site, "unknown"),
         n_visits = replace_na(n_visits, 0))
```

    ## # A tibble: 4 × 2
    ##   site    n_visits
    ##   <chr>      <dbl>
    ## 1 A              3
    ## 2 B              0
    ## 3 unknown        2
    ## 4 C              5

`replace_na(column, value)` fills `NA` with a chosen value. It is the
right tool for **labels** (“unknown”) and for counts where an empty cell
**really means zero** (a clinic that logged no visits). It is the wrong
tool for **measurements**: replacing a missing BMI with 0 would create
women with BMI of 0.

For measurements the options are different:

``` r
pima2 <- as_tibble(MASS::Pima.tr2)

nrow(pima2)                              # all women
```

    ## [1] 300

``` r
nrow(drop_na(pima2))                     # complete cases only
```

    ## [1] 200

``` r
nrow(drop_na(pima2, bmi))                # only drop women with missing BMI
```

    ## [1] 297

`drop_na()` removes every row with an `NA` in **any** column; naming
columns restricts the check to them. So 200 of the 300 women are
complete, and dropping only the 3 with a missing BMI leaves 297.
**Always report how many rows each choice removes.**

### 3.9 Making missing rows visible: `complete()`

In the WHO TB table, a missing **year** is not an `NA` cell: the row is
simply absent. Compare the smear-positive TB counts in India:

``` r
tb_india <- who2 |>
  pivot_longer(cols = !c(country, year),
               names_to = c("diagnosis", "sex", "age"), names_sep = "_",
               values_to = "count", values_drop_na = TRUE) |>
  filter(country == "India", diagnosis == "sp") |>
  group_by(year) |>
  summarise(cases = sum(count), .groups = "drop")

range(tb_india$year)
```

    ## [1] 1995 2012

``` r
nrow(tb_india)
```

    ## [1] 18

India has rows for 18 years, from 1995 to 2012. Let us ask which years
between 1990 and 2013 have **no row at all**:

``` r
tb_india |>
  complete(year = 1990:2013) |>
  filter(is.na(cases))
```

    ## # A tibble: 6 × 2
    ##    year cases
    ##   <dbl> <dbl>
    ## 1  1990    NA
    ## 2  1991    NA
    ## 3  1992    NA
    ## 4  1993    NA
    ## 5  1994    NA
    ## 6  2013    NA

**What `complete()` does:** it makes sure there is a row for **every**
year in the list, adding missing years with `NA` in the other columns.
The result shows that India has no data for 1990 to 1994 and for 2013.
Now the *absence* is visible in the table, so a plot or a table would
not quietly skip those years.

### 3.10 Carrying values forward: use with great caution

``` r
tibble(patient = c("P1", NA, NA, "P2", NA),
       visit   = 1:5) |>
  fill(patient)
```

    ## # A tibble: 5 × 2
    ##   patient visit
    ##   <chr>   <int>
    ## 1 P1          1
    ## 2 P1          2
    ## 3 P1          3
    ## 4 P2          4
    ## 5 P2          5

`fill()` copies the last non-missing value **down**. It is the right
repair for spreadsheets where a name was written once at the top of a
block of rows. It is the wrong repair for measurements: carrying the
last blood pressure forward invents data. Use it for **labels**, not for
measurements.

### 3.11 A reusable data quality report

We combine Lesson 21 (functions) and Lesson 22 (apply family) into one
tool you can run on any table.

``` r
data_check <- function(df) {
  tibble(
    column      = names(df),
    type        = map_chr(df, \(x) class(x)[1]),
    n_missing   = map_int(df, \(x) sum(is.na(x))),
    pct_missing = round(100 * n_missing / nrow(df), 1),
    n_unique    = map_int(df, \(x) n_distinct(x))
  )
}

data_check(MASS::Pima.tr2)
```

    ## # A tibble: 8 × 5
    ##   column type    n_missing pct_missing n_unique
    ##   <chr>  <chr>       <int>       <dbl>    <int>
    ## 1 npreg  integer         0         0         15
    ## 2 glu    integer         0         0        108
    ## 3 bp     integer        13         4.3       39
    ## 4 skin   integer        98        32.7       46
    ## 5 bmi    numeric         3         1        158
    ## 6 ped    numeric         0         0        249
    ## 7 age    integer         0         0         44
    ## 8 type   factor          0         0          2

**What each line does**

- `map_chr()` and `map_int()` are the `purrr` versions of `vapply()`:
  they run a function on **each column** and promise the result type
  (text or integer). `\(x)` is the short function form from Lesson 25.
- `class(x)[1]` is the column’s type, `sum(is.na(x))` its missing count,
  and `n_distinct(x)` how many different values it has.
- `n_missing` is created on one line and used on the **next** inside the
  same `tibble()`, as in `mutate()`.

**How to read the output:** the report shows at a glance that `skin` has
98 missing (32.7%), `bp` 13 (4.3%), `bmi` 3 (1%) and the other columns
none. A column with a very low `n_unique` (like `type` with 2) is a
category, and one with many values (like `ped`) is continuous. Run it on
the Baystate data too:

``` r
data_check(MASS::birthwt)
```

    ## # A tibble: 10 × 5
    ##    column type    n_missing pct_missing n_unique
    ##    <chr>  <chr>       <int>       <dbl>    <int>
    ##  1 low    integer         0           0        2
    ##  2 age    integer         0           0       24
    ##  3 lwt    integer         0           0       75
    ##  4 race   integer         0           0        3
    ##  5 smoke  integer         0           0        2
    ##  6 ptl    integer         0           0        4
    ##  7 ht     integer         0           0        2
    ##  8 ui     integer         0           0        2
    ##  9 ftv    integer         0           0        6
    ## 10 bwt    integer         0           0      131

This checks that none of the 10 columns of `birthwt` has missing values,
and that `low`, `smoke`, `ht` and `ui` have only 2 distinct values, as
0/1 codes should.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `Can't combine <double> and <character>` in `bind_rows` | The same column is numeric in one file and text in another (often because of one stray word in the number column) | Convert the column in each table first, e.g. `mutate(x = as.numeric(x))` |
| `bind_rows` gives extra half-empty columns | Column names differ slightly (`Glu` vs `glu`) | Compare `names()` of the tables; rename before stacking |
| Duplicates not found, but you expect them | The comparison includes a column that always differs (an ID or a `source` flag) | Check only the columns that define the record |
| `fill()` changes values you did not expect | It carries values down across groups | Use `group_by()` first, or do not use it on measurements |
| Averages changed after `replace_na(x, 0)` | Measurements replaced by zero | Keep `NA` and use `na.rm = TRUE` |
| `object 'n_missing' not found` in `tibble()` | The column was used before it was created | Create it on an earlier line |

------------------------------------------------------------------------

## 5. Practice

1.  Stack `MASS::Pima.tr` and `MASS::Pima.te` and keep a `source`
    column. Using `group_by(source)`, find the **mean glucose** in each
    part. Do the two parts look similar?
2.  In the stacked table, how many women have BMI of 40 or above?
3.  Use `data_check()` on `tidyr::who2`. Which column has the **highest
    percentage** of missing values? Which has the lowest?
4.  Using `complete()`, how many years between 1995 and 2013 have **no**
    smear-positive TB row for **Denmark**?

<details>

<summary>

Show answers
</summary>

``` r
# 1
pima_all |> group_by(source) |> summarise(n = n(), mean_glu = round(mean(glu), 1))
```

    ## # A tibble: 2 × 3
    ##   source     n mean_glu
    ##   <chr>  <int>    <dbl>
    ## 1 test     332     119.
    ## 2 train    200     124

``` r
# 2
sum(pima_all$bmi >= 40)
```

    ## [1] 71

``` r
# 3
who_check <- data_check(who2)
who_check |> arrange(desc(pct_missing)) |> head(2)
```

    ## # A tibble: 2 × 5
    ##   column     type    n_missing pct_missing n_unique
    ##   <chr>      <chr>       <int>       <dbl>    <int>
    ## 1 rel_m_1524 numeric      7058        97.5      141
    ## 2 rel_m_2534 numeric      7057        97.5      147

``` r
who_check |> arrange(pct_missing) |> head(2)
```

    ## # A tibble: 2 × 5
    ##   column  type      n_missing pct_missing n_unique
    ##   <chr>   <chr>         <int>       <dbl>    <int>
    ## 1 country character         0           0      219
    ## 2 year    numeric           0           0       34

``` r
# 4
who2 |>
  pivot_longer(!c(country, year), names_to = c("diagnosis", "sex", "age"),
               names_sep = "_", values_to = "count", values_drop_na = TRUE) |>
  filter(country == "Denmark", diagnosis == "sp") |>
  group_by(year) |>
  summarise(cases = sum(count), .groups = "drop") |>
  complete(year = 1995:2013) |>
  summarise(years_missing = sum(is.na(cases)))
```

    ## # A tibble: 1 × 1
    ##   years_missing
    ##           <int>
    ## 1             1

</details>

------------------------------------------------------------------------

## 6. Recap

- `bind_rows()` stacks tables by **column name**; use `.id` to remember
  the source, and check `dim()` and `names()` afterwards.
- Decide which columns define a “record” before testing for duplicates
  with `duplicated()`, `distinct()` or `count()`.
- An empty cell can mean zero, not measured, or row absent.
  `replace_na()` is for labels and true zeros; `drop_na()` for
  deliberate removal; `complete()` makes absent rows visible; `fill()`
  is only for labels.
- Report how many rows each cleaning choice removes.
- A small `data_check()` function gives every new table a first health
  check in one command.

## 7. What comes next

That completes **Module 7: Reshaping and combining tables**. You can now
reshape, join, stack and clean real tables, and know where each step can
go wrong. In **Module 8** we turn tables into pictures with `ggplot2`,
the plotting system that made R famous.

**My own idea for you:** run `data_check()` on every dataset you open
for the next week, before you do anything else, and keep a one-line note
of what it showed (“skin fold 33% missing”). By the end you will have
learned something about your data that your first summary table would
never have told you.
