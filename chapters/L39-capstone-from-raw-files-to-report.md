Lesson 39: Level 2 Capstone, From Raw Files to a Finished Result
================
Dr. Sandeep Kumar Singh

> **The real question for today:** Among people with smear-positive
> tuberculosis (TB) notified to the WHO in 2012, how many **women per
> 100 men** were notified in India, Brazil, Denmark and South Africa,
> and does the answer depend on **age**? We will answer it the way a
> real project does: starting from **raw files**, with every step
> written as code that anyone can re-run.

------------------------------------------------------------------------

## 1. Why this lesson matters

Until now each lesson taught one tool. A real analysis uses **all of
them, in order**, and what matters most is that the whole chain can be
**re-run from the raw files in one go**. That is what makes a result
reproducible: your colleague, your reviewer and you, six months later,
can all press “run” and get the same numbers.

This lesson contains no new function. It is the Level 2 exam, and the
model for how you can structure your own projects.

------------------------------------------------------------------------

## 2. The plan: raw in, clean out, results out

A good project separates **what you were given** from **what you made**:

    project/
      data/raw/        the files exactly as received (never edited)
      data/clean/      the cleaned tables your code creates
      output/          tables and figures your code creates
      R/               your script(s)

The rule: **raw files are read-only.** Every change happens in code, so
the path from raw to result is visible. Our pipeline has six stages:

| Stage | What we do | Lessons used |
|----|----|----|
| 1\. Import | Read the raw files with explicit types | 31 |
| 2\. Clean | Standardise text, split codes with a pattern, set factors | 35, 36, 38 |
| 3\. Reshape | Wide columns to a long tidy table | 27, 28 |
| 4\. Join | Add the population; check the keys | 29, 30 |
| 5\. Summarise | Counts and ratios by group | 24, 26 |
| 6\. Show and save | A figure, a table, files | 32 to 34, 31 |

------------------------------------------------------------------------

## 3. Stage by stage

### 3.0 Setting up the project folders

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
project <- file.path(tempdir(), "tb_project")
dir_raw   <- file.path(project, "data", "raw")
dir_clean <- file.path(project, "data", "clean")
dir_out   <- file.path(project, "output")

for (d in c(dir_raw, dir_clean, dir_out)) dir.create(d, recursive = TRUE, showWarnings = FALSE)

list.dirs(project, full.names = FALSE)
```

    ## [1] ""           "data"       "data/clean" "data/raw"   "output"

`dir.create(recursive = TRUE)` builds the nested folders in one go. In
your own project the raw folder already holds the files you received;
here we create “received” files from the real WHO tables inside R so
that the lesson runs anywhere:

``` r
write_csv(who2,       file.path(dir_raw, "who_tb_notifications.csv"))
write_csv(population, file.path(dir_raw, "population.csv"))

list.files(dir_raw)
```

    ## [1] "population.csv"           "who_tb_notifications.csv"

### 3.1 Stage 1: Import with explicit types

``` r
tb_raw  <- read_csv(file.path(dir_raw, "who_tb_notifications.csv"),
                    show_col_types = FALSE)
pop_raw <- read_csv(file.path(dir_raw, "population.csv"),
                    show_col_types = FALSE)

dim(tb_raw)
```

    ## [1] 7240   58

``` r
dim(pop_raw)
```

    ## [1] 4060    3

Our checks after import (Lesson 31): `7240 × 58` for the notifications
(one row per country and year, 56 columns of case counts) and `4060 × 3`
for the population. We also write **assertions**, lines that stop the
script if something is not as expected:

``` r
stopifnot(
  nrow(tb_raw) == 7240,
  ncol(tb_raw) == 58,
  all(c("country", "year") %in% names(tb_raw)),
  is.numeric(pop_raw$population)
)
```

`stopifnot()` does nothing when every condition is `TRUE`, and **stops
with a message** naming the first false one. It is the cheapest way to
catch a changed file next year, before it spoils the results.

### 3.2 Stage 2: Clean the text, one function used twice

The country names differ between the two tables in two cases that have
accents in one table and not in the other (Lesson 29). We write the
cleaning once, as a **function**, and apply it to both tables so they
are treated the same way:

``` r
standardise_country <- function(x) {
  x |>
    str_remove(" \\(.*\\)") |>          # drop the bracket part: "Iran (Islamic ...)"
    str_squish() |>                     # tidy spaces
    (\(z) case_when(
      str_detect(z, "Ivoire") ~ "Cote d'Ivoire",   # accents in one table only
      str_detect(z, "^Cura")  ~ "Curacao",
      .default = z
    ))()
}

