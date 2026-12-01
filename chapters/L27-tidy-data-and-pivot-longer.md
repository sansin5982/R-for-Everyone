Lesson 27: Tidy Data and Turning Wide Tables Long
================
Dr. Sandeep Kumar Singh

> **The real question for today:** The World Health Organization
> publishes tuberculosis (TB) notifications in a table with **58
> columns**, where the column name `sp_m_1524` secretly means *“smear-
> positive TB, in males, aged 15 to 24”*. How many TB cases were
> reported for women in India in 2012? To answer this, we first have to
> unpack those column names into proper columns. This lesson shows how.

------------------------------------------------------------------------

## 1. Why this lesson matters

Real data almost never arrive in the shape an analysis needs. A
spreadsheet made for **people to read** (years across the top, one row
per country) is not the shape R wants for **summaries and plots**. The
tidyverse has a clear idea of the shape R likes best, called **tidy
data**, and one verb, `pivot_longer()`, that gets most untidy tables
there. If you remember one habit from this module, it is: *look at your
table and ask, “Is each variable its own column?”*

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 The three rules of tidy data

A table is **tidy** when:

1.  every **variable** has its own **column**,
2.  every **observation** has its own **row**,
3.  every **value** has its own **cell**.

Think of a hospital register. A tidy register has one line per patient
visit, and separate columns for the date, the age and the diagnosis. A
untidy one has a column called `Jan`, a column called `Feb`, and so on,
with the counts inside. The word “month” is a *variable*, but it is
hiding in the column headers instead of sitting in a column of its own.

### 2.2 Wide and long

- **Wide** tables spread one variable across many columns (a column per
  year). Good for reading on paper.
- **Long** tables stack that variable into **one column** (a column
  called `year`, with one row per country and year). Good for R.

`pivot_longer()` goes **wide to long**. In Lesson 28 `pivot_wider()`
goes back.

### 2.3 The same data, five ways

The `tidyr` package ships with real WHO data on TB cases and population
for three countries, written in five layouts. Only one is tidy.

------------------------------------------------------------------------

## 3. The code, line by line

### 3.1 Setting up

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

### 3.2 The tidy layout

``` r
table1
```

    ## # A tibble: 6 × 4
    ##   country      year  cases population
    ##   <chr>       <dbl>  <dbl>      <dbl>
    ## 1 Afghanistan  1999    745   19987071
    ## 2 Afghanistan  2000   2666   20595360
    ## 3 Brazil       1999  37737  172006362
    ## 4 Brazil       2000  80488  174504898
    ## 5 China        1999 212258 1272915272
    ## 6 China        2000 213766 1280428583

**How to read it:** each row is one **country in one year**, and the
four columns, `country`, `year`, `cases` and `population`, are four
different variables. One value per cell. This is tidy.

### 3.3 Four untidy layouts of the same numbers

``` r
table2     # long, but two variables (cases, population) stacked in one column
```

    ## # A tibble: 12 × 4
    ##    country      year type            count
    ##    <chr>       <dbl> <chr>           <dbl>
    ##  1 Afghanistan  1999 cases             745
    ##  2 Afghanistan  1999 population   19987071
    ##  3 Afghanistan  2000 cases            2666
    ##  4 Afghanistan  2000 population   20595360
    ##  5 Brazil       1999 cases           37737
    ##  6 Brazil       1999 population  172006362
    ##  7 Brazil       2000 cases           80488
    ##  8 Brazil       2000 population  174504898
    ##  9 China        1999 cases          212258
    ## 10 China        1999 population 1272915272
    ## 11 China        2000 cases          213766
    ## 12 China        2000 population 1280428583

``` r
table3     # a "rate" column that holds two numbers inside one text cell
```

    ## # A tibble: 6 × 3
    ##   country      year rate             
    ##   <chr>       <dbl> <chr>            
    ## 1 Afghanistan  1999 745/19987071     
    ## 2 Afghanistan  2000 2666/20595360    
    ## 3 Brazil       1999 37737/172006362  
    ## 4 Brazil       2000 80488/174504898  
    ## 5 China        1999 212258/1272915272
    ## 6 China        2000 213766/1280428583

``` r
table4a    # cases: the years are column headers
```

    ## # A tibble: 3 × 3
    ##   country     `1999` `2000`
    ##   <chr>        <dbl>  <dbl>
    ## 1 Afghanistan    745   2666
    ## 2 Brazil       37737  80488
    ## 3 China       212258 213766

