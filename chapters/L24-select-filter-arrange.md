Lesson 24: Choosing Columns, Rows and Order with select, filter and
arrange
================
Dr. Sandeep Kumar Singh

> **The real question for today:** A clinic reviewing the Pima women
> wants a short, readable list: *women who have diabetes and a BMI of 40
> or more, showing only their glucose, BMI and age, with the highest
> glucose first.* Three simple moves answer it: pick the **columns** we
> need, pick the **rows** we need, and put them in the right **order**.

------------------------------------------------------------------------

## 1. Why this lesson matters

Most data work starts with *looking at a part of the table*. Real tables
are wide (many columns) and long (many rows), and a person can only
think about a small piece at a time. The three verbs in this lesson are
the ones you will use in almost every analysis you ever write:

- `select()` chooses **columns**,
- `filter()` chooses **rows**,
- `arrange()` chooses the **order** of rows.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 The spreadsheet picture

Imagine the table on a spreadsheet. `select()` **hides the columns** you
do not need. `filter()` **hides the rows** that fail a test. `arrange()`
is the *Sort* button. Each verb takes a table in and gives a table back,
so they chain together with the pipe from Lesson 23.

### 2.2 The original never changes

An important safety property: none of these verbs change the table you
started with. They produce a **new** table. If you want to keep it, you
store it with `<-`; if you do not, R just prints it and moves on. This
is why exploring with dplyr is safe: you cannot damage your raw data by
looking.

### 2.3 Names without quotes

Inside dplyr verbs you write column names **bare**, like `glu`, not
`"glu"` or `pima$glu`. dplyr knows that you are talking about the
columns of the table on the left of the pipe. It is one of the reasons
the code reads so cleanly.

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
births <- as_tibble(MASS::birthwt)    # 189 Baystate births
pima   <- as_tibble(MASS::Pima.tr2)   # 300 Pima women
```

`MASS::` reaches the data without attaching MASS (Lesson 23), so
`select()` stays the dplyr one.

### 3.2 `select()`: choosing columns

``` r
pima |> select(glu, bmi, age, type)
```

    ## # A tibble: 300 × 4
    ##      glu   bmi   age type 
    ##    <int> <dbl> <int> <fct>
    ##  1    86  30.2    24 No   
    ##  2   195  25.1    55 Yes  
    ##  3    77  35.8    35 No   
    ##  4   165  47.9    26 No   
    ##  5   107  26.4    23 No   
    ##  6    97  35.6    52 Yes  
    ##  7    83  34.3    25 No   
    ##  8   193  25.9    24 No   
    ##  9   142  32.4    63 No   
    ## 10   128  43.3    31 Yes  
    ## # ℹ 290 more rows

**What it does:** keeps only the four named columns, in the order we
wrote them. Everything else is hidden. The output is still a tibble of
300 rows.

Other ways to say which columns:

``` r
pima |> select(glu:bmi) |> names()          # a range: from glu to bmi
```

    ## [1] "glu"  "bp"   "skin" "bmi"

``` r
pima |> select(-ped, -npreg) |> names()     # a minus sign drops columns
```

    ## [1] "glu"  "bp"   "skin" "bmi"  "age"  "type"

``` r
pima |> select(starts_with("b")) |> names() # names beginning with "b"
```

    ## [1] "bp"  "bmi"

``` r
pima |> select(where(is.numeric)) |> ncol() # all numeric columns, counted
```

    ## [1] 7

- `glu:bmi` means *every column from `glu` to `bmi`* in the order they
  appear in the table (here `glu`, `bp`, `skin`, `bmi`).
- A minus sign in front of a name **removes** it and keeps the rest.
- `starts_with()`, `ends_with()` and `contains()` pick columns by part
  of their name, very useful when a dataset has hundreds of columns such
  as `lab_glucose`, `lab_ldl`.
- `where(is.numeric)` picks columns by their **type**. It is the Lesson
  22 trick (`sapply(pima, is.numeric)`) in one word. It finds 7 numeric
  columns; `type` is a factor.

### 3.3 `rename()`: clearer column names

``` r
pima |>
  rename(glucose = glu, blood_pressure = bp) |>
  select(glucose, blood_pressure) |>
  head(3)
