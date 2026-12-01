Lesson 29: Joining Tables to Calculate Rates
================
Dr. Sandeep Kumar Singh

<script type="text/javascript" async
    src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.0/es5/tex-mml-chtml.js">
</script>

> **The real question for today:** India notified 629,589 smear-positive
> TB cases in 2012 and Denmark only 107. Does that mean India has a much
> bigger TB problem **per person**? Raw counts cannot say, because India
> has about 220 times more people. To compare countries fairly we need a
> **rate per 100,000 people**, and the cases and the populations live in
> **two different tables**. We must join them.

------------------------------------------------------------------------

## 1. Why this lesson matters

Real projects always combine sources: patient records with laboratory
results, genotypes with phenotypes, case counts with population sizes. A
**join** matches the rows of two tables using a shared identifier. It is
also one of the easiest places to make a silent mistake: a country
spelled two ways, a duplicated key, or a row that finds no partner and
quietly disappears. This lesson teaches both the verbs and the checks.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 The key

A **key** is the column (or columns) that identifies a row, like a
patient ID. In our case the key is **country + year**: each pair is one
observation in the TB table and one in the population table. A join
looks for rows that have the **same key** in both tables.

### 2.2 The hospital analogy

Imagine two lists. List A has lab results labelled with a patient ID.
List B has each patient’s age labelled with the same ID. To study
results by age, you go through List A and, for each ID, look up the age
in List B. That is a join. The only questions are *what to do with an ID
that is in A but not in B, and the other way round?* The different join
verbs are different answers.

| Verb | Keeps |
|----|----|
| `left_join(A, B)` | **all** rows of A; adds B’s columns where there is a match (otherwise `NA`) |
| `inner_join(A, B)` | only rows that have a match in **both** |
| `full_join(A, B)` | all rows from **both** |
| `semi_join(A, B)` | rows of A that **have** a match (no columns added) |
| `anti_join(A, B)` | rows of A that have **no** match: the “who is missing?” check |

------------------------------------------------------------------------

## 3. The code, line by line

### 3.1 Setting up the two real tables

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
# Table A: smear-positive TB cases per country and year (from Lesson 27)
tb <- who2 |>
  pivot_longer(cols = !c(country, year),
               names_to = c("diagnosis", "sex", "age"), names_sep = "_",
               values_to = "count", values_drop_na = TRUE) |>
  filter(diagnosis == "sp") |>
  group_by(country, year) |>
  summarise(cases = sum(count), .groups = "drop")

# Table B: population per country and year (shipped with tidyr)
pop <- population

tb
```

    ## # A tibble: 3,276 × 3
    ##    country      year cases
    ##    <chr>       <dbl> <dbl>
    ##  1 Afghanistan  1997   128
    ##  2 Afghanistan  1998  1778
    ##  3 Afghanistan  1999   745
    ##  4 Afghanistan  2000  2666
    ##  5 Afghanistan  2001  4639
    ##  6 Afghanistan  2002  6509
    ##  7 Afghanistan  2003  6528
    ##  8 Afghanistan  2004  8245
    ##  9 Afghanistan  2005  9949
    ## 10 Afghanistan  2006 12469
    ## # ℹ 3,266 more rows

``` r
pop
```

    ## # A tibble: 4,060 × 3
    ##    country      year population
    ##    <chr>       <dbl>      <dbl>
    ##  1 Afghanistan  1995   17586073
    ##  2 Afghanistan  1996   18415307
    ##  3 Afghanistan  1997   19021226
    ##  4 Afghanistan  1998   19496836
    ##  5 Afghanistan  1999   19987071
    ##  6 Afghanistan  2000   20595360
    ##  7 Afghanistan  2001   21347782
    ##  8 Afghanistan  2002   22202806
    ##  9 Afghanistan  2003   23116142
    ## 10 Afghanistan  2004   24018682
    ## # ℹ 4,050 more rows

**What each part does**

- `tb` repeats the Lesson 27 reshape, keeps only smear-positive (`sp`)
  cases, and **sums over sex and age** so that there is **one row per
  country and year**: 3,276 rows.
- `pop` is the `population` table from `tidyr`: one row per country and
  year, 1995 to 2013, 4,060 rows.
- We keep only `sp` because countries report different diagnosis types
  (Lesson 27: India reported only `sp` in 2012). Using one type for
  every country is the only fair comparison.

### 3.2 Check the keys first

Before any join, make sure the key is **unique** in each table.

``` r
tb  |> count(country, year) |> filter(n > 1)    # any duplicated keys?
```

    ## # A tibble: 0 × 3
    ## # ℹ 3 variables: country <chr>, year <dbl>, n <int>

``` r
pop |> count(country, year) |> filter(n > 1)
```

    ## # A tibble: 0 × 3
    ## # ℹ 3 variables: country <chr>, year <dbl>, n <int>

Both give **0 rows**: no country-year pair appears twice. A join on a
key that repeats in both tables would multiply rows (every duplicate
matches every duplicate), a common source of inflated numbers.

### 3.3 A small join to learn the verbs

Use a small slice so every row is visible. We pick 2012 and four
countries for TB, and four (not quite the same) countries for
population.

``` r
tb_small <- tb |>
  filter(year == 2012, country %in% c("India", "Brazil", "Denmark", "Cote d'Ivoire"))

