Lesson 25: Creating New Columns with mutate and case_when
================
Dr. Sandeep Kumar Singh

<script type="text/javascript" async
    src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.0/es5/tex-mml-chtml.js">
</script>

> **The real question for today:** The Baystate data record the mother’s
> weight in **pounds** and her age as a number. A report for a Danish or
> Indian clinic needs weight in **kilograms**, mothers in **age
> groups**, babies in the WHO **birth-weight classes**, and readable
> labels instead of 0 and 1. None of these columns exists yet. How do we
> make them without touching the original data?

------------------------------------------------------------------------

## 1. Why this lesson matters

Raw data are rarely in the form you need. Real work is full of *derived*
columns: unit conversions, categories from numbers, labels for codes,
standardised scores. `mutate()` is the dplyr verb that adds or changes
columns, and `case_when()` is its partner for “if this, then that”
decisions with more than two outcomes. You met the base R versions
(`ifelse()` and `cut()`) in Lesson 19; here is how tidyverse users do
the same thing in a pipeline.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 `mutate()`: add a column

Imagine adding a new column to the right of your spreadsheet whose cells
are all calculated from other columns, for example `=B2*0.4536`.
`mutate(new_column = formula)` does this for **every row at once**, and
it can use any existing column by its bare name.

### 2.2 `if_else()` and `case_when()`: deciding row by row

Two outcomes (smoker or not) use `if_else(test, yes, no)`. More than two
use `case_when()`: you write a list of rules, and each row gets the
answer of the **first rule that is TRUE for that row**, like a triage
nurse working down a checklist.

### 2.3 `across()`: do the same to several columns

If five columns need the same fix, writing five lines invites typos.
`across(columns, function)` applies one function to many columns inside
`mutate()`.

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
births <- as_tibble(MASS::birthwt)
pima   <- as_tibble(MASS::Pima.tr2)
```

### 3.2 `mutate()`: a unit conversion

``` r
births |>
  mutate(lwt_kg = round(lwt * 0.45359237, 1)) |>
  select(lwt, lwt_kg) |>
  head(3)
```

    ## # A tibble: 3 × 2
    ##     lwt lwt_kg
    ##   <int>  <dbl>
    ## 1   182   82.6
    ## 2   155   70.3
    ## 3   105   47.6

**What each part does**

- `mutate(lwt_kg = ...)` creates a new column named `lwt_kg` (the name
  goes on the **left** of `=`).
- `lwt * 0.45359237` multiplies every mother’s weight in pounds by the
  exact conversion factor (1 pound is 0.45359237 kg).
- `round(..., 1)` keeps one decimal.
- `select(lwt, lwt_kg)` then shows the old and the new column side by
  side so we can check the result: 182 lb became 82.6 kg.

**Always check a new column against a case you can calculate by hand.**
Here $182 \times 0.45359237 = 82.55$, which rounds to 82.6.

### 3.3 Several new columns, each can use the one before

``` r
births |>
  mutate(
    lwt_kg  = round(lwt * 0.45359237, 1),
    bwt_kg  = bwt / 1000,
    ratio   = round(bwt_kg / lwt_kg * 100, 2)   # uses the two columns just made
  ) |>
  select(lwt_kg, bwt_kg, ratio) |>
  head(3)
```

    ## # A tibble: 3 × 3
    ##   lwt_kg bwt_kg ratio
    ##    <dbl>  <dbl> <dbl>
    ## 1   82.6   2.52  3.05
    ## 2   70.3   2.55  3.63
    ## 3   47.6   2.56  5.37

Inside one `mutate()` the new columns are built **in order**, so `ratio`
can use `lwt_kg` and `bwt_kg` made just above it. `ratio` is the baby’s
weight as a percentage of the mother’s weight, a made-up but easy to
check number. Separate the columns by commas and give each its own line
for readability.

### 3.4 Two outcomes: `if_else()`

``` r
births |>
  mutate(smoker = if_else(smoke == 1, "Smoker", "Non-smoker")) |>
  count(smoker)