``` r
table4b    # population: the years are column headers
```

    ## # A tibble: 3 × 3
    ##   country         `1999`     `2000`
    ##   <chr>            <dbl>      <dbl>
    ## 1 Afghanistan   19987071   20595360
    ## 2 Brazil       172006362  174504898
    ## 3 China       1272915272 1280428583

**What is wrong with each**

- `table2` has a column `type` that says whether the number in `count`
  is cases or population. Two different variables share one column.
- `table3` hides two values in one cell, such as `745/19987071`. You
  cannot calculate with text.
- `table4a` and `table4b` put the **year** into the column names (`1999`
  and `2000`). “Year” is a variable, so it should be a column.

### 3.4 `pivot_longer()` on a small table

``` r
table4a |>
  pivot_longer(cols      = c(`1999`, `2000`),
               names_to  = "year",
               values_to = "cases")
```

    ## # A tibble: 6 × 3
    ##   country     year   cases
    ##   <chr>       <chr>  <dbl>
    ## 1 Afghanistan 1999     745
    ## 2 Afghanistan 2000    2666
    ## 3 Brazil      1999   37737
    ## 4 Brazil      2000   80488
    ## 5 China       1999  212258
    ## 6 China       2000  213766

**What each argument does**

- `cols = c(`1999`,`2000`)` says **which columns to stack**. The
  backticks are needed because the names start with a digit.
- `names_to = "year"` is the name of the **new column that will hold the
  old column names**. The values `1999` and `2000` now live in a column
  called `year`.
- `values_to = "cases"` is the name of the **new column that will hold
  the numbers** that were inside the cells.

**How to read the output:** the table changed from 3 rows and 3 columns
to **6 rows and 3 columns**. Each country now appears twice, once per
year. The numbers are the same; their layout is now tidy.

One small thing: `year` came out as **text**, because column names are
text. We fix that with a conversion option:

``` r
table4a |>
  pivot_longer(cols = c(`1999`, `2000`),
               names_to = "year", values_to = "cases",
               names_transform = list(year = as.integer))
```

    ## # A tibble: 6 × 3
    ##   country      year  cases
    ##   <chr>       <int>  <dbl>
    ## 1 Afghanistan  1999    745
    ## 2 Afghanistan  2000   2666
    ## 3 Brazil       1999  37737
    ## 4 Brazil       2000  80488
    ## 5 China        1999 212258
    ## 6 China        2000 213766

`names_transform = list(year = as.integer)` applies `as.integer()` to
the new `year` column (Lesson 6).

### 3.5 The real thing: the WHO TB table

Now the table from the opening question.

``` r
who2 |> select(country, year, sp_m_014, sp_m_1524, sp_f_014, ep_m_014) |> head(4)
```

    ## # A tibble: 4 × 6
    ##   country      year sp_m_014 sp_m_1524 sp_f_014 ep_m_014
    ##   <chr>       <dbl>    <dbl>     <dbl>    <dbl>    <dbl>
    ## 1 Afghanistan  1980       NA        NA       NA       NA
    ## 2 Afghanistan  1981       NA        NA       NA       NA
    ## 3 Afghanistan  1982       NA        NA       NA       NA
    ## 4 Afghanistan  1983       NA        NA       NA       NA

``` r
dim(who2)
```

    ## [1] 7240   58

**What we see:** 7,240 rows (one per country and year, 1980 to 2013) and
**58 columns**. After `country` and `year`, the other 56 columns are
named like `sp_m_014`. The name has three parts joined by underscores:

| Part | Meaning | Values |
|----|----|----|
| 1st: diagnosis | how the case was found | `sp` smear-positive, `sn` smear-negative, `ep` extrapulmonary, `rel` relapse |
| 2nd: sex |  | `m` male, `f` female |
| 3rd: age group |  | `014` is 0 to 14, `1524` is 15 to 24, …, `65` is 65 and over |

So 4 diagnoses times 2 sexes times 7 age groups gives the 56 columns.
Three variables (diagnosis, sex, age) are hiding in the column names.

### 3.6 Unpacking the names with `pivot_longer()`