standardise_country(c("Iran (Islamic Republic of)", "Curaçao", "India"))
```

    ## [1] "Iran"    "Curacao" "India"

Reading it: remove the bracket part (Lesson 35), squish spaces, then fix
the two known accent problems with `str_detect()` and `case_when()` (the
pattern `"Ivoire"` matches with or without the accent). The test on
three strings is a **unit test**: a tiny example where you know the
answer.

``` r
pop <- pop_raw |>
  mutate(country = standardise_country(country))

tb_wide <- tb_raw |>
  mutate(country = standardise_country(country))
```

### 3.3 Stage 3: Reshape, using a pattern to split the codes

The 56 columns are named `diagnosis_sex_age`. `pivot_longer()` can split
their names with the **regular expression** of Lesson 36:

``` r
tb_long <- tb_wide |>
  pivot_longer(
    cols            = -c(country, year),
    names_pattern   = "^(sp|sn|ep|rel)_([mf])_(\\d+)$",
    names_to        = c("diagnosis", "sex", "age_code"),
    values_to       = "cases",
    values_drop_na  = TRUE
  )

dim(tb_long)
```

    ## [1] 76046     6

``` r
count(tb_long, diagnosis)
```

    ## # A tibble: 4 × 2
    ##   diagnosis     n
    ##   <chr>     <int>
    ## 1 ep        14304
    ## 2 rel        2580
    ## 3 sn        14342
    ## 4 sp        44820

`names_pattern` takes the same three groups as in Lesson 36. If any
column name did **not** fit the pattern, `pivot_longer()` would stop
with an error, so the pattern doubles as a validation. 56 columns became
rows (7240 × 56 = 405,440 possible cells), and `values_drop_na = TRUE`
keeps the 76,046 cells that hold a number (Lesson 27): most cells are
`NA` because a country reports only some types of TB.

Now set the categories with `factor()` (Lesson 38), giving readable
labels and the **natural order of age**:

``` r
age_levels <- c("014", "1524", "2534", "3544", "4554", "5564", "65")
age_labels <- c("0-14", "15-24", "25-34", "35-44", "45-54", "55-64", "65+")

tb_long <- tb_long |>
  mutate(
    sex = factor(sex, levels = c("f", "m"), labels = c("Female", "Male")),
    age = factor(age_code, levels = age_levels, labels = age_labels, ordered = TRUE)
  ) |>
  select(-age_code)

stopifnot(!anyNA(tb_long$sex), !anyNA(tb_long$age))
levels(tb_long$age)
```

    ## [1] "0-14"  "15-24" "25-34" "35-44" "45-54" "55-64" "65+"

A value outside `levels` would have become `NA`, and the `stopifnot()`
line checks that none did.

### 3.4 Stage 4: Join the population, and check the keys

``` r
tb_2012 <- tb_long |> filter(year == 2012) |> distinct(country, year)

anti_join(tb_2012, pop, by = c("country", "year"))   # in TB table, not in population
```

    ## # A tibble: 0 × 2
    ## # ℹ 2 variables: country <chr>, year <dbl>

`anti_join()` (Lesson 29) lists the 2012 countries with **no**
population match. **An empty result means every key matched.** After
`standardise_country()` the accent problems are gone. Any country
printed here would be a lost row in the next step, so we make the script
stop if there is one:

``` r
unmatched <- anti_join(tb_2012, pop, by = c("country", "year"))
stopifnot(nrow(unmatched) == 0)
```

``` r
rates <- tb_long |>
  filter(diagnosis == "sp") |>                         # smear-positive only
  group_by(country, year) |>
  summarise(cases = sum(cases), .groups = "drop") |>
  inner_join(pop, by = c("country", "year")) |>
  mutate(rate_per_100k = 100000 * cases / population)

rates |>
  filter(year == 2012, country %in% c("India", "Brazil", "Denmark", "South Africa")) |>
  mutate(rate_per_100k = round(rate_per_100k, 1))
