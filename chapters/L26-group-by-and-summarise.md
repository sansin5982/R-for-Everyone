Lesson 26: Summaries for Every Group with group_by and summarise
================
Dr. Sandeep Kumar Singh

<script type="text/javascript" async
    src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.0/es5/tex-mml-chtml.js">
</script>

> **The real question for today:** *Did mothers who smoked have more
> low-birth-weight babies than mothers who did not?* And, for the Pima
> women: *how do average glucose, BMI and age compare between women with
> and without diabetes?* Every one of these questions has the same
> shape: **split the table into groups, compute a number for each group,
> put the answers side by side.**

------------------------------------------------------------------------

## 1. Why this lesson matters

Almost every table in a health paper, “Table 1: characteristics by
group”, comes from this one pattern. In Lesson 22 we did it with
`tapply()` and `split()`. The dplyr version is `group_by()` followed by
`summarise()`. It is easier to read, it computes **many statistics at
once**, and it returns a tidy table you can sort, filter, plot or save.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 `summarise()`: many rows in, one row out

Take a pile of 189 birth weights. A summary squeezes it to **one row**:
how many, the mean, the percentage low. `summarise()` does exactly that:
you give each result a name and a formula.

### 2.2 `group_by()`: sort into piles first

Before summarising, imagine the sorting a clerk does at a clinic: all
smokers’ folders into one pile, all non-smokers’ into another.
`group_by(smoker)` does that **invisibly**: the table looks the same,
but R remembers the piles. The next `summarise()` then produces **one
row per pile**.

### 2.3 `n()` and a proportion from TRUE/FALSE

Two tricks you will use constantly:

- `n()` counts the rows in the current group.
- `mean()` of a TRUE/FALSE test is the **proportion of TRUEs** (Lesson
  21), so `100 * mean(bwt < 2500)` is a percentage.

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

``` r
births <- as_tibble(MASS::birthwt) |>
  mutate(smoker = if_else(smoke == 1, "Smoker", "Non-smoker"),
         race   = case_match(race, 1 ~ "White", 2 ~ "Black", 3 ~ "Other"))
```

    ## Warning: There was 1 warning in `mutate()`.
    ## ℹ In argument: `race = case_match(race, 1 ~ "White", 2 ~ "Black", 3 ~
    ##   "Other")`.
    ## Caused by warning:
    ## ! `case_match()` was deprecated in dplyr 1.2.0.
    ## ℹ Please use `recode_values()` instead.

``` r
pima <- as_tibble(MASS::Pima.tr2)
```

We reuse the new-column tools from Lesson 25 to make readable labels
before grouping.

### 3.2 `summarise()` on the whole table

``` r
births |>
  summarise(
    n        = n(),
    mean_bwt = mean(bwt),
    sd_bwt   = sd(bwt),
    pct_low  = 100 * mean(low)
  )
```

    ## # A tibble: 1 × 4
    ##       n mean_bwt sd_bwt pct_low
    ##   <int>    <dbl>  <dbl>   <dbl>
    ## 1   189    2945.   729.    31.2

**What each part does**

- `n = n()` creates a column called `n` holding the number of rows.
- `mean_bwt = mean(bwt)` and `sd_bwt = sd(bwt)` are the mean and
  standard deviation (Lesson 10).
- `pct_low = 100 * mean(low)`: the `low` column holds 0 or 1, so its
  mean is the **proportion** of 1s, times 100 for a percentage.

**How to read the output:** 189 babies, mean 2944.6 g, SD 729.2 g, and
31.2% low birth weight, the same numbers as the Lesson 18 fact sheet.

### 3.3 `group_by()` + `summarise()`: the main pattern

``` r
births |>
  group_by(smoker) |>
  summarise(
    n        = n(),
    mean_bwt = round(mean(bwt), 1),
    n_low    = sum(low),
    pct_low  = round(100 * mean(low), 1)
  )
```

    ## # A tibble: 2 × 5
    ##   smoker         n mean_bwt n_low pct_low
    ##   <chr>      <int>    <dbl> <int>   <dbl>
    ## 1 Non-smoker   115    3056.    29    25.2
    ## 2 Smoker        74    2772.    30    40.5

**Read it aloud:** *“Take the births, and then group by smoking status,
and then for each group count the babies, take the mean birth weight,
count the low-birth-weight babies and work out the percentage.”*

**How to read the output:** there are two rows, one per group.
Non-smokers: 115 mothers, mean 3055.7 g, 29 low-weight babies (25.2%).
Smokers: 74 mothers, mean 2771.9 g, 30 low-weight babies (40.5%).

