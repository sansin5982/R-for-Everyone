Lesson 38: Factors and Categories with forcats
================
Dr. Sandeep Kumar Singh

> **The real question for today:** In the Australian AIDS data, patients
> are grouped by **transmission category** (eight groups, one of which
> holds 87% of the patients) and by **state** (four groups). How do we
> list the categories in a **sensible order**, give them **readable
> names**, **merge** the tiny groups, and make sure that R uses the
> group we want as the **reference** in a model?

------------------------------------------------------------------------

## 1. Why this lesson matters

Most health variables are categories: sex, smoking status, severity
grade, hospital, ward, genotype. R stores them as **factors**. Factors
are the reason a table lists “Black, Other, White” in alphabetical order
when you wanted “White, Black, Other”; the reason a bar chart puts the
most common group last; the reason a regression compares everyone with
an unexpected reference group; and the reason a number can silently turn
into the wrong number. `forcats` (“for categorical variables”) is the
package that fixes all of this.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 A factor is a questionnaire with fixed answers

Imagine a form with tick boxes for “state”: ☐ NSW ☐ Other ☐ QLD ☐ VIC.
The person can only tick one of these **allowed answers**. Inside R a
factor works the same way, with two parts:

- the **levels**: the list of allowed answers, in a fixed order;
- the **codes**: for each patient, a whole number saying **which** box
  was ticked (1 = first level, 2 = second level, and so on).

R prints the labels, but stores the numbers. That is efficient, and it
is also the source of the classic trap in section 3.1.

### 2.2 Why the order of the levels matters

By default, levels are **alphabetical** (or numerical). The order
controls: the order of rows in tables, the order of bars and boxes in
plots, the order of panels in facets, and **which group is the
reference** in a model (the first level). Setting the order deliberately
is part of the analysis, not decoration.

### 2.3 The `forcats` toolbox

| Job                            | Function                         |
|--------------------------------|----------------------------------|
| Order by how common            | `fct_infreq()`, `fct_rev()`      |
| Order by another variable      | `fct_reorder()`                  |
| Move chosen levels first       | `fct_relevel()`                  |
| Rename levels                  | `fct_recode()`                   |
| Merge levels into groups       | `fct_collapse()`                 |
| Lump small levels into “Other” | `fct_lump_n()`, `fct_lump_min()` |
| Make `NA` a visible level      | `fct_na_value_to_level()`        |
| Remove unused levels           | `droplevels()`                   |

------------------------------------------------------------------------

## 3. The code, line by line

### 3.1 Levels, codes, and a dangerous trap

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
aids <- as_tibble(MASS::Aids2)

levels(aids$T.categ)
```

    ## [1] "hs"     "hsid"   "id"     "het"    "haem"   "blood"  "mother" "other"

``` r
table(aids$T.categ)
```

    ## 
    ##     hs   hsid     id    het   haem  blood mother  other 
    ##   2465     72     48     41     46     94      7     70

`levels()` lists the allowed answers in order, here the order in which
the original data were coded (`hs`, `hsid`, `id`, `het`…). `table()`
counts patients per level: 2465 are `hs`, only 7 are `mother`.

``` r
head(aids$T.categ)
```

    ## [1] hs   hs   hs   haem hs   hs  
    ## Levels: hs hsid id het haem blood mother other

``` r
head(as.integer(aids$T.categ))
```

    ## [1] 1 1 1 5 1 1

The first six patients are printed as `hs hs hs haem hs hs`, but stored
as the codes 1, 1, 1, 5, 1, 1 (`haem` is the 5th level). Now the trap. A
factor whose labels look like numbers:

``` r
dose <- factor(c("10", "5", "10", "20"))