```

    ## # A tibble: 4 × 5
    ##   country       year  cases population rate_per_100k
    ##   <chr>        <dbl>  <dbl>      <dbl>         <dbl>
    ## 1 Brazil        2012  40108  198656019          20.2
    ## 2 Denmark       2012    107    5597760           1.9
    ## 3 India         2012 629589 1236686732          50.9
    ## 4 South Africa  2012 119898   52385920         229.

**Hand check:** India, 629,589 cases among 1,236,686,732 people: 629,589
÷ 1,236,686,732 × 100,000 = **50.9** per 100,000. We restricted to
smear-positive (`sp`) because India reported only that type in 2012
(Lesson 27); comparing it with a country that reports all types would
mix different definitions.

### 3.5 Stage 5: Summarise: women per 100 men

``` r
four <- c("India", "Brazil", "Denmark", "South Africa")

by_sex <- tb_long |>
  filter(diagnosis == "sp", year == 2012, country %in% four) |>
  group_by(country, sex) |>
  summarise(cases = sum(cases), .groups = "drop") |>
  pivot_wider(names_from = sex, values_from = cases) |>
  mutate(women_per_100_men = round(100 * Female / Male, 1))

by_sex
```

    ## # A tibble: 4 × 4
    ##   country      Female   Male women_per_100_men
    ##   <chr>         <dbl>  <dbl>             <dbl>
    ## 1 Brazil        12215  27893              43.8
    ## 2 Denmark          26     81              32.1
    ## 3 India        194193 435396              44.6
    ## 4 South Africa  52818  67080              78.7

**How to read the output:** in India 194,193 women and 435,396 men were
notified: 100 × 194,193 / 435,396 = **44.6 women per 100 men**. Brazil
has 43.8, Denmark 32.1 and South Africa 78.7. South Africa is the only
one of the four that comes close to equal numbers. Notification counts
depend on who reaches a health service as well as on who has the
disease, so these are ratios of **notified** cases.

Now by age group:

``` r
by_age <- tb_long |>
  filter(diagnosis == "sp", year == 2012, country %in% four) |>
  group_by(country, age, sex) |>
  summarise(cases = sum(cases), .groups = "drop") |>
  pivot_wider(names_from = sex, values_from = cases) |>
  mutate(women_per_100_men = if_else(Male > 0, 100 * Female / Male, NA_real_))

by_age |> filter(country == "Denmark")
```

    ## # A tibble: 7 × 5
    ##   country age   Female  Male women_per_100_men
    ##   <chr>   <ord>  <dbl> <dbl>             <dbl>
    ## 1 Denmark 0-14       3     0              NA  
    ## 2 Denmark 15-24      2     7              28.6
    ## 3 Denmark 25-34      7     9              77.8
    ## 4 Denmark 35-44      3    25              12  
    ## 5 Denmark 45-54      7    19              36.8
    ## 6 Denmark 55-64      3    15              20  
    ## 7 Denmark 65+        1     6              16.7

``` r
by_age |>
  filter(country == "India") |>
  mutate(across(where(is.numeric), \(x) round(x, 1)))
```

    ## # A tibble: 7 × 5
    ##   country age   Female  Male women_per_100_men
    ##   <chr>   <ord>  <dbl> <dbl>             <dbl>
    ## 1 India   0-14    8260  4697             176. 
    ## 2 India   15-24  53975 75502              71.5
    ## 3 India   25-34  47511 79594              59.7
    ## 4 India   35-44  33378 88111              37.9
    ## 5 India   45-54  23267 82356              28.3
    ## 6 India   55-64  17300 63814              27.1
    ## 7 India   65+    10502 41322              25.4

**A division by zero caught on the way.** Denmark notified 3 women and
**0 men** aged 0-14, so “women per 100 men” is undefined: `100 * 3 / 0`
would be `Inf` (infinity), which would break the figure silently. The
`if_else(Male > 0, ..., NA_real_)` in the code above turns it into `NA`
instead. Check for zero denominators whenever you compute a ratio of
counts. Denmark’s other age groups rest on 1 to 25 people each.

In India the ratio is **176 women per 100 men aged 0-14**, then falls
steadily to **25 per 100 men at 65 and over**. A pattern like this has
several possible explanations (who is tested, which children have a
smear-positive result, which older women are reached); the table shows
the **pattern**, not the reason. Small counts also make ratios jumpy:
Denmark has only 107 cases in total, so its age-specific ratios rest on
a handful of people.

### 3.6 Stage 6: A figure that tells the story

``` r
fig <- by_age |>
  drop_na(women_per_100_men) |>
  mutate(country = factor(country, levels = four)) |>
  ggplot(aes(x = age, y = women_per_100_men)) +
  geom_col(fill = "#0072B2") +
  geom_hline(yintercept = 100, linetype = "dashed", colour = "grey30") +
  facet_wrap(~ country, ncol = 2) +
  labs(
    title    = "Women per 100 men among notified smear-positive TB, 2012",
    subtitle = "Dashed line: equal numbers of women and men",
    x = "Age group (years)", y = "Women per 100 men",
    caption  = "Data: WHO via tidyr::who2 and tidyr::population"
  ) +
  theme_minimal(base_size = 12) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