```

    ## # A tibble: 3 × 2
    ##   glucose blood_pressure
    ##     <int>          <int>
    ## 1      86             68
    ## 2     195             70
    ## 3      77             82

`rename(new_name = old_name)` changes names, new on the **left**. A
helpful way to remember: it works like `column = value` when you create
a column. The table keeps all its other columns unchanged.

### 3.4 `filter()`: choosing rows

``` r
pima |> filter(type == "Yes")
```

    ## # A tibble: 106 × 8
    ##    npreg   glu    bp  skin   bmi   ped   age type 
    ##    <int> <int> <int> <int> <dbl> <dbl> <int> <fct>
    ##  1     7   195    70    33  25.1 0.163    55 Yes  
    ##  2     5    97    76    27  35.6 0.378    52 Yes  
    ##  3     2   128    78    37  43.3 1.22     31 Yes  
    ##  4     0   137    40    35  43.1 2.29     33 Yes  
    ##  5     1   189    60    23  30.1 0.398    59 Yes  
    ##  6    12    92    62     7  27.6 0.926    44 Yes  
    ##  7    11   143    94    33  36.6 0.254    51 Yes  
    ##  8     1   149    68    29  29.3 0.349    42 Yes  
    ##  9     9   164    84    21  30.8 0.831    32 Yes  
    ## 10     0   140    65    26  42.6 0.431    24 Yes  
    ## # ℹ 96 more rows

**What it does:** keeps only the rows where the test is TRUE: 106 women
with diabetes. The test uses the logical operators of Lesson 8. Remember
`==` (is equal to) and not `=`.

Several conditions:

``` r
pima |> filter(type == "Yes", bmi >= 40)            # a comma means AND
```

    ## # A tibble: 18 × 8
    ##    npreg   glu    bp  skin   bmi   ped   age type 
    ##    <int> <int> <int> <int> <dbl> <dbl> <int> <fct>
    ##  1     2   128    78    37  43.3 1.22     31 Yes  
    ##  2     0   137    40    35  43.1 2.29     33 Yes  
    ##  3     0   140    65    26  42.6 0.431    24 Yes  
    ##  4     1   199    76    43  42.9 1.39     22 Yes  
    ##  5     1   144    82    46  46.1 0.335    46 Yes  
    ##  6    12   151    70    40  41.8 0.742    38 Yes  
    ##  7     0   198    66    32  41.3 0.502    28 Yes  
    ##  8     0   151    90    46  42.1 0.371    21 Yes  
    ##  9     1   128    48    45  40.5 0.613    24 Yes  
    ## 10     1   180    NA    NA  43.3 0.282    41 Yes  
    ## 11     4   171    72    NA  43.6 0.479    26 Yes  
    ## 12     0   131    NA    NA  43.2 0.27     26 Yes  
    ## 13     5   115    98    NA  52.9 0.209    28 Yes  
    ## 14     4   142    86    NA  44   0.645    22 Yes  
    ## 15     2   118    80    NA  42.9 0.693    21 Yes  
    ## 16     4   156    75    NA  48.3 0.238    32 Yes  
    ## 17    13   158   114    NA  42.3 0.257    44 Yes  
    ## 18     0   141    NA    NA  42.4 0.205    29 Yes

``` r
pima |> filter(type == "Yes" | age >= 60)           # | means OR
```

    ## # A tibble: 113 × 8
    ##    npreg   glu    bp  skin   bmi   ped   age type 
    ##    <int> <int> <int> <int> <dbl> <dbl> <int> <fct>
    ##  1     7   195    70    33  25.1 0.163    55 Yes  
    ##  2     5    97    76    27  35.6 0.378    52 Yes  
    ##  3     3   142    80    15  32.4 0.2      63 No   
    ##  4     2   128    78    37  43.3 1.22     31 Yes  
    ##  5     0   137    40    35  43.1 2.29     33 Yes  
    ##  6     1   189    60    23  30.1 0.398    59 Yes  
    ##  7    12    92    62     7  27.6 0.926    44 Yes  
    ##  8    11   143    94    33  36.6 0.254    51 Yes  
    ##  9     1   149    68    29  29.3 0.349    42 Yes  
    ## 10     9   164    84    21  30.8 0.831    32 Yes  
    ## # ℹ 103 more rows

``` r
pima |> filter(age %in% c(21, 22, 23)) |> nrow()    # one of several values
```

    ## [1] 65

``` r
pima |> filter(between(age, 30, 39)) |> nrow()      # a range, ends included
```

    ## [1] 67

**How to read the output:** 18 women have diabetes *and* a BMI of 40 or
more. The OR filter returns more rows than either condition alone.
`%in%` asks *is the value in this list?* and `between(x, 30, 39)` is a
tidier way of writing `x >= 30 & x <= 39`.

### 3.5 Filtering and missing values

``` r
pima |> filter(bmi >= 40) |> nrow()          # rows with BMI >= 40
```

    ## [1] 34

``` r
pima |> filter(is.na(bmi)) |> nrow()         # the missing ones
```

    ## [1] 3

A very important rule: **`filter()` drops rows where the test is `NA`**,
silently. The 3 women with no BMI are not “BMI under 40” and not “BMI 40
or more”; they simply vanish from the answer. To see them, filter for
`is.na(bmi)` as above.

To remove every row that has any missing value in the columns we use, we
have a ready-made helper:

``` r
pima |> drop_na(bp, skin, bmi) |> nrow()     # keep only complete rows
```

    ## [1] 200

200 of the 300 women have all three measurements. This matches the 200
women with no missing values found with `apply()` in Lesson 22, a nice
cross-check.

### 3.6 `arrange()`: sorting

``` r
pima |> arrange(glu) |> select(glu, type) |> head(3)          # smallest first
```

    ## # A tibble: 3 × 2
    ##     glu type 
    ##   <int> <fct>
    ## 1    56 No   
    ## 2    57 No   
    ## 3    61 No

``` r
pima |> arrange(desc(glu)) |> select(glu, type) |> head(3)    # largest first
```

    ## # A tibble: 3 × 2
    ##     glu type 
    ##   <int> <fct>
    ## 1   199 Yes  
    ## 2   198 Yes  
    ## 3   197 Yes

- `arrange(glu)` sorts from smallest to largest.
- `desc()` means *descending*: largest first.
- Several columns work as tie-breakers: `arrange(type, desc(glu))` sorts
  by `type` first, then by glucose within each type.
- Missing values always go **last**, whichever direction you sort.

**How to read the output:** the largest glucose values are all in women
with diabetes, as expected.

### 3.7 Taking the top rows: `slice_max()` and `slice_head()`

``` r
pima |> slice_max(glu, n = 3) |> select(glu, type, age)
```

    ## # A tibble: 4 × 3
    ##     glu type    age
    ##   <int> <fct> <int>
    ## 1   199 Yes      22
    ## 2   198 Yes      28
    ## 3   197 Yes      62
    ## 4   197 Yes      39

``` r
pima |> slice_head(n = 3) |> select(glu, type, age)
```

    ## # A tibble: 3 × 3
    ##     glu type    age
    ##   <int> <fct> <int>
    ## 1    86 No       24
    ## 2   195 Yes      55
    ## 3    77 No       35

`slice_max(glu, n = 3)` keeps the 3 rows with the **highest** glucose
(ties are kept, so you may get a few more). `slice_head(n = 3)` is the
tidyverse version of `head(3)`.

### 3.8 The opening question: all three verbs together

``` r
high_risk <- pima |>
  filter(type == "Yes", bmi >= 40) |>      # rows: diabetes and BMI of 40 or more
  select(glu, bmi, age) |>                 # columns: just the three we need
  arrange(desc(glu))                       # order: highest glucose first