**The percentages by hand**, so we trust what R did:

$$\text{Non-smokers: } \frac{29}{115} = 0.252 = 25.2\% \qquad
\text{Smokers: } \frac{30}{74} = 0.405 = 40.5\%$$

Smokers’ babies were lighter by about 284 g on average, and the share of
low-weight babies was 40.5% against 25.2%. We are *describing* the
groups here, not testing a hypothesis; that belongs to a statistics
course.

### 3.4 Two grouping variables

``` r
births |>
  group_by(smoker, race) |>
  summarise(n = n(), mean_bwt = round(mean(bwt)), .groups = "drop")
```

    ## # A tibble: 6 × 4
    ##   smoker     race      n mean_bwt
    ##   <chr>      <chr> <int>    <dbl>
    ## 1 Non-smoker Black    16     2854
    ## 2 Non-smoker Other    55     2816
    ## 3 Non-smoker White    44     3429
    ## 4 Smoker     Black    10     2504
    ## 5 Smoker     Other    12     2757
    ## 6 Smoker     White    52     2827

- Listing two variables gives one row for **each combination**: 2
  smoking groups times 3 race groups is 6 rows.
- `.groups = "drop"` tells dplyr to remove the grouping from the result.
  Without it, dplyr keeps the table grouped by the first variable and
  prints a message; later steps could then behave in surprising ways.

**How to read the output:** this repeats the Lesson 22 table, now with
the group sizes **beside** the means. Look at the `n` column: only 10
Black smokers and 12 “Other” smokers, so their means rest on very few
babies.

### 3.5 The Pima question: several statistics for each group

``` r
pima |>
  group_by(type) |>
  summarise(
    n             = n(),
    mean_glu      = round(mean(glu), 1),
    mean_bmi      = round(mean(bmi, na.rm = TRUE), 1),
    n_bmi_missing = sum(is.na(bmi)),
    mean_age      = round(mean(age), 1)
  )
```

    ## # A tibble: 2 × 6
    ##   type      n mean_glu mean_bmi n_bmi_missing mean_age
    ##   <fct> <int>    <dbl>    <dbl>         <int>    <dbl>
    ## 1 No      194     113      30.7             2     31.1
    ## 2 Yes     106     143.     34.6             1     36.7

**What is new:** `mean(bmi, na.rm = TRUE)` skips missing values (Lesson
9), and `sum(is.na(bmi))` counts them so that we always know how many
were left out. Women with diabetes had higher average glucose (143.3
against 113.0 mg/dl), higher BMI (34.6 against 30.7) and were older
(36.7 against 31.1 years).

### 3.6 The same summary for many columns: `across()`

``` r
pima |>
  group_by(type) |>
  summarise(across(c(glu, bp, skin, bmi),
                   \(x) round(mean(x, na.rm = TRUE), 1)))
```

    ## # A tibble: 2 × 5
    ##   type    glu    bp  skin   bmi
    ##   <fct> <dbl> <dbl> <dbl> <dbl>
    ## 1 No     113   70.8  27.1  30.7
    ## 2 Yes    143.  75.3  33.1  34.6

`across()` (Lesson 25) now works inside `summarise()`: one function,
four columns, no repeating. For two statistics at once, give a named
list:

``` r
pima |>
  group_by(type) |>
  summarise(across(c(glu, bmi),
                   list(mean = \(x) mean(x, na.rm = TRUE),
                        sd   = \(x) sd(x, na.rm = TRUE)),
                   .names = "{.col}_{.fn}")) |>
  mutate(across(where(is.numeric), \(x) round(x, 1)))
```

    ## # A tibble: 2 × 5
    ##   type  glu_mean glu_sd bmi_mean bmi_sd
    ##   <fct>    <dbl>  <dbl>    <dbl>  <dbl>
    ## 1 No        113    24.9     30.7    6.5
    ## 2 Yes       143.   28.7     34.6    5.6

The `.names = "{.col}_{.fn}"` rule builds column names such as
`glu_mean` and `glu_sd`; `{.fn}` is the label of the function from the
list.

### 3.7 A proportion with missing values: be careful with the denominator

``` r
pima |>
  group_by(type) |>
  summarise(
    n_measured = sum(!is.na(bmi)),
    pct_obese  = round(100 * mean(bmi >= 30, na.rm = TRUE), 1)
  )
```

    ## # A tibble: 2 × 3
    ##   type  n_measured pct_obese
    ##   <fct>      <int>     <dbl>
    ## 1 No           192      50.5
    ## 2 Yes          105      82.9