pop_small <- pop |>
  filter(year == 2012, country %in% c("India", "Brazil", "Denmark", "Canada"))

tb_small
```

    ## # A tibble: 4 × 3
    ##   country        year  cases
    ##   <chr>         <dbl>  <dbl>
    ## 1 Brazil         2012  40108
    ## 2 Cote d'Ivoire  2012  14660
    ## 3 Denmark        2012    107
    ## 4 India          2012 629589

``` r
pop_small
```

    ## # A tibble: 4 × 3
    ##   country  year population
    ##   <chr>   <dbl>      <dbl>
    ## 1 Brazil   2012  198656019
    ## 2 Canada   2012   34837978
    ## 3 Denmark  2012    5597760
    ## 4 India    2012 1236686732

`Cote d'Ivoire` is in the TB table but not in this population slice, and
`Canada` is in the population slice but has no TB row in 2012. They will
show us what each verb does with an unmatched row.

``` r
left_join(tb_small, pop_small, by = c("country", "year"))
```

    ## # A tibble: 4 × 4
    ##   country        year  cases population
    ##   <chr>         <dbl>  <dbl>      <dbl>
    ## 1 Brazil         2012  40108  198656019
    ## 2 Cote d'Ivoire  2012  14660         NA
    ## 3 Denmark        2012    107    5597760
    ## 4 India          2012 629589 1236686732

**`left_join`:** all 4 rows of `tb_small` stay. India, Brazil and
Denmark find their population. **Cote d’Ivoire has no match, so its
`population` is `NA`**: the row is kept, with a hole.
`by = c("country", "year")` names the key columns.

``` r
inner_join(tb_small, pop_small, by = c("country", "year"))
```

    ## # A tibble: 3 × 4
    ##   country  year  cases population
    ##   <chr>   <dbl>  <dbl>      <dbl>
    ## 1 Brazil   2012  40108  198656019
    ## 2 Denmark  2012    107    5597760
    ## 3 India    2012 629589 1236686732

**`inner_join`:** only the 3 countries present in both tables survive.
Cote d’Ivoire has vanished, silently. This is convenient and dangerous
in the same breath: *always compare the row counts before and after.*

``` r
full_join(tb_small, pop_small, by = c("country", "year"))
```

    ## # A tibble: 5 × 4
    ##   country        year  cases population
    ##   <chr>         <dbl>  <dbl>      <dbl>
    ## 1 Brazil         2012  40108  198656019
    ## 2 Cote d'Ivoire  2012  14660         NA
    ## 3 Denmark        2012    107    5597760
    ## 4 India          2012 629589 1236686732
    ## 5 Canada         2012     NA   34837978

**`full_join`:** 5 rows. All countries from **both** tables, with `NA`
where one side has nothing: Cote d’Ivoire has no population and Canada
has no cases.