``` r
who_long <- who2 |>
  pivot_longer(
    cols      = !c(country, year),
    names_to  = c("diagnosis", "sex", "age"),
    names_sep = "_",
    values_to = "count"
  )

who_long
```

    ## # A tibble: 405,440 × 6
    ##    country      year diagnosis sex   age   count
    ##    <chr>       <dbl> <chr>     <chr> <chr> <dbl>
    ##  1 Afghanistan  1980 sp        m     014      NA
    ##  2 Afghanistan  1980 sp        m     1524     NA
    ##  3 Afghanistan  1980 sp        m     2534     NA
    ##  4 Afghanistan  1980 sp        m     3544     NA
    ##  5 Afghanistan  1980 sp        m     4554     NA
    ##  6 Afghanistan  1980 sp        m     5564     NA
    ##  7 Afghanistan  1980 sp        m     65       NA
    ##  8 Afghanistan  1980 sp        f     014      NA
    ##  9 Afghanistan  1980 sp        f     1524     NA
    ## 10 Afghanistan  1980 sp        f     2534     NA
    ## # ℹ 405,430 more rows

``` r
dim(who_long)
```

    ## [1] 405440      6

**What each argument does**

- `cols = !c(country, year)` means *every column except `country` and
  `year`*. The `!` means “not”. It is shorter than typing 56 names.
- `names_to = c("diagnosis", "sex", "age")` gives **three** names, one
  for each part of the old column name.
- `names_sep = "_"` tells R to **cut the old names at each underscore**,
  so `sp_m_014` becomes `sp`, `m`, `014`.
- `values_to = "count"` names the column that now holds the case
  numbers.

**How to read the output:** 7,240 rows times 56 old columns gives
**405,440 rows** and 6 columns: `country`, `year`, `diagnosis`, `sex`,
`age`, `count`. Every row is now one observation: *one country, in one
year, for one diagnosis type, one sex and one age group*, with its
count.

### 3.7 Missing values are everywhere: what do they mean?

``` r
who_long |>
  summarise(total = n(), missing = sum(is.na(count)),
            pct_missing = round(100 * mean(is.na(count)), 1))
```

    ## # A tibble: 1 × 3
    ##    total missing pct_missing
    ##    <int>   <int>       <dbl>
    ## 1 405440  329394        81.2

**How to read the output:** of 405,440 cells, 329,394 (81.2%) are `NA`.
Most cells are empty. In this table, `NA` does **not** mean zero cases;
it means *this country did not report that group in that year*. Mixing
up “not reported” and “zero” is a classic error that can change a
conclusion. Keep the `NA`s while you are exploring, and decide later
what to do with them.

If you want to drop all-empty rows right away, `pivot_longer()` can do
it for you:

``` r
who_long2 <- who2 |>
  pivot_longer(cols = !c(country, year),
               names_to = c("diagnosis", "sex", "age"), names_sep = "_",
               values_to = "count", values_drop_na = TRUE)

nrow(who_long2)
```

    ## [1] 76046

`values_drop_na = TRUE` throws away rows where `count` is `NA`, leaving
only the cells where a number was reported: 76,046 rows, about a fifth
of the original.

### 3.8 Answering the opening question

How many TB cases were reported for women in India in 2012?

``` r
who_long2 |>
  filter(country == "India", year == 2012, sex == "f") |>
  summarise(reported_cases = sum(count))
```

    ## # A tibble: 1 × 1
    ##   reported_cases
    ##            <dbl>
    ## 1         194193

**Read it aloud:** *“From the long table, keep India, 2012 and females,
and then add up the counts.”* India reported **194,193** TB cases among
women that year, and the same pipeline with `sex == "m"` gives 435,396
for men. Look carefully at what was reported: of the 56 groups, India
filled in only 14 for 2012, which is 7 age groups times 2 sexes, all of
type `sp` (smear-positive). So these totals are **smear-positive cases
only**, not all TB. A table can answer exactly the question it holds, no
more; say so when you report the number.

Before pivoting, this question was almost impossible without typing
every matching column name by hand.

### 3.9 Why the long layout is worth it: group and summarise

The long table feeds straight into Module 6’s verbs.

``` r
who_long2 |>
  filter(country == "India", year == 2012) |>
  group_by(sex, age) |>
  summarise(cases = sum(count), .groups = "drop") |>
  arrange(desc(cases)) |>
  head(5)
```

    ## # A tibble: 5 × 3
    ##   sex   age   cases
    ##   <chr> <chr> <dbl>
    ## 1 m     3544  88111
    ## 2 m     4554  82356
    ## 3 m     2534  79594
    ## 4 m     1524  75502
    ## 5 m     5564  63814

The five largest groups of reported TB cases in India in 2012 come out
in one pipeline. Three variables in the column names became three
columns we can group by.

