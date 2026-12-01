Lesson 23: Meet the Tidyverse, Tibbles and the Pipe
================
Dr. Sandeep Kumar Singh

> **The real question for today:** *Among the mothers in the Baystate
> study who were under 20 and smoked, what was the average birth weight
> of their babies?* With the tools of Level 1 this takes a long,
> bracket-filled line that is hard to read and easy to get wrong. The
> **tidyverse** lets us write the same thing as a short story that reads
> from left to right.

------------------------------------------------------------------------

## 1. Why this lesson matters

So far we worked with **base R**: the functions that come with R itself.
It is powerful, but real data cleaning in base R often means nested
brackets that must be read from the inside out. The tidyverse is a
family of packages built by one team to share one style: *every step is
a clearly named verb, and steps are chained together like a recipe.*
Most modern R code you will meet in papers, blogs and job tasks is
written this way, so reading it fluently is a core skill.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 What the tidyverse is

The **tidyverse** is a collection of packages installed and loaded
together:

| Package | Job (one line) |
|----|----|
| `tibble` | a modern kind of data frame |
| `readr` | reading and writing text files such as CSV |
| `dplyr` | the verbs for changing and summarising tables (Lessons 24 to 26) |
| `tidyr` | reshaping tables (Module 7) |
| `stringr`, `forcats`, `lubridate` | text, factors and dates |
| `ggplot2` | plotting (Module 8) |
| `purrr` | repeating work with functions |

You load them all with one line, `library(tidyverse)`.

### 2.2 Tibbles: a tidier data frame

A **tibble** is a data frame with better manners. It prints only the
first rows that fit your screen, shows the **type** of every column, and
refuses to guess when you mistype a name. Everything you learned about
data frames (Lessons 14 and 15) still works.

### 2.3 The pipe: “and then”

Think of a lab report: *take the samples, and then keep the smokers, and
then average the weights.* The **pipe** `|>` is the words “and then”. It
takes the result on its left and hands it to the function on its right
as the **first argument**. Instead of writing `f(g(h(x)))`, which we
must read from the inside out, we write `x |> h() |> g() |> f()`, which
reads in the order things happen.

------------------------------------------------------------------------

## 3. The code, line by line

### 3.1 Loading the tidyverse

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

**What it does:** attaches the core packages in one go. The message
lists the packages and then two **conflicts**, such as `dplyr::filter()`
masking `stats::filter()`. A conflict means two packages have a function
with the same name; the one loaded last wins, and R tells you so. It is
information, not an error.

If R says `there is no package called 'tidyverse'`, install it once with
`install.packages("tidyverse")` (Lesson 5), then run `library()` again.

### 3.2 A warning about MASS

Our datasets come from the **MASS** package. MASS has its own function
called `select()`, which would hide the dplyr `select()` we need in the
next lesson. To stay safe, **do not** attach MASS with `library(MASS)`
in tidyverse work. Instead, reach into a package with `::`:

``` r
MASS::birthwt |> head(3)
```

    ##    low age lwt race smoke ptl ht ui ftv  bwt
    ## 85   0  19 182    2     0   0  0  1   0 2523
    ## 86   0  33 155    3     0   0  0  0   3 2551
    ## 87   0  20 105    1     1   0  0  0   1 2557

`MASS::birthwt` means *“the object called `birthwt` inside the package
`MASS`”*. It uses the data without loading the rest of MASS.

### 3.3 From data frame to tibble

``` r
births <- as_tibble(MASS::birthwt)
births
```

    ## # A tibble: 189 × 10
    ##      low   age   lwt  race smoke   ptl    ht    ui   ftv   bwt
    ##    <int> <int> <int> <int> <int> <int> <int> <int> <int> <int>
    ##  1     0    19   182     2     0     0     0     1     0  2523
    ##  2     0    33   155     3     0     0     0     0     3  2551
    ##  3     0    20   105     1     1     0     0     0     1  2557
    ##  4     0    21   108     1     1     0     0     1     2  2594
    ##  5     0    18   107     1     1     0     0     1     0  2600
    ##  6     0    21   124     3     0     0     0     0     0  2622
    ##  7     0    22   118     1     0     0     0     0     1  2637
    ##  8     0    17   103     3     0     0     0     0     1  2637
    ##  9     0    29   123     1     1     0     0     0     1  2663
    ## 10     0    26   113     1     1     0     0     0     0  2665
    ## # ℹ 179 more rows