``` r
anti_join(tb_small, pop_small, by = c("country", "year"))
```

    ## # A tibble: 1 × 3
    ##   country        year cases
    ##   <chr>         <dbl> <dbl>
    ## 1 Cote d'Ivoire  2012 14660

**`anti_join`:** the rows of the first table that found **no partner**.
This is the best debugging verb: it prints exactly what would be lost.

### 3.4 The full join, with a safety check

Now the whole data. Our TB table is the one that matters, so we use
`left_join` (it keeps every TB row) and check what failed to match.

``` r
tb_rates <- tb |>
  left_join(pop, by = c("country", "year"))

nrow(tb)           # rows before
```

    ## [1] 3276

``` r
nrow(tb_rates)     # rows after: must be the same with left_join
```

    ## [1] 3276

``` r
sum(is.na(tb_rates$population))     # TB rows with no population found
```

    ## [1] 50

**How to read the output:** both tables have 3,276 rows (a `left_join`
on a unique key never changes the row count), but **50 TB rows found no
population**. Let us find out who they are before doing anything else.

``` r
tb |>
  anti_join(pop, by = c("country", "year")) |>
  count(country, sort = TRUE)
```

    ## # A tibble: 6 × 2
    ##   country           n
    ##   <chr>         <int>
    ## 1 Cote d'Ivoire    17
    ## 2 Canada           15
    ## 3 Cook Islands     13
    ## 4 Curacao           3
    ## 5 Fiji              1
    ## 6 Mongolia          1

Six countries account for all 50 rows. The sharpest lesson is
`Cote d'Ivoire`: look at how each table spells it.

``` r
setdiff(unique(tb$country), unique(pop$country))     # in the TB table, not in pop
```

    ## [1] "Cote d'Ivoire" "Curacao"

``` r
pop |> filter(str_detect(country, "Ivoire")) |> distinct(country)
```

    ## # A tibble: 1 × 1
    ##   country      
    ##   <chr>        
    ## 1 Côte d'Ivoire

The TB table writes **Cote d’Ivoire** and the population table writes
**Côte d’Ivoire** (with an accent). They are the same country, but R
sees two different strings, so the join finds no match. The same happens
to `Curacao` in the TB table and `Curaçao` (with a cedilla) in the
population table. Those two countries account for 20 of the 50 unmatched
rows.

The other four countries (Canada, Cook Islands, Fiji, Mongolia) are a
different problem. Their names match, but their unmatched rows are for
**years before 1995** (1980 to 1994), and the population table starts in
1995. Nothing is wrong with the spelling; one table simply does not
cover those years. Two causes, two different fixes.

### 3.5 Fixing a key before the join

When the cause is spelling, repair the key, then join again. We match on
a **piece** of the name that has no accent, so that the code works on
any computer:

``` r
pop_fixed <- pop |>
  mutate(country = case_when(
    str_detect(country, "Ivoire") ~ "Cote d'Ivoire",
    str_detect(country, "^Cura")  ~ "Curacao",
    .default = country
  ))

tb_rates <- tb |>
  left_join(pop_fixed, by = c("country", "year"))

sum(is.na(tb_rates$population))
```

    ## [1] 30

`str_detect(country, "Ivoire")` is TRUE for any name that contains the
text `Ivoire`, and `"^Cura"` means *starting with `Cura`*. Names that
match neither rule stay as they are (`.default = country`).

**How to read the output:** the number of unmatched rows falls from 50
to **30**. The 30 that remain are exactly the Canada, Cook Islands, Fiji
and Mongolia rows from before 1995. We **cannot** fix those by editing a
spelling: the population simply is not in the table. Dropping them is
the honest choice, and we say so in the methods.

**Rule:** after every join, count the `NA`s in the new columns and list
the unmatched keys with `anti_join()`.

### 3.6 Joining with different key names: `join_by()`

Suppose the second table called the column `nation` instead of
`country`:

``` r
pop_renamed <- pop |> rename(nation = country)

tb_small |>
  left_join(pop_renamed, by = join_by(country == nation, year == year))
```

    ## # A tibble: 4 × 4
    ##   country        year  cases population
    ##   <chr>         <dbl>  <dbl>      <dbl>
    ## 1 Brazil         2012  40108  198656019
    ## 2 Cote d'Ivoire  2012  14660         NA
    ## 3 Denmark        2012    107    5597760
    ## 4 India          2012 629589 1236686732

`join_by(country == nation)` reads *“match `country` in the left table
to `nation` in the right table”*. The result keeps the left table’s
name, `country`.

### 3.7 The opening question: rates per 100,000

``` r
tb_rates <- tb_rates |>
  filter(!is.na(population)) |>
  mutate(rate_per_100k = round(cases / population * 100000, 1))

tb_rates |>
  filter(year == 2012, country %in% c("India", "Brazil", "Denmark", "South Africa"))
```

    ## # A tibble: 4 × 5
    ##   country       year  cases population rate_per_100k
    ##   <chr>        <dbl>  <dbl>      <dbl>         <dbl>
    ## 1 Brazil        2012  40108  198656019          20.2
    ## 2 Denmark       2012    107    5597760           1.9
    ## 3 India         2012 629589 1236686732          50.9
    ## 4 South Africa  2012 119898   52385920         229.

**The formula**, written out for India 2012:

$$\text{rate per 100{,}000} = \frac{\text{cases}}{\text{population}} \times 100{,}000
= \frac{629{,}589}{1{,}236{,}686{,}732} \times 100{,}000 \approx 50.9$$

**How to read the output:** India notified about **50.9** smear-positive
cases per 100,000 people in 2012, Brazil 20.2, Denmark **1.9**, and
South Africa **229**. India has almost 6,000 times more cases than
Denmark in raw numbers, but the *rate* is about 27 times higher (50.9 /
1.9), not 6,000 times and not 220 times, so the rate is the honest
comparison. South Africa’s rate is the highest of the four, though its
raw count is much smaller than India’s.

### 3.8 Ranking countries

``` r
tb_rates |>
  filter(year == 2012) |>
  arrange(desc(rate_per_100k)) |>
  select(country, cases, population, rate_per_100k) |>
  head(5)
```

    ## # A tibble: 5 × 4
    ##   country       cases population rate_per_100k
    ##   <chr>         <dbl>      <dbl>         <dbl>
    ## 1 South Africa 119898   52385920          229.
    ## 2 Swaziland      2548    1230985          207 
    ## 3 Namibia        4333    2259393          192.
    ## 4 Lesotho        3298    2051545          161.
    ## 5 Timor-Leste    1545    1114106          139.

The five highest notification rates among the 203 countries with both
numbers in 2012 are all in Africa and Asia. South Africa leads with 229
per 100,000.

### 3.9 A caution about what “rate” means here

``` r
tb_rates |>
  filter(country == "India", year %in% c(1995, 2000, 2005, 2010, 2012)) |>
  select(year, cases, rate_per_100k)
```

    ## # A tibble: 5 × 3
    ##    year  cases rate_per_100k
    ##   <dbl>  <dbl>         <dbl>
    ## 1  1995   1985           0.2
    ## 2  2000 193149          18.5
    ## 3  2005 508557          45.1
    ## 4  2010 630164          52.3
    ## 5  2012 629589          50.9

India’s rate rises from **0.2** per 100,000 in 1995 to about **50** per
100,000 in 2010 to 2012. This certainly does **not** mean TB multiplied
250 times. These are **notified** cases: the number rose because
reporting expanded, since India started reporting this system only in
the mid-1990s. A table of notifications is a mix of how much disease
there is and how much of it is *counted*. A good analyst states this
limit in the caption.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| New columns full of `NA` after `left_join` | Keys did not match: different spelling, case or type | `anti_join()` to list them; fix the key |
| Row count **grew** after a join | A key is duplicated in the other table | Check with `count(key) |> filter(n > 1)` and make it unique |
| Row count **shrank** | You used `inner_join` and some rows had no partner | Use `left_join`, then `anti_join` to inspect |
| `Join columns must be present in data` | A `by` name is not a column in one table | Use `join_by(left_name == right_name)` |
| `year` columns do not match (`<dbl>` and `<chr>`) | Keys have different types | Convert first: `mutate(year = as.integer(year))` |
| `.x` and `.y` suffixes on columns | Both tables have a column with the same name that is not in `by` | Rename one, or add it to `by` |