`!is.na(bmi)` is TRUE for women **with** a BMI, so its `sum()` counts
them. `mean(..., na.rm = TRUE)` divides by those women only. So the
50.5% obese in the “No” group is out of the **192 women measured**, not
194. Always report the denominator next to a percentage.

### 3.8 `count()`: the shortcut for “how many in each group”

``` r
births |> count(race)
```

    ## # A tibble: 3 × 2
    ##   race      n
    ##   <chr> <int>
    ## 1 Black    26
    ## 2 Other    67
    ## 3 White    96

``` r
births |> count(race, sort = TRUE)          # biggest group first
```

    ## # A tibble: 3 × 2
    ##   race      n
    ##   <chr> <int>
    ## 1 White    96
    ## 2 Other    67
    ## 3 Black    26

``` r
births |> count(smoker, race)
```

    ## # A tibble: 6 × 3
    ##   smoker     race      n
    ##   <chr>      <chr> <int>
    ## 1 Non-smoker Black    16
    ## 2 Non-smoker Other    55
    ## 3 Non-smoker White    44
    ## 4 Smoker     Black    10
    ## 5 Smoker     Other    12
    ## 6 Smoker     White    52

`count(x)` is shorthand for `group_by(x) |> summarise(n = n())`. Adding
`sort = TRUE` puts the biggest group on top.

### 3.9 Percentages inside groups: `group_by()` + `mutate()`

`mutate()` also respects the groups. It does not collapse rows; it
calculates **within** each group.

``` r
births |>
  count(smoker, race) |>
  group_by(smoker) |>
  mutate(pct = round(100 * n / sum(n), 1)) |>
  ungroup()
```

    ## # A tibble: 6 × 4
    ##   smoker     race      n   pct
    ##   <chr>      <chr> <int> <dbl>
    ## 1 Non-smoker Black    16  13.9
    ## 2 Non-smoker Other    55  47.8
    ## 3 Non-smoker White    44  38.3
    ## 4 Smoker     Black    10  13.5
    ## 5 Smoker     Other    12  16.2
    ## 6 Smoker     White    52  70.3

**What each part does:** `count(smoker, race)` gives a count per
combination. `group_by(smoker)` then makes the next step work **within
each smoking group**, so `sum(n)` is the total for that group, not for
the whole table. `ungroup()` removes the grouping when we are done.

**How to read the output:** 70.3% of smoking mothers were White, against
38.3% of non-smoking mothers. In this sample, smoking and race group are
tangled up together. That is worth knowing before anyone compares birth
weights between smokers and non-smokers.

### 3.10 Top row per group: `slice_max()`

``` r
births |>
  group_by(race) |>
  slice_max(bwt, n = 1) |>
  select(race, bwt, age, smoker)
```

    ## # A tibble: 3 × 4
    ## # Groups:   race [3]
    ##   race    bwt   age smoker    
    ##   <chr> <int> <int> <chr>     
    ## 1 Black  3860    16 Non-smoker
    ## 2 Other  4054    26 Non-smoker
    ## 3 White  4990    45 Non-smoker

`slice_max(bwt, n = 1)` keeps the heaviest baby, and with
`group_by(race)` it does so **in each race group**: three rows instead
of one.

### 3.11 A shortcut: `.by`

Since dplyr 1.1 you can group inside the verb:

``` r
births |> summarise(mean_bwt = mean(bwt), .by = smoker)
```

    ## # A tibble: 2 × 2
    ##   smoker     mean_bwt
    ##   <chr>         <dbl>
    ## 1 Non-smoker    3056.
    ## 2 Smoker        2772.

Same numbers as `group_by() |> summarise()`, with no need to
`ungroup()`. Both styles are common in real code, so you should
recognise each.

### 3.12 An age gradient

One more real pattern, with a numeric variable cut into groups (Lesson
19) and the share with diabetes in each:

``` r
pima |>
  mutate(age_group = cut(age, breaks = c(20, 30, 40, 50, Inf),
                         right = FALSE,
                         labels = c("20-29", "30-39", "40-49", "50+"))) |>
  group_by(age_group) |>
  summarise(n = n(), pct_diabetes = round(100 * mean(type == "Yes"), 1))
```

    ## # A tibble: 4 × 3
    ##   age_group     n pct_diabetes
    ##   <fct>     <int>        <dbl>
    ## 1 20-29       155         21.3
    ## 2 30-39        67         46.3
    ## 3 40-49        42         59.5
    ## 4 50+          36         47.2