```

    ## # A tibble: 2 × 2
    ##   smoker         n
    ##   <chr>      <int>
    ## 1 Non-smoker   115
    ## 2 Smoker        74

`if_else(test, yes, no)` is the tidyverse version of `ifelse()` from
Lesson 19. It is **stricter**: both answers must be the same type (here
both text), which prevents silent mix-ups. `count(smoker)` is a new
helper that counts the rows in each group: 74 smokers and 115
non-smokers, as before.

### 3.5 More than two outcomes: `case_when()`

``` r
births <- births |>
  mutate(
    bwt_class = case_when(
      bwt <  1500 ~ "Very low",
      bwt <  2500 ~ "Low",
      bwt >= 2500 ~ "Normal"
    ),
    age_group = case_when(
      age <  20 ~ "Under 20",
      age <  30 ~ "20-29",
      age >= 30 ~ "30 and over"
    )
  )

births |> count(bwt_class)
```

    ## # A tibble: 3 × 2
    ##   bwt_class     n
    ##   <chr>     <int>
    ## 1 Low          54
    ## 2 Normal      130
    ## 3 Very low      5

``` r
births |> count(age_group)
```

    ## # A tibble: 3 × 2
    ##   age_group       n
    ##   <chr>       <int>
    ## 1 20-29         111
    ## 2 30 and over    27
    ## 3 Under 20       51

**How `case_when()` reads**

- Each line is `test ~ result`. The `~` (tilde) can be read as **“then
  give”**.
- R tests the lines **top to bottom** for each baby and uses the first
  TRUE. A baby of 1200 g passes the first test and gets “Very low”; R
  never looks further. A baby of 2000 g fails the first test, passes the
  second (`< 2500`) and is “Low”. This is why we do **not** need to
  write `bwt >= 1500 & bwt < 2500`: a baby reaching the second line has
  already failed the first.
- The last line is written as a real test (`bwt >= 2500`), not a
  catch-all. That way a baby with a **missing** weight matches no line
  and correctly stays `NA` instead of being mislabelled “Normal”.
- We stored the result back in `births` with `<-` so the new columns are
  available later.

**How to read the output:** 5 very low, 54 low and 130 normal babies
(the same as `cut()` in Lesson 19), and 51 mothers under 20, 111 aged 20
to 29, and 27 aged 30 or over.

### 3.6 Putting the categories in a sensible order

``` r
births <- births |>
  mutate(
    bwt_class = factor(bwt_class, levels = c("Very low", "Low", "Normal")),
    age_group = factor(age_group, levels = c("Under 20", "20-29", "30 and over"))
  )

births |> count(bwt_class)
```

    ## # A tibble: 3 × 2
    ##   bwt_class     n
    ##   <fct>     <int>
    ## 1 Very low      5
    ## 2 Low          54
    ## 3 Normal      130

Text columns sort alphabetically, which would put “Low” before “Normal”
before “Very low”. Turning them into **factors** with `levels` in the
order we want (Lesson 11) fixes the order in every table and plot we
make later.

### 3.7 The same idea on the Pima BMI, with missing values

``` r
pima <- pima |>
  mutate(
    bmi_class = case_when(
      bmi <  18.5 ~ "Underweight",
      bmi <  25   ~ "Normal",
      bmi <  30   ~ "Overweight",
      bmi >= 30   ~ "Obese"
    )
  )

pima |> count(bmi_class)
```

    ## # A tibble: 5 × 2
    ##   bmi_class       n
    ##   <chr>       <int>
    ## 1 Normal         41
    ## 2 Obese         184
    ## 3 Overweight     70
    ## 4 Underweight     2
    ## 5 <NA>            3

**How to read the output:** 2 underweight, 41 normal, 70 overweight and
184 obese women, plus **3 `NA`** for the women without a BMI. Because
the rules are tests on `bmi`, and a test on a missing value is `NA`,
those 3 women match no rule and are honestly reported as missing. The
counts agree with the `cut()` result in Lesson 19.

### 3.8 Turning codes into labels with `case_match()`

The data store the mother’s race as 1, 2 or 3 and the smoking status as
0 or 1. A report must show words.

``` r
births |>
  mutate(race = case_match(race, 1 ~ "White", 2 ~ "Black", 3 ~ "Other")) |>
  count(race)