fig
```

![](L39-capstone-from-raw-files-to-report_files/figure-gfm/figure-1.png)<!-- -->

**How to read the figure:** the dashed line at 100 marks equal numbers
of women and men. Bars above it are found only in the **youngest age
groups**: India at 0-14 (176), South Africa at 0-14 (136) and 15-24
(127) and Brazil at 0-14 (109). In every country the ratio then falls
below 100 in adult ages; in India it reaches 25 women per 100 men at 65
and over, in Brazil 35 to 48, and in South Africa it stays closest to
the line (99 at 65 and over). Denmark is below the line wherever it can
be calculated, but with so few cases its bars are the least certain, and
the 0-14 bar is missing because there were no male cases to divide by.

### 3.7 Saving everything

``` r
write_csv(by_sex, file.path(dir_out, "women_per_100_men_by_country.csv"))
write_csv(by_age, file.path(dir_out, "women_per_100_men_by_age.csv"))
saveRDS(tb_long, file.path(dir_clean, "tb_long.rds"))
ggsave(file.path(dir_out, "figure_women_per_100_men.png"), fig,
       width = 8, height = 5, dpi = 300)

if (requireNamespace("openxlsx", quietly = TRUE)) {
  openxlsx::write.xlsx(list(by_country = by_sex, by_age = by_age),
                       file.path(dir_out, "tb_results.xlsx"))
}

list.files(project, recursive = TRUE)
```

    ## [1] "data/clean/tb_long.rds"                 
    ## [2] "data/raw/population.csv"                
    ## [3] "data/raw/who_tb_notifications.csv"      
    ## [4] "output/figure_women_per_100_men.png"    
    ## [5] "output/women_per_100_men_by_age.csv"    
    ## [6] "output/women_per_100_men_by_country.csv"

`recursive = TRUE` lists the files inside every folder. The result is
the folder layout we planned, now filled: a clean table that later
scripts can read with `readRDS()`, two CSVs for sharing, an Excel
workbook for colleagues who prefer it (written only if `openxlsx` is
installed), and a publication-size figure.

### 3.8 Making it re-runnable: one script, one command

Copy the code of stages 1 to 6 (without the explanations) into a file
`R/analysis.R`. Then the whole project runs with:

``` r
source("R/analysis.R")
```

or from the terminal `Rscript R/analysis.R`. A good script has three
habits:

1.  **Everything at the top**: packages, folder paths and the few
    choices you may change (`year == 2012`, the list of countries).
2.  **Assertions** (`stopifnot()`) after each risky step.
3.  **No manual edits** between raw and result.

``` r
# Top of analysis.R: the choices you might change, in one place
params <- list(
  year      = 2012,
  diagnosis = "sp",
  countries = c("India", "Brazil", "Denmark", "South Africa")
)
```

------------------------------------------------------------------------

## 4. Common errors in whole projects

| What you see | What it means | Fix |
|----|----|----|
| The script works on your computer, not on a colleague’s | Absolute paths, or a package they lack | Relative paths; `library()` lines at the top |
| The numbers changed after re-running | The raw file changed, or a manual edit hid in the chain | Assertions on `dim()`; keep raw files read-only |
| A join silently drops rows | Key mismatches | `anti_join()` and `stopifnot(nrow(unmatched) == 0)` |
| A figure looks right but the numbers are wrong | The data were filtered differently than you think | Print the table behind every figure |
| A result you cannot reproduce | The steps live in your head | Put every step in code, in order |
| `stopifnot` stops with a long message | It is working: a check failed | Read the first false condition |

------------------------------------------------------------------------

## 5. Practice

1.  Change the **year** to 2005 and the diagnosis to **`sn`**
    (smear-negative) for the four countries. Is the result empty? In
    which **years** did each of the four countries report `sn` at all?
2.  Add a stage that computes the **share of cases that are in people
    aged 65 and over** for each of the four countries in 2012, and show
    it as a percentage.
3.  Write a function `women_per_100_men(data, country_name)` that
    returns the by-age table for one country, and call it for Brazil.
4.  Add an assertion that checks that the `Female` and `Male` columns of
    `by_sex` contain no missing values, and that the ratios are between
    10 and 300.

<details>

<summary>

Show answers
</summary>

``` r
# 1
tb_long |>
  filter(diagnosis == "sn", year == 2005, country %in% four) |>
  group_by(country, sex) |>
  summarise(cases = sum(cases), .groups = "drop") |>
  pivot_wider(names_from = sex, values_from = cases)   # empty: no sn rows in 2005
