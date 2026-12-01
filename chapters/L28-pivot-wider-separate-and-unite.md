Lesson 28: Wide Tables for Reports, and Splitting and Joining Text
Columns
================
Dr. Sandeep Kumar Singh

<script type="text/javascript" async
    src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.0/es5/tex-mml-chtml.js">
</script>

> **The real question for today:** A report needs a compact table with
> one row per country and **men and women side by side**, plus the ratio
> of female to male TB cases. Our tidy long table has the sexes stacked
> in different rows. How do we turn them into two columns, and what do
> we do when a single column such as `745/19987071` hides two numbers?

------------------------------------------------------------------------

## 1. Why this lesson matters

In Lesson 27 we went from wide to long because **R** likes long tables.
But **people** like wide ones: a table in a paper has one row per
country and one column per group. `pivot_wider()` is the way back. Along
the way, we often meet columns that need to be cut in two
(`separate_wider_delim()`) or glued together (`unite()`). All three are
about making the table’s shape match the question.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 `pivot_wider()`: the reverse of `pivot_longer()`

Imagine a register where every line says *“Delhi, 2012, female,
194,193”* and the next says *“Delhi, 2012, male, 435,396”*.
`pivot_wider()` takes the **sex** words and turns them into **column
headings**, and puts the numbers underneath: one row for Delhi, with a
`f` column and an `m` column.

You must tell it two things:

- `names_from`: which column holds the **new column headings** (here,
  `sex`).
- `values_from`: which column holds the **numbers** to put under them
  (here, `cases`).

### 2.2 Splitting and joining text

Sometimes one column carries two pieces of information glued with a
separator, such as `"745/19987071"`. `separate_wider_delim()` cuts it at
the separator (the **delimiter**) into new columns. The opposite verb,
`unite()`, glues columns together.

------------------------------------------------------------------------

## 3. The code, line by line

### 3.1 Setting up: the tidy WHO table from Lesson 27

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
who_long <- who2 |>
  pivot_longer(cols = !c(country, year),
               names_to = c("diagnosis", "sex", "age"), names_sep = "_",
               values_to = "count", values_drop_na = TRUE)

nrow(who_long)
```

    ## [1] 76046

This is the same reshape as before: 76,046 reported cells.

### 3.2 A first `pivot_wider()`: undoing `table2`

``` r
table2 |> head(4)
```

    ## # A tibble: 4 × 4
    ##   country      year type          count
    ##   <chr>       <dbl> <chr>         <dbl>
    ## 1 Afghanistan  1999 cases           745
    ## 2 Afghanistan  1999 population 19987071
    ## 3 Afghanistan  2000 cases          2666
    ## 4 Afghanistan  2000 population 20595360

``` r
table2 |>
  pivot_wider(names_from = type, values_from = count)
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

**What it does:** `table2` had a column `type` holding the words `cases`
and `population`, and a column `count` holding the numbers.
`names_from = type` turns the two words into **column headings**, and
`values_from = count` fills them with the numbers. The result has 6 rows
and 4 columns, the same tidy layout as `table1`. Notice that we went
from 12 rows to 6: each pair of rows became one.

### 3.3 The opening question: men and women side by side

First reduce to the question: smear-positive (`sp`) cases in 2012 for
four countries, by sex.

``` r
sp_2012 <- who_long |>
  filter(diagnosis == "sp", year == 2012,
         country %in% c("India", "Brazil", "Denmark", "South Africa")) |>
  group_by(country, sex) |>
  summarise(cases = sum(count), .groups = "drop")

sp_2012
```

    ## # A tibble: 8 × 3
    ##   country      sex    cases
    ##   <chr>        <chr>  <dbl>
    ## 1 Brazil       f      12215
    ## 2 Brazil       m      27893
    ## 3 Denmark      f         26
    ## 4 Denmark      m         81
    ## 5 India        f     194193
    ## 6 India        m     435396
    ## 7 South Africa f      52818
    ## 8 South Africa m      67080

This table is tidy: one row per country and sex. Now widen it:

``` r
sp_wide <- sp_2012 |>
  pivot_wider(names_from = sex, values_from = cases)

sp_wide
```

    ## # A tibble: 4 × 3
    ##   country           f      m
    ##   <chr>         <dbl>  <dbl>
    ## 1 Brazil        12215  27893
    ## 2 Denmark          26     81
    ## 3 India        194193 435396
    ## 4 South Africa  52818  67080