high_risk
```

    ## # A tibble: 18 × 3
    ##      glu   bmi   age
    ##    <int> <dbl> <int>
    ##  1   199  42.9    22
    ##  2   198  41.3    28
    ##  3   180  43.3    41
    ##  4   171  43.6    26
    ##  5   158  42.3    44
    ##  6   156  48.3    32
    ##  7   151  41.8    38
    ##  8   151  42.1    21
    ##  9   144  46.1    46
    ## 10   142  44      22
    ## 11   141  42.4    29
    ## 12   140  42.6    24
    ## 13   137  43.1    33
    ## 14   131  43.2    26
    ## 15   128  43.3    31
    ## 16   128  40.5    24
    ## 17   118  42.9    21
    ## 18   115  52.9    28

**Read it aloud:** *“Take the Pima table, and then keep women with
diabetes and BMI of 40 or more, and then keep the glucose, BMI and age
columns, and then sort by glucose, highest first.”* Each comment says
what the line does. The final answer is stored in `high_risk`.

``` r
nrow(pima)          # the original is untouched
```

    ## [1] 300

``` r
nrow(high_risk)     # the new, smaller table
```

    ## [1] 18

**How to read the output:** the original still has all 300 rows; the new
table has the 18 women the clinic wants.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `Problem while computing ... Caused by error ... Did you mean to use == ?` | You wrote `=` instead of `==` in `filter()` | Use `==` for “equals” |
| `object 'Yes' not found` | You wrote `type == Yes` without quotes | Text values need quotes: `type == "Yes"` |
| `Can't subset columns that don't exist` | A name in `select()` is misspelled | Check with `names(pima)` |
| The result looks unchanged | You printed the new table but never stored it | Use `new <- old |> ...` |
| A strange `select` error mentioning `MASS` | `library(MASS)` has masked dplyr’s `select()` | Do not attach MASS, or write `dplyr::select()` |
| Fewer rows than expected after `filter()` | Rows with `NA` in the tested column were dropped | Check `is.na()` first |

------------------------------------------------------------------------

## 5. Practice

1.  From `births`, select only `age`, `lwt`, `smoke` and `bwt`.
2.  How many mothers in `births` were aged 15 to 19 (inclusive)?
3.  Show the 5 heaviest babies in `births`, with their `bwt`, `age` and
    `smoke`, heaviest first.
4.  In `pima`, how many women have a missing `skin` value **and** have
    diabetes (`type == "Yes"`)?
5.  Using `pima`, list the 5 oldest women who do **not** have diabetes,
    showing `age`, `bmi` and `glu`.

<details>

<summary>

Show answers
</summary>

``` r
# 1
births |> select(age, lwt, smoke, bwt)
```

    ## # A tibble: 189 × 4
    ##      age   lwt smoke   bwt
    ##    <int> <int> <int> <int>
    ##  1    19   182     0  2523
    ##  2    33   155     0  2551
    ##  3    20   105     1  2557
    ##  4    21   108     1  2594
    ##  5    18   107     1  2600
    ##  6    21   124     0  2622
    ##  7    22   118     0  2637
    ##  8    17   103     0  2637
    ##  9    29   123     1  2663
    ## 10    26   113     1  2665
    ## # ℹ 179 more rows

``` r
# 2
births |> filter(between(age, 15, 19)) |> nrow()
```

    ## [1] 48

``` r
# 3
births |> arrange(desc(bwt)) |> select(bwt, age, smoke) |> head(5)
```

    ## # A tibble: 5 × 3
    ##     bwt   age smoke
    ##   <int> <int> <int>
    ## 1  4990    45     0
    ## 2  4593    24     0
    ## 3  4238    19     1
    ## 4  4174    35     0
    ## 5  4167    31     0

``` r
# 4
pima |> filter(is.na(skin), type == "Yes") |> nrow()
```

    ## [1] 38

``` r
# 5
pima |>
  filter(type == "No") |>
  arrange(desc(age)) |>
  select(age, bmi, glu) |>
  head(5)