```

    ## Warning: There was 1 warning in `mutate()`.
    ## ℹ In argument: `race = case_match(race, 1 ~ "White", 2 ~ "Black", 3 ~
    ##   "Other")`.
    ## Caused by warning:
    ## ! `case_match()` was deprecated in dplyr 1.2.0.
    ## ℹ Please use `recode_values()` instead.

    ## # A tibble: 3 × 2
    ##   race      n
    ##   <chr> <int>
    ## 1 Black    26
    ## 2 Other    67
    ## 3 White    96

`case_match(column, old ~ new, ...)` swaps exact values for labels. Use
`case_when()` when the rule is a **test** (`age < 20`) and
`case_match()` when it is a plain **lookup** (`1` means White).

### 3.9 `across()`: one fix for several columns

Three columns (`smoke`, `ht`, `ui`) are all 0/1 flags, for smoking,
hypertension and uterine irritability. We turn all three into No/Yes
factors in one step.

``` r
births_labelled <- births |>
  mutate(across(c(smoke, ht, ui),
                \(x) factor(x, levels = c(0, 1), labels = c("No", "Yes"))))

births_labelled |> count(smoke, ht)
```

    ## # A tibble: 4 × 3
    ##   smoke ht        n
    ##   <fct> <fct> <int>
    ## 1 No    No      108
    ## 2 No    Yes       7
    ## 3 Yes   No       69
    ## 4 Yes   Yes       5

**What each part does**

- `across(c(smoke, ht, ui), ...)` selects the three columns.
- `\(x) factor(x, ...)` is a small unnamed function (Lesson 22) written
  with the short `\(x)` form, which means *“for each column, call it `x`
  and do this”*.
- The result keeps the same column names but now they hold No/Yes
  factors.
- `count(smoke, ht)` counts every combination: 108 mothers neither
  smoked nor had hypertension; 7 had hypertension only; 69 smoked only;
  5 did both.

### 3.10 A worked mathematical example: standardising a column

Statisticians often convert a measurement to a **z-score**, how many
standard deviations a value is above or below the column mean, so that
variables with different units become comparable:

$$z = \frac{x - \bar{x}}{s}$$

Here $x$ is one value, $\bar{x}$ the mean of the column and $s$ its
standard deviation (Lesson 10). For the first Pima woman, glucose is
$x = 86$; the column has $\bar{x} = 123.74$ and $s = 30.01$:

$$z = \frac{86 - 123.74}{30.01} = \frac{-37.74}{30.01} \approx -1.26$$

She is 1.26 standard deviations **below** the average glucose. Now let R
do it for four columns at once:

``` r
pima |>
  mutate(across(c(glu, bp, skin, bmi),
                \(x) round((x - mean(x, na.rm = TRUE)) / sd(x, na.rm = TRUE), 2),
                .names = "{.col}_z")) |>
  select(glu, glu_z, bp_z, bmi_z) |>
  head(3)
```

    ## # A tibble: 3 × 4
    ##     glu glu_z  bp_z bmi_z
    ##   <int> <dbl> <dbl> <dbl>
    ## 1    86 -1.26 -0.37 -0.29
    ## 2   195  2.37 -0.2  -1.07
    ## 3    77 -1.56  0.83  0.58

- `.names = "{.col}_z"` says: **do not overwrite**; create new columns
  called `glu_z`, `bp_z`, … where `{.col}` stands for the original name.
- `na.rm = TRUE` is needed inside because blood pressure, skin fold and
  BMI have missing values (Lesson 9).

**How to read the output:** the first woman’s `glu_z` is -1.26, matching
our hand calculation. The second woman (glucose 195) has $z = +2.37$,
unusually high.

### 3.11 A unit conversion with a real meaning

``` r
pima |>
  mutate(glu_mmol = round(glu / 18.016, 1)) |>
  select(glu, glu_mmol) |>
  head(3)
```

    ## # A tibble: 3 × 2
    ##     glu glu_mmol
    ##   <int>    <dbl>
    ## 1    86      4.8
    ## 2   195     10.8
    ## 3    77      4.3

Glucose in these data is in mg/dl, as in the US, while India, Denmark
and most of the world report mmol/L. Dividing by about 18 converts
between them, so 195 mg/dl is 10.8 mmol/L. A *derived column with the
unit in its name* prevents a very common and serious kind of mistake.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `object 'bmi_kg' not found` inside `mutate()` | You used a new column **before** it was created | Put the line that creates it above the line that uses it |
| `Can't combine <character> and <double>` in `if_else`/`case_when` | The answers have different types, e.g. `"Low"` and `0` | Make every answer the same type |
| Every row is `NA` in the new column | None of your `case_when` tests matched | Check the tests against `count()` of the original |
| New column missing afterwards | The result was printed but not stored | Use `births <- births |> mutate(...)` |
| `Caused by error in case_when(): ... unused argument` | A missing comma between two rules | Each `test ~ result` rule needs a comma after it |
| Groups sort as “Low, Normal, Very low” | Text sorts alphabetically | Convert to a factor with `levels` |

------------------------------------------------------------------------

## 5. Practice

1.  In `births`, create `lwt_kg` (mother’s weight in kg) and then find
    the heaviest mother in kg.
2.  Create `young` which is `"Yes"` if the mother is under 20, otherwise
    `"No"`, and count each.
3.  Create `bmi_obese`, `"Obese"` if BMI is 30 or more, `"Not obese"`
    otherwise, in `pima` (watch out for the 3 missing values). How many
    are in each group *including* `NA`?
4.  Create `glu_class` in `pima` using `case_when()`: `"Normal"` below
    100, `"Elevated"` from 100 to 125, `"High"` at 126 or more. Count
    the groups by diabetes `type`. (These are fasting-glucose cut-offs
    in mg/dl, used here only to practise the code, since the Pima
    glucose is measured after a glucose drink.)

<details>

<summary>

Show answers
</summary>

``` r
# 1
births |> mutate(lwt_kg = lwt * 0.45359237) |> summarise(max_kg = round(max(lwt_kg), 1))
```

    ## # A tibble: 1 × 1
    ##   max_kg
    ##    <dbl>
    ## 1   113.

``` r
# 2
births |> mutate(young = if_else(age < 20, "Yes", "No")) |> count(young)
```

    ## # A tibble: 2 × 2
    ##   young     n
    ##   <chr> <int>
    ## 1 No      138
    ## 2 Yes      51

``` r
# 3  (if_else keeps NA as NA)
pima |>
  mutate(bmi_obese = if_else(bmi >= 30, "Obese", "Not obese")) |>
  count(bmi_obese)
```

    ## # A tibble: 3 × 2
    ##   bmi_obese     n
    ##   <chr>     <int>
    ## 1 Not obese   113
    ## 2 Obese       184
    ## 3 <NA>          3

``` r
# 4
pima |>
  mutate(glu_class = case_when(
    glu <  100 ~ "Normal",
    glu <= 125 ~ "Elevated",
    glu >= 126 ~ "High"
  )) |>
  count(type, glu_class)
```

    ## # A tibble: 6 × 3
    ##   type  glu_class     n
    ##   <fct> <chr>     <int>
    ## 1 No    Elevated     82
    ## 2 No    High         52
    ## 3 No    Normal       60
    ## 4 Yes   Elevated     27
    ## 5 Yes   High         74
    ## 6 Yes   Normal        5

</details>

------------------------------------------------------------------------

## 6. Recap

- `mutate(new = formula)` adds columns; later lines can use earlier
  ones.
- `if_else()` for two outcomes, `case_when(test ~ result)` for many; the
  **first TRUE rule wins**, and ending with a real test keeps `NA` as
  `NA`.
- `case_match()` swaps codes for labels; `factor(levels = ...)` fixes
  the order of categories.
- `across(columns, function)` applies one change to many columns;
  `.names` protects the originals.
- Always check a new column on a row you can calculate by hand.

## 7. What comes next

We now know how to choose, filter, sort and create. In **Lesson 26** we
learn the verbs that answer most scientific questions: `group_by()` and
`summarise()`, which compute a statistic **for each group** in one
pipeline, the tidy replacement for the `tapply()` of Lesson 22.

**My own idea for you:** pick one derived variable that matters in your
own field, for example an eGFR category or a risk-allele count, write
its definition in one sentence from a guideline, then code it with
`case_when()` and check three rows by hand. Keeping the guideline
sentence as a comment above the code makes the script self-documenting.