as.numeric(dose)                    # WRONG: the codes, not the values
```

    ## [1] 1 3 1 2

``` r
as.numeric(as.character(dose))      # RIGHT: first labels, then numbers
```

    ## [1] 10  5 10 20

`as.numeric(dose)` returns **1 3 1 2**, the level codes (`"10"` is level
1 because levels are sorted as text: `"10"`, `"20"`, `"5"`). A dose of 5
turns into 3! The safe rule: to get the numbers back from a factor, **go
through `as.character()`** first. (If you read a CSV with `read_csv()`,
this problem does not arise because columns are not made factors by
accident.)

### 3.2 Making a factor: `factor(levels, labels)`

``` r
bwt <- as_tibble(MASS::birthwt) |>
  mutate(race  = factor(race,  levels = 1:3, labels = c("White", "Black", "Other")),
         smoke = factor(smoke, levels = 0:1, labels = c("Non-smoker", "Smoker")))

levels(bwt$race)
```

    ## [1] "White" "Black" "Other"

``` r
count(bwt, race)
```

    ## # A tibble: 3 × 2
    ##   race      n
    ##   <fct> <int>
    ## 1 White    96
    ## 2 Black    26
    ## 3 Other    67

`levels = 1:3` says which values exist and in which order, and `labels`
gives each one a name. A value that is **not** in `levels` becomes `NA`,
which is a useful alarm: if the count of `NA`s after `factor()` is not
zero, some code in your data was unexpected.

### 3.3 Ordered factors: when “bigger” means something

Age groups, cancer stages and severity grades have a **natural order**.
An **ordered** factor knows it:

``` r
aids <- aids |>
  mutate(age_group = cut(age, breaks = c(0, 30, 40, 50, Inf), right = FALSE,
                         labels = c("<30", "30-39", "40-49", "50+"),
                         ordered_result = TRUE))

count(aids, age_group)
```

    ## # A tibble: 4 × 2
    ##   age_group     n
    ##   <ord>     <int>
    ## 1 <30         623
    ## 2 30-39      1143
    ## 3 40-49       767
    ## 4 50+         310

`cut()` (Lesson 19) cuts age at 30, 40 and 50, with `right = FALSE` so
that 30 belongs to “30-39”. `ordered_result = TRUE` makes the result
ordered: the levels print as `<30 < 30-39 < 40-49 < 50+`, and R can
compare:

``` r
ag <- aids$age_group[1:3]
ag
```

    ## [1] 30-39 50+   40-49
    ## Levels: <30 < 30-39 < 40-49 < 50+

``` r
ag[1] < ag[3]
```

    ## [1] TRUE

### 3.4 Ordering by frequency: `fct_infreq()` and `fct_rev()`

``` r
levels(fct_infreq(aids$T.categ))
```

    ## [1] "hs"     "blood"  "hsid"   "other"  "id"     "haem"   "het"    "mother"

``` r
levels(fct_rev(fct_infreq(aids$T.categ)))
```

    ## [1] "mother" "het"    "haem"   "id"     "other"  "hsid"   "blood"  "hs"

`fct_infreq()` orders levels from the **most to the least common** (`hs`
first, `mother` last); `fct_rev()` reverses any order. For a bar chart
you usually want the most common bar first:

``` r
aids |>
  ggplot(aes(x = fct_infreq(T.categ))) +
  geom_bar(fill = "steelblue") +
  labs(x = "Transmission category", y = "Patients")
```

![](L38-factors-and-categories-with-forcats_files/figure-gfm/bar-infreq-1.png)<!-- -->

### 3.5 Ordering by another variable: `fct_reorder()`

We saw `fct_reorder()` in Lesson 33. Here we order the categories by the
**median age** of their patients:

``` r
aids |>
  group_by(T.categ) |>
  summarise(n = n(), median_age = median(age), .groups = "drop") |>
  arrange(median_age)
```

    ## # A tibble: 8 × 3
    ##   T.categ     n median_age
    ##   <fct>   <int>      <dbl>
    ## 1 mother      7        3  
    ## 2 haem       46       29  
    ## 3 hsid       72       30  
    ## 4 id         48       30  
    ## 5 hs       2465       37  
    ## 6 het        41       37  
    ## 7 other      70       39  
    ## 8 blood      94       46.5

``` r
aids |>
  ggplot(aes(x = age, y = fct_reorder(T.categ, age, .fun = median))) +
  geom_boxplot(fill = "steelblue", alpha = 0.6) +
  labs(x = "Age at diagnosis (years)", y = "Transmission category")