**What each part does**

- `as_tibble()` converts a data frame into a tibble.
- Printing `births` shows `# A tibble: 189 x 10`: **189 rows and 10
  columns**.
- Under each column name R shows its type: `<int>` is a whole number,
  `<dbl>` a decimal number (the “double” of Lesson 6), `<chr>` text and
  `<fct>` a factor.
- Only the first 10 rows are printed, and a note at the bottom says how
  many were hidden, so a large table never floods your console.

The Pima data work the same way:

``` r
pima <- as_tibble(MASS::Pima.tr2)
pima
```

    ## # A tibble: 300 × 8
    ##    npreg   glu    bp  skin   bmi   ped   age type 
    ##    <int> <int> <int> <int> <dbl> <dbl> <int> <fct>
    ##  1     5    86    68    28  30.2 0.364    24 No   
    ##  2     7   195    70    33  25.1 0.163    55 Yes  
    ##  3     5    77    82    41  35.8 0.156    35 No   
    ##  4     0   165    76    43  47.9 0.259    26 No   
    ##  5     0   107    60    25  26.4 0.133    23 No   
    ##  6     5    97    76    27  35.6 0.378    52 Yes  
    ##  7     3    83    58    31  34.3 0.336    25 No   
    ##  8     1   193    50    16  25.9 0.655    24 No   
    ##  9     3   142    80    15  32.4 0.2      63 No   
    ## 10     2   128    78    37  43.3 1.22     31 Yes  
    ## # ℹ 290 more rows

**How to read it:** all columns are numbers except `type`, a factor that
holds the diabetes status (No or Yes).

### 3.4 Seeing everything at once: `glimpse()`

``` r
glimpse(births)
```

    ## Rows: 189
    ## Columns: 10
    ## $ low   <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0…
    ## $ age   <int> 19, 33, 20, 21, 18, 21, 22, 17, 29, 26, 19, 19, 22, 30, 18, 18, …
    ## $ lwt   <int> 182, 155, 105, 108, 107, 124, 118, 103, 123, 113, 95, 150, 95, 1…
    ## $ race  <int> 2, 3, 1, 1, 1, 3, 1, 3, 1, 1, 3, 3, 3, 3, 1, 1, 2, 1, 3, 1, 3, 1…
    ## $ smoke <int> 0, 0, 1, 1, 1, 0, 0, 0, 1, 1, 0, 0, 0, 0, 1, 1, 0, 1, 0, 1, 0, 0…
    ## $ ptl   <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0…
    ## $ ht    <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0…
    ## $ ui    <int> 1, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 1…
    ## $ ftv   <int> 0, 3, 1, 2, 0, 0, 1, 1, 1, 0, 0, 1, 0, 2, 0, 0, 0, 3, 0, 1, 2, 3…
    ## $ bwt   <int> 2523, 2551, 2557, 2594, 2600, 2622, 2637, 2637, 2663, 2665, 2722…

`glimpse()` turns the table on its side: **one line per column**, with
the type and the first values. It is the quickest way to see what a new
dataset contains, a good first command for any data you receive.

### 3.5 Building a small tibble by hand: `tribble()`

``` r
snow <- tribble(
  ~district,              ~houses, ~deaths,
  "Southwark & Vauxhall",   40046,    1263,
  "Lambeth",                26107,      98,
  "Rest of London",        256423,    1422
)
snow
```

    ## # A tibble: 3 × 3
    ##   district             houses deaths
    ##   <chr>                 <dbl>  <dbl>
    ## 1 Southwark & Vauxhall  40046   1263
    ## 2 Lambeth               26107     98
    ## 3 Rest of London       256423   1422