```

    ## # A tibble: 0 × 1
    ## # ℹ 1 variable: country <chr>

``` r
tb_long |>
  filter(diagnosis == "sn", country %in% four) |>
  group_by(country) |>
  summarise(years = str_c(sort(unique(year)), collapse = ", "))
```

    ## # A tibble: 4 × 2
    ##   country      years                                   
    ##   <chr>        <chr>                                   
    ## 1 Brazil       2006, 2007, 2008, 2009, 2010, 2011, 2012
    ## 2 Denmark      2006, 2007, 2008, 2009, 2010, 2011, 2012
    ## 3 India        2007                                    
    ## 4 South Africa 2006, 2007, 2008, 2009, 2010, 2011, 2012

``` r
# 2
tb_long |>
  filter(diagnosis == "sp", year == 2012, country %in% four) |>
  group_by(country) |>
  summarise(percent_65_plus = round(100 * sum(cases[age == "65+"]) / sum(cases), 1))
```

    ## # A tibble: 4 × 2
    ##   country      percent_65_plus
    ##   <chr>                  <dbl>
    ## 1 Brazil                   8  
    ## 2 Denmark                  6.5
    ## 3 India                    8.2
    ## 4 South Africa             3.5

``` r
# 3
women_per_100_men <- function(data, country_name) {
  data |>
    filter(diagnosis == "sp", year == 2012, country == country_name) |>
    group_by(age, sex) |>
    summarise(cases = sum(cases), .groups = "drop") |>
    pivot_wider(names_from = sex, values_from = cases) |>
    mutate(ratio = round(100 * Female / Male, 1))
}
women_per_100_men(tb_long, "Brazil")
```

    ## # A tibble: 7 × 4
    ##   age   Female  Male ratio
    ##   <ord>  <dbl> <dbl> <dbl>
    ## 1 0-14     303   277 109. 
    ## 2 15-24   2798  5027  55.7
    ## 3 25-34   3013  6811  44.2
    ## 4 35-44   2173  5387  40.3
    ## 5 45-54   1785  5128  34.8
    ## 6 55-64   1113  3103  35.9
    ## 7 65+     1030  2160  47.7

``` r
# 4
stopifnot(
  !anyNA(by_sex$Female), !anyNA(by_sex$Male),
  all(between(by_sex$women_per_100_men, 10, 300))
)
```

</details>

------------------------------------------------------------------------

## 6. Recap of Level 2

- **Control flow and functions** (19 to 22): conditions, loops, your own
  functions and the apply family.
- **The tidyverse core** (23 to 26): tibbles, the pipe, `select`,
  `filter`, `arrange`, `mutate`, `case_when`, `group_by` and
  `summarise`.
- **Reshaping and combining** (27 to 30): `pivot_longer`, `pivot_wider`,
  joins, stacking, duplicates and missing data.
- **Importing and plotting** (31 to 34): every common file type, and
  ggplot2 from first plot to saved figure.
- **Text, dates and factors** (35 to 38): `stringr`, regular
  expressions, `lubridate` and `forcats`.
- **This lesson (39):** all of it in one reproducible pipeline: raw
  files, assertions, tidy tables, joins, a figure, saved results.

## 7. What comes next

You have finished **Level 2**. In **Level 3 (Advanced)** we move from
using R to **programming** in R: functional programming with `purrr`,
writing robust functions and packages, environments and scope, R’s
object systems, speed and memory, debugging and testing, reproducible
reports and the tools for working at scale.

**My own idea for you:** take one real analysis you have already done by
hand (a table in a paper, a figure in a talk) and rebuild it in this
six-stage structure, from the raw file to the saved figure. When the new
numbers match the old ones you will trust your pipeline; when they do
not, you will have found something worth knowing.