```

![](L38-factors-and-categories-with-forcats_files/figure-gfm/reorder-plot-1.png)<!-- -->

`fct_reorder(T.categ, age, .fun = median)` sorts the categories by the
median of `age`. Without it the boxes would sit in coding order, and the
pattern would be harder to see: the `mother` group has a median age of
only 3 years, the `haem` group is young (median 29), and the `blood`
group is the oldest (median 46.5). Read the group sizes in the table
beside the picture: `mother` has only 7 patients, so its box describes
seven people.

### 3.6 Choosing the first level: `fct_relevel()`

``` r
levels(fct_relevel(aids$state, "VIC"))
```

    ## [1] "VIC"   "NSW"   "Other" "QLD"

`fct_relevel(x, "VIC")` moves `VIC` to the **front** and leaves the rest
in their order. This is how you choose a reference group (see 3.10).

### 3.7 Renaming levels: `fct_recode()`

``` r
aids <- aids |>
  mutate(state_name = fct_recode(state,
                                 "New South Wales (incl. ACT)" = "NSW",
                                 "Queensland"                 = "QLD",
                                 "Victoria"                   = "VIC"))

count(aids, state_name)
```

    ## # A tibble: 4 × 2
    ##   state_name                      n
    ##   <fct>                       <int>
    ## 1 New South Wales (incl. ACT)  1780
    ## 2 Other                         249
    ## 3 Queensland                    226
    ## 4 Victoria                      588

The pattern is `"new name" = "old name"`. Levels not mentioned (`Other`)
keep their name. For the transmission codes:

``` r
aids <- aids |>
  mutate(transmission = fct_recode(T.categ,
    "Male homosexual/bisexual contact"       = "hs",
    "Male homosexual contact and injecting drug use" = "hsid",
    "Injecting drug use"                     = "id",
    "Heterosexual contact"                   = "het",
    "Haemophilia/coagulation disorder"       = "haem",
    "Blood or tissue recipient"              = "blood",
    "Mother-to-child (infant patients)"      = "mother",
    "Other/unknown"                          = "other"))

levels(aids$transmission)[1:3]
```

    ## [1] "Male homosexual/bisexual contact"              
    ## [2] "Male homosexual contact and injecting drug use"
    ## [3] "Injecting drug use"

**A caution about meaning.** The R help page of `Aids2` lists only the
**codes**. The long labels above follow the coding in the book from
which the data come (Venables and Ripley); before you publish anything,
confirm code meanings in the **original data dictionary**. Renaming a
level changes how it is printed, never what the data really mean.

### 3.8 Merging levels: `fct_collapse()` and `fct_lump_*()`

``` r
aids <- aids |>
  mutate(route = fct_collapse(T.categ,
    "Sexual contact"       = c("hs", "het"),
    "Injecting drug use"   = c("id", "hsid"),
    "Blood-related"        = c("haem", "blood"),
    "Mother or other"      = c("mother", "other")))

count(aids, route)
```

    ## # A tibble: 4 × 2
    ##   route                  n
    ##   <fct>              <int>
    ## 1 Sexual contact      2506
    ## 2 Injecting drug use   120
    ## 3 Blood-related        140
    ## 4 Mother or other       77

`fct_collapse(x, "new group" = c("old1", "old2"))` merges several levels
into one. Eight levels become four groups of useful size (2506, 120, 140
and 77 patients). Merging is a **decision about the science**, not only
about code: write down why `hsid` is placed with injecting drug use.

When you just want the big groups and a bucket for the small ones, use
the lump functions:

``` r
count(mutate(aids, g = fct_lump_n(T.categ, n = 2)), g)
```

    ## # A tibble: 3 × 2
    ##   g         n
    ##   <fct> <int>
    ## 1 hs     2465
    ## 2 blood    94
    ## 3 Other   284

``` r
count(mutate(aids, g = fct_lump_min(T.categ, min = 100)), g)
```

    ## # A tibble: 2 × 2
    ##   g         n
    ##   <fct> <int>
    ## 1 hs     2465
    ## 2 Other   378

`fct_lump_n(x, n = 2)` keeps the **2 most common** levels and lumps the
rest into `"Other"` (284 patients); `fct_lump_min(x, min = 100)` keeps
every level with at least 100 patients (only `hs`, here) and lumps all
the others (378 patients). Lumping hides the small groups, so say in the
text how many patients went into “Other”.

### 3.9 Unused levels: `droplevels()`

``` r
two <- aids |> filter(state %in% c("NSW", "VIC"))