### 3.10 A hand-checked example

To trust the reshape, check one number by hand. Pick any row of the long
table and compare it with the wide table:

``` r
who_long2 |> filter(country == "India", year == 2012, diagnosis == "sp",
                    sex == "f", age == "3544")
```

    ## # A tibble: 1 × 6
    ##   country  year diagnosis sex   age   count
    ##   <chr>   <dbl> <chr>     <chr> <chr> <dbl>
    ## 1 India    2012 sp        f     3544  33378

``` r
who2 |> filter(country == "India", year == 2012) |> pull(sp_f_3544)
```

    ## [1] 33378

Both give the same number: the value in the wide cell `sp_f_3544` is the
value in the long row with `diagnosis = "sp"`, `sex = "f"`,
`age = "3544"`. Reshaping moves numbers; it must never change them.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `Can't subset columns that don't exist` | A name in `cols` is misspelled, or a number name lacks backticks | Use `` `1999` `` with backticks or `!c(...)` |
| `year` is text after the pivot | Column names are always text | `names_transform = list(year = as.integer)` |
| Rows have the new columns glued together, e.g. `sp_m` in `diagnosis` | `names_sep` does not match the real separator | Check the old names; use `names_sep = "_"` |
| Far more rows than expected | Normal: long tables are tall | Check `rows = old rows x number of stacked columns` |
| `count` is full of `NA` | These are countries that did not report | Use `values_drop_na = TRUE` or filter, but do not replace with 0 |

------------------------------------------------------------------------

## 5. Practice

1.  Use `table4b` (population) with `pivot_longer()` to make a tidy
    table with `country`, `year` (as an integer) and `population`.
2.  In `who_long2`, how many TB cases did **Denmark** report in 2012?
3.  Which country reported the most TB cases among **males aged 15 to
    24** (`age == "1524"`) in 2012? (Hint: filter, group, summarise,
    arrange.)
4.  How many different countries appear in `who_long2` for the year
    2012?

<details>

<summary>

Show answers
</summary>

``` r
# 1
table4b |>
  pivot_longer(cols = c(`1999`, `2000`), names_to = "year",
               values_to = "population",
               names_transform = list(year = as.integer))
```

    ## # A tibble: 6 × 3
    ##   country      year population
    ##   <chr>       <int>      <dbl>
    ## 1 Afghanistan  1999   19987071
    ## 2 Afghanistan  2000   20595360
    ## 3 Brazil       1999  172006362
    ## 4 Brazil       2000  174504898
    ## 5 China        1999 1272915272
    ## 6 China        2000 1280428583

``` r
# 2
who_long2 |>
  filter(country == "Denmark", year == 2012) |>
  summarise(cases = sum(count))
```

    ## # A tibble: 1 × 1
    ##   cases
    ##   <dbl>
    ## 1   337

``` r
# 3
who_long2 |>
  filter(year == 2012, sex == "m", age == "1524") |>
  group_by(country) |>
  summarise(cases = sum(count), .groups = "drop") |>
  arrange(desc(cases)) |>
  head(3)
```

    ## # A tibble: 3 × 2
    ##   country   cases
    ##   <chr>     <dbl>
    ## 1 China     89657
    ## 2 India     75502
    ## 3 Indonesia 26237

``` r
# 4
who_long2 |> filter(year == 2012) |> summarise(countries = n_distinct(country))
```

    ## # A tibble: 1 × 1
    ##   countries
    ##       <int>
    ## 1       206

</details>

------------------------------------------------------------------------

## 6. Recap

- Tidy data: **one variable per column, one observation per row, one
  value per cell**.
- Information hiding in column headers (years, or `sp_m_014`-style
  codes) must be moved into real columns.
- `pivot_longer(cols, names_to, values_to)` stacks columns; `names_sep`
  splits a column name into several variables; `values_drop_na` removes
  empty cells.
- `NA` in reported data usually means “not reported”, not zero.
- Always check one value by hand after reshaping: pivots move numbers,
  never change them.

## 7. What comes next

In **Lesson 28** we go the other way with `pivot_wider()`, to build the
compact side-by-side tables that go into papers and reports, and we
split and join text columns with `separate` and `unite`.

**My own idea for you:** find the oldest spreadsheet you have, one made
to be read by people, with years or visits across the top. Try writing
down, on paper, what its tidy version would look like: the names of the
columns and what one row stands for. If you can do that, you already
think like `pivot_longer()`.