`tribble()` lets you type a small table the way it looks on paper: the
first row, starting with `~`, gives the column names, and each row after
it is one record. This is Snow’s 1854 table in a form we can use in the
next lessons.

### 3.6 Why tibbles are safer

``` r
births$ag          # a typo: base data frames guess, tibbles do not
```

    ## Warning: Unknown or uninitialised column: `ag`.

    ## NULL

``` r
head(MASS::birthwt$ag)   # the old data frame quietly completes it to 'age'
```

    ## [1] 19 33 20 21 18 21

A tibble warns you with `Unknown or uninitialised column: 'ag'` and
returns `NULL`, whereas the old data frame silently guessed `age`.
Silent guessing is exactly how wrong columns slip into an analysis.

### 3.7 The pipe in action

First, a very short chain with base functions only:

``` r
births$bwt |> mean() |> round(1)
```

    ## [1] 2944.6

**Read it aloud:** *“take the birth weights, and then take the mean, and
then round to 1 decimal.”* The result of each step becomes the **first
argument** of the next function. `mean()` receives `births$bwt` without
us writing it, and `round(1)` receives the mean as its first argument
and 1 as its second.

The same calculation without the pipe needs the inside-out reading:

``` r
round(mean(births$bwt), 1)
```

    ## [1] 2944.6

Same answer. With two steps the difference is small. With six steps the
pipe wins easily.

### 3.8 The opening question, as a pipeline

``` r
births |>
  filter(age < 20, smoke == 1) |>
  summarise(mothers = n(), mean_bwt = mean(bwt))
```

    ## # A tibble: 1 × 2
    ##   mothers mean_bwt
    ##     <int>    <dbl>
    ## 1      23    3000.

**What each line does (the verbs get a full lesson of their own next):**

- `births |>` starts with the table and passes it on. The pipe sits at
  the **end of a line**, so R knows the sentence continues.
- `filter(age < 20, smoke == 1)` keeps only the rows where the mother is
  under 20 **and** a smoker. A comma between conditions means *and*.
- `summarise(...)` collapses the remaining rows to one row. `n()` counts
  the rows, and `mean(bwt)` averages their birth weights.

**How to read the output:** there are 23 such mothers, and their babies
weighed on average about 3,000 g. That is close to the whole study’s
mean of 2,945 g, so this small group does **not** stand out on its own.
With only 23 mothers one average is a weak basis for any conclusion, a
good reminder to print the group size (`n()`) beside every mean.

### 3.9 Two pipes: `|>` and `%>%`

You will see another pipe, `%>%`, in older code and many tutorials.

``` r
births %>% filter(age < 20, smoke == 1) %>% nrow()
```

    ## [1] 23

``` r
births |>  filter(age < 20, smoke == 1) |>  nrow()
```

    ## [1] 23

`%>%` comes from the `magrittr` package and `|>` is built into R itself
(since version 4.1). For everything in this course they behave the same.
We use `|>` because it needs no package. If you meet `%>%` in someone
else’s code, read it as “and then”.

### 3.10 Reading and writing files the tidy way: `readr`

In Lesson 17 we used `write.csv()` and `read.csv()`. The tidyverse
versions are `write_csv()` and `read_csv()`.

``` r
path <- file.path(tempdir(), "births.csv")      # a temporary file for the demo
write_csv(births, path)                         # save the tibble as a CSV

births_again <- read_csv(path)
```

    ## Rows: 189 Columns: 10
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (10): low, age, lwt, race, smoke, ptl, ht, ui, ftv, bwt
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

**What `read_csv()` tells you:** it prints a message with the number of
rows and columns, the **delimiter** (the character separating the
values, a comma) and how it **guessed each column’s type**: here all ten
columns were read as `dbl` (decimal numbers). Always read this message.
If a column you expected to be numeric comes back as `chr`, something in
the file is not a number.

``` r
all.equal(births$bwt, births_again$bwt)
```

    ## [1] TRUE