**How to read it:** one row per country, with columns `f` (female) and
`m` (male). Now it is easy to compute something across them:

``` r
sp_wide |>
  mutate(female_per_100_male = round(100 * f / m, 1))
```

    ## # A tibble: 4 × 4
    ##   country           f      m female_per_100_male
    ##   <chr>         <dbl>  <dbl>               <dbl>
    ## 1 Brazil        12215  27893                43.8
    ## 2 Denmark          26     81                32.1
    ## 3 India        194193 435396                44.6
    ## 4 South Africa  52818  67080                78.7

**The calculation by hand**, for India:

$$\frac{\text{female cases}}{\text{male cases}} \times 100 = \frac{194{,}193}{435{,}396} \times 100 \approx 44.6$$

For every 100 male smear-positive cases notified in India in 2012 there
were about 45 female cases. In Denmark the figure is about 32 and in
South Africa about 79. The values differ widely, which already says
something about who gets notified and diagnosed.

### 3.4 Cleaner headings: `names_prefix` and `names_glue`

``` r
sp_2012 |>
  pivot_wider(names_from = sex, values_from = cases,
              names_prefix = "cases_")
```

    ## # A tibble: 4 × 3
    ##   country      cases_f cases_m
    ##   <chr>          <dbl>   <dbl>
    ## 1 Brazil         12215   27893
    ## 2 Denmark           26      81
    ## 3 India         194193  435396
    ## 4 South Africa   52818   67080

`names_prefix = "cases_"` adds text before each new heading, giving
`cases_f` and `cases_m`. This keeps headings self-explanatory when the
table later joins others.

### 3.5 A wide table of years

A trend table, with one column per year:

``` r
who_long |>
  filter(diagnosis == "sp", year >= 2008, year <= 2012,
         country %in% c("India", "Brazil", "Denmark", "South Africa")) |>
  group_by(country, year) |>
  summarise(cases = sum(count), .groups = "drop") |>
  pivot_wider(names_from = year, values_from = cases, names_prefix = "y")
```

    ## # A tibble: 4 × 6
    ##   country       y2008  y2009  y2010  y2011  y2012
    ##   <chr>         <dbl>  <dbl>  <dbl>  <dbl>  <dbl>
    ## 1 Brazil        37697  39212  37874  40253  40108
    ## 2 Denmark         106    102    117    124    107
    ## 3 India        615492 624617 630164 642311 629589
    ## 4 South Africa 138803 139470 132107 129770 119898

Each row is a country, each column a year. Without `names_prefix` the
headings would be bare numbers like `2008`, which are awkward to
reference in code (they need backticks, as in Lesson 27). If a country
had not reported in some year, its cell would show `NA`, meaning *no
report*, not zero cases.

### 3.6 The classic warning: duplicate rows

A wide table needs **one row per combination** of the other columns. Let
us see what happens when it does not. Here Brazil’s 2012 rows are
widened by sex, but the seven age groups of each diagnosis are still
separate rows:

``` r
who_long |>
  filter(country == "Brazil", year == 2012) |>
  select(diagnosis, sex, count) |>
  pivot_wider(names_from = sex, values_from = count)
```

    ## Warning: Values from `count` are not uniquely identified; output will contain list-cols.
    ## • Use `values_fn = list` to suppress this warning.
    ## • Use `values_fn = {summary_fun}` to summarise duplicates.
    ## • Use the following dplyr code to identify duplicates.
    ##   {data} |>
    ##   dplyr::summarise(n = dplyr::n(), .by = c(diagnosis, sex)) |>
    ##   dplyr::filter(n > 1L)

    ## # A tibble: 3 × 3
    ##   diagnosis m         f        
    ##   <chr>     <list>    <list>   
    ## 1 sp        <dbl [7]> <dbl [7]>
    ## 2 sn        <dbl [7]> <dbl [7]>
    ## 3 ep        <dbl [7]> <dbl [7]>

**What the message means:** *“Values from `count` are not uniquely
identified; output will contain list-cols.”* Several rows share the same
`diagnosis` (the seven age groups), so R does not know which single
number belongs in the `f` or `m` cell, and it packs **all of them** into
the cell as a list, shown as `<dbl [7]>`. This is R refusing to guess.

Two fixes:

1.  **Summarise first**, as in Section 3.3, so each combination has one
    row.
2.  **Say how to combine** with `values_fn`:

``` r
who_long |>
  filter(country == "Brazil", year == 2012) |>
  select(diagnosis, sex, count) |>
  pivot_wider(names_from = sex, values_from = count, values_fn = sum)
```

    ## # A tibble: 3 × 3
    ##   diagnosis     m     f
    ##   <chr>     <dbl> <dbl>
    ## 1 sp        27893 12215
    ## 2 sn        13405  7283
    ## 3 ep         6214  4062

`values_fn = sum` tells R: *when several values land in one cell, add
them up.* The result is one row per diagnosis, with both sexes in
columns.

### 3.7 Splitting a text column: `separate_wider_delim()`

`table3` is a real example of two numbers hiding in one cell:

``` r
table3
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
table3 |>
  separate_wider_delim(rate, delim = "/", names = c("cases", "population"))
```

    ## # A tibble: 6 × 4
    ##   country      year cases  population
    ##   <chr>       <dbl> <chr>  <chr>     
    ## 1 Afghanistan  1999 745    19987071  
    ## 2 Afghanistan  2000 2666   20595360  
    ## 3 Brazil       1999 37737  172006362 
    ## 4 Brazil       2000 80488  174504898 
    ## 5 China        1999 212258 1272915272
    ## 6 China        2000 213766 1280428583

**What each argument does**

- `rate` is the column to cut.
- `delim = "/"` is the character to cut at.
- `names = c("cases", "population")` are the names of the two new
  columns. The old `rate` column disappears.

**Check the types:** the new columns hold **text**, as you can see from
`<chr>` in the header. We have to convert before we can calculate:

``` r
tb_rates <- table3 |>
  separate_wider_delim(rate, delim = "/", names = c("cases", "population")) |>
  mutate(cases      = as.numeric(cases),
         population = as.numeric(population),
         rate_per_100k = round(cases / population * 100000, 1))

tb_rates
```

    ## # A tibble: 6 × 5
    ##   country      year  cases population rate_per_100k
    ##   <chr>       <dbl>  <dbl>      <dbl>         <dbl>
    ## 1 Afghanistan  1999    745   19987071           3.7
    ## 2 Afghanistan  2000   2666   20595360          12.9
    ## 3 Brazil       1999  37737  172006362          21.9
    ## 4 Brazil       2000  80488  174504898          46.1
    ## 5 China        1999 212258 1272915272          16.7
    ## 6 China        2000 213766 1280428583          16.7

**How to read the output:** the rates per 100,000 people range from 3.7
for Afghanistan in 1999 to 46.1 for Brazil in 2000; China’s is 16.7 in
both years. These are the numbers of TB cases documented by the WHO in
these two years, in a small extract that `tidyr` ships for practice. Use
it to learn the **technique**: split, convert the type, then calculate.
For a real comparison of countries we would use the full notification
tables, which we join with population in Lesson 29.

### 3.8 Joining text columns: `unite()`

`table5` splits the year into `century` and `year`, which is the
opposite problem:

``` r
table5 |> head(4)
```

    ## # A tibble: 4 × 4
    ##   country     century year  rate           
    ##   <chr>       <chr>   <chr> <chr>          
    ## 1 Afghanistan 19      99    745/19987071   
    ## 2 Afghanistan 20      00    2666/20595360  
    ## 3 Brazil      19      99    37737/172006362
    ## 4 Brazil      20      00    80488/174504898

``` r
table5 |>
  unite(col = "year", century, year, sep = "") |>
  mutate(year = as.integer(year)) |>
  head(4)
```

    ## # A tibble: 4 × 3
    ##   country      year rate           
    ##   <chr>       <int> <chr>          
    ## 1 Afghanistan  1999 745/19987071   
    ## 2 Afghanistan  2000 2666/20595360  
    ## 3 Brazil       1999 37737/172006362
    ## 4 Brazil       2000 80488/174504898

**What each argument does**

- `col = "year"` is the name of the new, glued column.
- `century, year` are the columns to glue, in order.
- `sep = ""` puts **nothing** between them: `"19"` and `"99"` become
  `"1999"`. The default separator is an underscore, so forgetting
  `sep = ""` would give `"19_99"`.
- `as.integer()` then turns the glued text into a year number.