**How to read the output:** the share of women with diabetes climbs from
21.3% in the twenties to 59.5% in the forties, then 47.2% in the 50+
group. The oldest group has only 36 women, another reminder to read `n`
with each percentage.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `summarise()` has grouped output by ‘smoker’. You can override using the `.groups` argument. | Not an error: the result is still grouped by the first variable | Add `.groups = "drop"` or `ungroup()` |
| A summary column is all `NA` | Missing values in the column and no `na.rm = TRUE` | Add `na.rm = TRUE` inside `mean()` etc. |
| Only one row comes back, not one per group | You forgot `group_by()` or ran `ungroup()` too early | Check the line order |
| `object 'n' not found` | You used `n` before creating it | Create it in an earlier `summarise()` or use `n()` |
| Percentages add up to 100 over the whole table, not within groups | `mutate()` ran with no grouping | Add `group_by()` before it |
| Output is surprising later in the pipeline | A leftover grouping is still active | Finish grouped work with `ungroup()` |

------------------------------------------------------------------------

## 5. Practice

1.  In `births`, for each race group give the number of mothers and the
    mean age.
2.  In `pima`, for each `type`, give the median age and the maximum
    glucose.
3.  In `births`, what percentage of mothers had hypertension (`ht == 1`)
    among smokers and among non-smokers?
4.  In `births`, group by the number of physician visits in the first
    trimester (`ftv`) and report how many mothers there were and the
    mean birth weight for each value.
5.  Which `ftv` groups from question 4 have fewer than 10 mothers? What
    does that tell you about their means?

<details>

<summary>

Show answers
</summary>

``` r
# 1
births |> group_by(race) |> summarise(n = n(), mean_age = round(mean(age), 1))
```

    ## # A tibble: 3 × 3
    ##   race      n mean_age
    ##   <chr> <int>    <dbl>
    ## 1 Black    26     21.5
    ## 2 Other    67     22.4
    ## 3 White    96     24.3

``` r
# 2
pima |> group_by(type) |> summarise(median_age = median(age), max_glu = max(glu))
```

    ## # A tibble: 2 × 3
    ##   type  median_age max_glu
    ##   <fct>      <dbl>   <int>
    ## 1 No            27     193
    ## 2 Yes           34     199

``` r
# 3
births |> group_by(smoker) |> summarise(pct_ht = round(100 * mean(ht == 1), 1))
```

    ## # A tibble: 2 × 2
    ##   smoker     pct_ht
    ##   <chr>       <dbl>
    ## 1 Non-smoker    6.1
    ## 2 Smoker        6.8

``` r
# 4
births |> group_by(ftv) |> summarise(n = n(), mean_bwt = round(mean(bwt)))
```

    ## # A tibble: 6 × 3
    ##     ftv     n mean_bwt
    ##   <int> <int>    <dbl>
    ## 1     0   100     2865
    ## 2     1    47     3108
    ## 3     2    30     3010
    ## 4     3     7     2522
    ## 5     4     4     3168
    ## 6     6     1     3303

``` r
# 5
births |> count(ftv) |> filter(n < 10)
```

    ## # A tibble: 3 × 2
    ##     ftv     n
    ##   <int> <int>
    ## 1     3     7
    ## 2     4     4
    ## 3     6     1

``` r
# ftv = 3 (7 mothers), ftv = 4 (4 mothers) and ftv = 6 (1 mother): their
# means describe a handful of babies and should not be interpreted.
```

</details>

------------------------------------------------------------------------

## 6. Recap

- `summarise()` squeezes rows into one summary row; name each result.
- `group_by()` + `summarise()` gives one row **per group**; `.by` does
  the same inside the verb.
- `n()` counts, `mean(test)` gives a proportion, `na.rm = TRUE` skips
  missing values: report how many were skipped.
- `count()` is the shortcut for group sizes; `across()` repeats a
  summary over many columns.
- `group_by()` + `mutate()` calculates **within** groups; finish with
  `ungroup()`.
- Always read the group size `n` next to the group mean or percentage.

## 7. What comes next

That completes **Module 6: Data wrangling with the tidyverse**. You can
now go from a raw table to a “Table 1” of group summaries in a few
readable lines. In **Module 7** we reshape tables with `tidyr` (wide to
long and back) and join tables from different sources, which is where
the *tidy data* idea becomes essential.

**My own idea for you:** write your own “Table 1” function from this
module: one function that takes a data frame, a grouping column and a
list of numeric columns, and returns the `group_by()` + `summarise()`
table with `n` and means. You will reuse it in every study, and it joins
Lesson 21 (functions) to Lesson 26 (summaries) in a single tool.