`all.equal()` compares two things and says `TRUE` if they are the same
apart from tiny rounding. Our file survived the round trip.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `there is no package called 'tidyverse'` | Not installed on this computer | `install.packages("tidyverse")`, then `library(tidyverse)` |
| `could not find function "filter"` or `"%>%"` | You forgot `library(tidyverse)` in this session | Run the `library()` line at the top of the script |
| Nothing happens after a line ending in `|>` | The pipe is waiting for the next step | Finish the chain, or delete the trailing `|>` |
| `Error: unexpected '|>'` at the *start* of a line | The pipe was put at the beginning of the line | The pipe must be at the **end** of the previous line |
| `select()` gives a strange MASS error after `library(MASS)` | MASS masks the dplyr function | Do not attach MASS; use `MASS::dataset`, or call `dplyr::select()` |

------------------------------------------------------------------------

## 5. Practice

1.  Convert `MASS::Pima.tr2` to a tibble called `pima`. How many rows
    and columns does it have, and what type is `type`?
2.  Use `glimpse()` on `pima`. Which column is stored as a decimal
    number with the smallest values?
3.  Rewrite `round(sd(births$bwt), 1)` as a pipeline.
4.  Using the pipe, `filter` and `nrow()`, count the mothers in `births`
    with a history of hypertension (`ht == 1`).

<details>

<summary>

Show answers
</summary>

``` r
# 1
pima <- as_tibble(MASS::Pima.tr2)
dim(pima)                  # 300 rows, 8 columns
```

    ## [1] 300   8

``` r
class(pima$type)           # a factor
```

    ## [1] "factor"

``` r
# 2
glimpse(pima)              # ped (diabetes pedigree) has the smallest values
```

    ## Rows: 300
    ## Columns: 8
    ## $ npreg <int> 5, 7, 5, 0, 0, 5, 3, 1, 3, 2, 0, 9, 1, 12, 1, 4, 1, 11, 1, 0, 2,…
    ## $ glu   <int> 86, 195, 77, 165, 107, 97, 83, 193, 142, 128, 137, 154, 189, 92,…
    ## $ bp    <int> 68, 70, 82, 76, 60, 76, 58, 50, 80, 78, 40, 78, 60, 62, 66, 76, …
    ## $ skin  <int> 28, 33, 41, 43, 25, 27, 31, 16, 15, 37, 35, 30, 23, 7, 52, 15, 8…
    ## $ bmi   <dbl> 30.2, 25.1, 35.8, 47.9, 26.4, 35.6, 34.3, 25.9, 32.4, 43.3, 43.1…
    ## $ ped   <dbl> 0.364, 0.163, 0.156, 0.259, 0.133, 0.378, 0.336, 0.655, 0.200, 1…
    ## $ age   <int> 24, 55, 35, 26, 23, 52, 25, 24, 63, 31, 33, 45, 59, 44, 29, 21, …
    ## $ type  <fct> No, Yes, No, No, No, Yes, No, No, No, Yes, Yes, No, Yes, Yes, No…

``` r
# 3
births$bwt |> sd() |> round(1)
```

    ## [1] 729.2

``` r
# 4
births |> filter(ht == 1) |> nrow()
```

    ## [1] 12

</details>

------------------------------------------------------------------------

## 6. Recap

- The tidyverse is one family of packages with one style; load it with
  `library(tidyverse)`.
- A **tibble** is a safer, tidier data frame: it prints compactly, shows
  column types and never guesses a column name.
- The **pipe** `|>` means “and then”: it hands the left result to the
  right function as its first argument.
- `glimpse()` gives the fastest overview of a new table; `read_csv()`
  reports how it guessed every column.
- Do not attach MASS in tidyverse scripts; use `MASS::name`.

## 7. What comes next

In **Lesson 24** we learn the first three dplyr verbs, **select**
(choose columns), **filter** (choose rows) and **arrange** (sort), by
answering real questions about the Baystate mothers and the Pima women.

**My own idea for you:** take a sentence you often say about your own
data, for example “among women over 40, the average BMI”, and write it
out as “take the table, and then keep …, and then …”. That sentence
**is** the pipeline. Learning to say the steps in plain words first
makes the code almost write itself.