### 3.9 Which verb for which job?

    Years or groups are spread across column headings    -> pivot_longer()
    Groups are stacked in rows but you want them side by side -> pivot_wider()
    Two facts are glued in one text cell                 -> separate_wider_delim()
    One fact is split over two columns                   -> unite()

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `Values ... are not uniquely identified; output will contain list-cols` | Several rows share the same row identity | Summarise first, or set `values_fn = sum` (or `mean`, `first`) |
| New columns appear as `<dbl [7]>` | The same warning, seen in the output | As above |
| Headings are numbers such as `2008` | Years used as `names_from` | Add `names_prefix = "y"` |
| `Error in mutate: non-numeric argument to binary operator` after `separate` | The split columns are text | Convert with `as.numeric()` |
| `unite()` gives `19_99` | Default separator is `_` | Add `sep = ""` |
| `Can't subset columns that don't exist` in `pivot_wider` | `names_from` or `values_from` misspelled | Compare with `names(data)` |

------------------------------------------------------------------------

## 5. Practice

1.  Take `sp_2012` and widen it, with `names_from = sex`, and make the
    headings `women` and `men` instead of `f` and `m`. (Hint: rename the
    columns afterwards with `rename()`, or recode `sex` first.)
2.  For Denmark, India, Brazil and South Africa in 2012, find the
    **total smear-positive cases** (both sexes) and the **share that are
    female**, as a percentage.
3.  Widen `table1` so that each country is one row and the cases for the
    two years are in columns named `cases_1999` and `cases_2000`
    (`values_from = cases`, ignore `population`).
4.  Use `separate_wider_delim()` on `table3` and then calculate
    `rate_per_100k` for Afghanistan in 2000.

<details>

<summary>

Show answers
</summary>

``` r
# 1
sp_2012 |>
  pivot_wider(names_from = sex, values_from = cases) |>
  rename(women = f, men = m)
```

    ## # A tibble: 4 × 3
    ##   country       women    men
    ##   <chr>         <dbl>  <dbl>
    ## 1 Brazil        12215  27893
    ## 2 Denmark          26     81
    ## 3 India        194193 435396
    ## 4 South Africa  52818  67080

``` r
# 2
sp_2012 |>
  pivot_wider(names_from = sex, values_from = cases) |>
  mutate(total = f + m, pct_female = round(100 * f / total, 1))
```

    ## # A tibble: 4 × 5
    ##   country           f      m  total pct_female
    ##   <chr>         <dbl>  <dbl>  <dbl>      <dbl>
    ## 1 Brazil        12215  27893  40108       30.5
    ## 2 Denmark          26     81    107       24.3
    ## 3 India        194193 435396 629589       30.8
    ## 4 South Africa  52818  67080 119898       44.1

``` r
# 3
table1 |>
  select(country, year, cases) |>
  pivot_wider(names_from = year, values_from = cases, names_prefix = "cases_")
```

    ## # A tibble: 3 × 3
    ##   country     cases_1999 cases_2000
    ##   <chr>            <dbl>      <dbl>
    ## 1 Afghanistan        745       2666
    ## 2 Brazil           37737      80488
    ## 3 China           212258     213766

``` r
# 4
table3 |>
  separate_wider_delim(rate, delim = "/", names = c("cases", "population")) |>
  mutate(across(c(cases, population), as.numeric),
         rate_per_100k = round(cases / population * 100000, 1)) |>
  filter(country == "Afghanistan", year == 2000)
```

    ## # A tibble: 1 × 5
    ##   country      year cases population rate_per_100k
    ##   <chr>       <dbl> <dbl>      <dbl>         <dbl>
    ## 1 Afghanistan  2000  2666   20595360          12.9

</details>

------------------------------------------------------------------------

## 6. Recap

- `pivot_wider(names_from, values_from)` spreads a column’s values into
  column headings: the shape people like in reports.
- `names_prefix` makes headings safe; `values_fn` resolves duplicates.
- The “not uniquely identified” warning means several rows compete for
  one cell: summarise or choose `values_fn`.
- `separate_wider_delim()` cuts a text column; convert the pieces to
  numbers before calculating.
- `unite(col, a, b, sep = "")` glues columns; mind the default `_`.

## 7. What comes next

Tables rarely arrive alone. In **Lesson 29** we **join** two tables, TB
notifications and country populations, to calculate **rates per 100,000
people**, and learn what to do when the keys do not match.

**My own idea for you:** next time you see a table in a journal article,
write one line saying whether it is wide or long and which column
headings are really *values* of a variable. Then sketch the long form.
You will find that many “different” tables in the literature are the
same tidy table dressed in different clothes.