------------------------------------------------------------------------

## 5. Practice

1.  Join `table4a` (cases in 1999 and 2000) to a table of your own: use
    `tribble()` to type the continent of Afghanistan, Brazil and China
    (Asia, South America, Asia) and `left_join()` by `country`.
2.  In `tb_rates`, which country had the highest notification rate in
    **2005**?
3.  Use `anti_join(pop, tb, by = c("country", "year"))` and count by
    country. Which countries have the most population rows with no TB
    row? One of them is there only because of the spelling problem from
    Section 3.4; which one?
4.  Calculate the **rate ratio** of India to Denmark in 2012, rounded to
    1 decimal.

<details>

<summary>

Show answers
</summary>

``` r
# 1
continent <- tribble(
  ~country,       ~continent,
  "Afghanistan",  "Asia",
  "Brazil",       "South America",
  "China",        "Asia"
)
table4a |> left_join(continent, by = "country")
```

    ## # A tibble: 3 × 4
    ##   country     `1999` `2000` continent    
    ##   <chr>        <dbl>  <dbl> <chr>        
    ## 1 Afghanistan    745   2666 Asia         
    ## 2 Brazil       37737  80488 South America
    ## 3 China       212258 213766 Asia

``` r
# 2
tb_rates |> filter(year == 2005) |> arrange(desc(rate_per_100k)) |> head(1)
```

    ## # A tibble: 1 × 5
    ##   country       year  cases population rate_per_100k
    ##   <chr>        <dbl>  <dbl>      <dbl>         <dbl>
    ## 1 South Africa  2005 125460   48235291          260.

``` r
# 3
anti_join(pop, tb, by = c("country", "year")) |> count(country, sort = TRUE) |> head(5)
```

    ## # A tibble: 5 × 2
    ##   country               n
    ##   <chr>             <int>
    ## 1 Côte d'Ivoire        19
    ## 2 Monaco               18
    ## 3 Aruba                17
    ## 4 US Virgin Islands    17
    ## 5 Mozambique           16

``` r
# Côte d'Ivoire is first: its 19 population rows cannot match "Cote d'Ivoire"
# in the TB table. The others (Monaco, Aruba, ...) simply have no TB reports.

# 4
r <- tb_rates |> filter(year == 2012, country %in% c("India", "Denmark")) |>
  select(country, rate_per_100k)
round(r$rate_per_100k[r$country == "India"] / r$rate_per_100k[r$country == "Denmark"], 1)
```

    ## [1] 26.8

</details>

------------------------------------------------------------------------

## 6. Recap

- A join matches rows of two tables on a **key**; check that the key is
  unique in each table first.
- `left_join` keeps every row of the first table; `inner_join` keeps
  matches only; `full_join` keeps everything; `anti_join` shows the
  unmatched rows, the best debugging tool.
- After every join: compare row counts, count `NA`s in the new columns,
  and inspect the unmatched keys.
- Spelling differences (`Cote d'Ivoire` vs `Côte d'Ivoire`) break joins
  silently; repair the key with `case_match()` or `mutate()`.
- Rates per 100,000 make countries of different sizes comparable, and
  notification rates describe reporting as well as disease.

## 7. What comes next

In **Lesson 30** we tidy up the loose ends that real tables always have:
stacking tables with `bind_rows()`, removing duplicates, deciding what
to do with `NA` (replace, fill or complete) and building a small data
**quality report** you can run on any new dataset.

**My own idea for you:** whenever you join two tables, write one comment
line above the join saying *how many rows you expect out*. Run it. If
the number is different, you have just found a mistake that would
otherwise have gone into your paper.