```

    ## # A tibble: 5 × 3
    ##     age   bmi   glu
    ##   <int> <dbl> <int>
    ## 1    72  19.6   119
    ## 2    69  NA     136
    ## 3    69  26.8   132
    ## 4    65  33.7   147
    ## 5    63  32.4   142

</details>

------------------------------------------------------------------------

## 6. Recap

- `select()` picks columns (by name, range, minus sign, helpers like
  `starts_with()`, or type with `where()`); `rename(new = old)` renames.
- `filter()` keeps rows where a test is TRUE; a comma means AND, `|`
  means OR, `%in%` and `between()` are tidy shortcuts.
- `filter()` silently drops rows where the test is `NA`: check for
  missing values yourself.
- `arrange()` sorts; `desc()` reverses; `slice_max()` takes the top
  rows.
- These verbs never change the original; store the result with `<-`.

## 7. What comes next

In **Lesson 25** we **create new columns** with `mutate()`, from BMI
classes to age groups, and use `case_when()` for multi-way decisions,
the tidy partner of the `cut()` and `ifelse()` you met in Lesson 19.

**My own idea for you:** whenever you receive a new table, run the same
three-line opening: `glimpse(data)`, then
`data |> select(where(is.numeric)) |> summary()`, then
`data |> filter(if_any(everything(), is.na)) |> nrow()`. In under a
minute you will know its shape, its numbers and how many rows have
holes, before you decide anything else.