table(two$state)
```

    ## 
    ##   NSW Other   QLD   VIC 
    ##  1780     0     0   588

``` r
nlevels(two$state)
```

    ## [1] 4

``` r
nlevels(droplevels(two$state))
```

    ## [1] 2

After filtering to two states, the factor **still lists all four
levels**; `Other` and `QLD` have 0 patients but remain as allowed
answers. They appear as empty rows in tables and as empty slots in
plots. `droplevels()` removes the unused levels (4 become 2). The
opposite is sometimes wanted: to **keep** empty groups in a count, use
`count(..., .drop = FALSE)`.

### 3.10 Missing categories: make `NA` visible

``` r
x <- factor(c("a", NA, "b", NA))

table(x)
```

    ## x
    ## a b 
    ## 1 1

``` r
table(fct_na_value_to_level(x, level = "Missing"))
```

    ## 
    ##       a       b Missing 
    ##       1       1       2

`table()` silently leaves `NA` out. `fct_na_value_to_level()` turns `NA`
into a **real level** named “Missing”, so that it appears in counts and
plots. In real surveys the size of the “Missing” group is itself a
finding. (This function needs a recent forcats, version 1.0 or higher.)

### 3.11 Reference levels in models

When a model compares groups, it compares every group with the **first
level**. Look at the mean birth weight by race, and the model’s output:

``` r
tapply(bwt$bwt, bwt$race, mean) |> round(1)
```

    ##  White  Black  Other 
    ## 3102.7 2719.7 2805.3

``` r
round(coef(lm(bwt ~ race, data = bwt)), 1)
```

    ## (Intercept)   raceBlack   raceOther 
    ##      3102.7      -383.0      -297.4

The line starting `(Intercept)` is the mean of the **first level**
(White, 3102.7 g). `raceBlack` is the **difference** from White (2719.7
− 3102.7 = −383.0) and `raceOther` the difference of Other (2805.3 −
3102.7 = −297.4). Change the reference to `Other` and the same data give
different-looking numbers:

``` r
round(coef(lm(bwt ~ fct_relevel(race, "Other"), data = bwt)), 1)
```

    ##                     (Intercept) fct_relevel(race, "Other")White 
    ##                          2805.3                           297.4 
    ## fct_relevel(race, "Other")Black 
    ##                           -85.6

The intercept is now 2805.3 g (the mean of Other); White is +297.4 and
Black is −85.6 (2719.7 − 2805.3). The model is the same; only the
question changed from “different from White?” to “different from
Other?”. **The first level is the question you are asking.** Choose it
on purpose: usually the largest group or the clinically meaningful
control group.

### 3.12 A factor refuses invented levels

``` r
f <- factor(c("a", "b"))
f[3] <- "c"
```

    ## Warning in `[<-.factor`(`*tmp*`, 3, value = "c"): invalid factor level, NA
    ## generated

``` r
f
```

    ## [1] a    b    <NA>
    ## Levels: a b

R refuses to add `"c"` because it is not a level and writes `NA`, with
the warning `invalid factor level, NA generated`. To add a new category,
add the level first: `levels(f) <- c(levels(f), "c")`, or create the
factor with all levels you need.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| Numbers from a factor are wrong (1, 2, 3) | You converted the **codes** | `as.numeric(as.character(x))` |
| `invalid factor level, NA generated` | The value is not an allowed level | Add the level, or fix the spelling |
| Bars or boxes in alphabetical order | Default level order | `fct_infreq()`, `fct_reorder()` or `fct_relevel()` |
| Empty categories in tables or plots | Unused levels after filtering | `droplevels()` |
| `NA` missing from a table | `table()` hides `NA` | `table(x, useNA = "ifany")` or `fct_na_value_to_level()` |
| A model compares with the “wrong” group | Reference is the first level | `fct_relevel()` before modelling |
| `fct_recode` leaves a level unchanged | The old name was misspelt | Compare with `levels()` (case matters) |
| `Unknown levels in f: ...` warning | You named a level that does not exist | Check `levels()` |
| `fct_na_value_to_level` not found | Old forcats | `install.packages("forcats")` |

------------------------------------------------------------------------

## 5. Practice

1.  In `bwt`, make `smoke` and `race` into ordered tables: count babies
    by `race` with the **largest** group first.
2.  Rename the levels of `sex` in `aids` to “Female” and “Male”, and
    count them.
3.  Merge `state` into two groups, **“NSW”** and **“Rest of Australia”**
    (QLD, VIC and Other), and count patients in each.
4.  Make a bar chart of `age_group` with the bars in the natural age
    order (they already are) and **fill** each bar by `route`, using
    `position = "fill"` to compare shares.

<details>

<summary>

Show answers
</summary>

``` r
# 1
bwt |> count(fct_infreq(race))
```

    ## # A tibble: 3 × 2
    ##   `fct_infreq(race)`     n
    ##   <fct>              <int>
    ## 1 White                 96
    ## 2 Other                 67
    ## 3 Black                 26

``` r
# 2
aids |>
  mutate(sex = fct_recode(sex, "Female" = "F", "Male" = "M")) |>
  count(sex)
```

    ## # A tibble: 2 × 2
    ##   sex        n
    ##   <fct>  <int>
    ## 1 Female    89
    ## 2 Male    2754

``` r
# 3
aids |>
  mutate(region = fct_collapse(state,
                               "NSW" = "NSW",
                               "Rest of Australia" = c("QLD", "VIC", "Other"))) |>
  count(region)
```

    ## # A tibble: 2 × 2
    ##   region                n
    ##   <fct>             <int>
    ## 1 NSW                1780
    ## 2 Rest of Australia  1063

``` r
# 4
ggplot(aids, aes(x = age_group, fill = route)) +
  geom_bar(position = "fill") +
  labs(x = "Age at diagnosis", y = "Share of patients", fill = NULL)
```

![](L38-factors-and-categories-with-forcats_files/figure-gfm/answers-1.png)<!-- -->

</details>

------------------------------------------------------------------------

## 6. Recap

- A factor stores **codes** and prints **levels**; the level order
  decides table order, plot order and the reference group in a model.
- Never convert a factor to numbers directly: use
  `as.numeric(as.character(x))`.
- `factor(x, levels, labels)` builds factors; `ordered_result = TRUE`
  (or `ordered()`) when the order means something.
- `fct_infreq()`, `fct_reorder()`, `fct_relevel()`, `fct_rev()` change
  the order; `fct_recode()` renames; `fct_collapse()` and `fct_lump_*()`
  merge; `droplevels()` removes unused levels; `fct_na_value_to_level()`
  shows missing values.
- Renaming and merging are decisions about meaning: record the reason
  and check the data dictionary.

## 7. What comes next

That completes **Module 9**. You can now read text, dates and categories
and clean each one. In **Lesson 39**, the last lesson of Level 2, we put
**everything** together in one capstone project: import a file, clean
names, text, dates and factors, reshape and join, summarise, plot and
export, as one reproducible script.

**My own idea for you:** list every categorical variable in the dataset
you use most, and for each write one line: the levels, the reference
group, the reason for that reference, and which levels are small enough
to merge. That one table prevents a surprising share of the mistakes
made in reports.
