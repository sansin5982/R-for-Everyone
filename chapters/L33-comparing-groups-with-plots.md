Lesson 33: Comparing Groups with Boxplots, Densities and Bars
================
Dr. Sandeep Kumar Singh

<script type="text/javascript" async
    src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.0/es5/tex-mml-chtml.js">
</script>

**Level:** Intermediate · **Module 8:** Importing data and plotting ·
**Time:** about 55 minutes

> **The real question for today:** Do babies of smoking mothers weigh
> less than babies of non-smoking mothers? And in a different dataset:
> which countries report the highest tuberculosis (TB) rates? Both are
> **comparisons between groups**, and the plot you choose decides
> whether the comparison is honest.

------------------------------------------------------------------------

## 1. Why this lesson matters

A mean tells you the centre of a group; it does not tell you the spread,
the outliers or whether the groups overlap. Two groups with the same
mean can look completely different. Group plots show **the whole
distribution**, so your reader can judge the difference for themselves.

------------------------------------------------------------------------

## 2. The ideas, in plain words

Imagine two classrooms, each with 30 children. Telling the head teacher
“the average height is 140 cm in both” hides everything interesting:
perhaps one class has children of all sizes and the other has children
who are all nearly the same height. Plots for groups answer three
questions:

| Question | Plot |
|----|----|
| Where is the middle, and how wide is the spread? | **Boxplot** |
| What is the **shape** (one hump, two humps, skewed)? | **Density** or **violin** |
| How does an **average** compare, with its uncertainty? | **Bar or point with error bars** |
| How many (or what share) in each category? | **Bar chart** |

------------------------------------------------------------------------

## 3. The code, line by line

### 3.1 Getting the data ready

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
bwt <- as_tibble(MASS::birthwt) |>
  mutate(
    smoke = factor(smoke, levels = c(0, 1), labels = c("Non-smoker", "Smoker")),
    race  = factor(race,  levels = 1:3,     labels = c("White", "Black", "Other")),
    low   = factor(low,   levels = c(0, 1), labels = c("Normal", "Low")),
    birth_weight_kg = bwt / 1000
  )

bwt |> count(smoke)
```

    ## # A tibble: 2 × 2
    ##   smoke          n
    ##   <fct>      <int>
    ## 1 Non-smoker   115
    ## 2 Smoker        74

115 non-smokers and 74 smokers. Always look at the group sizes first.

### 3.2 The boxplot: five numbers in one picture

``` r
ggplot(bwt, aes(x = smoke, y = birth_weight_kg)) +
  geom_boxplot(fill = "steelblue", alpha = 0.6)
```

![](L33-comparing-groups-with-plots_files/figure-gfm/boxplot-1.png)<!-- -->

**How to read one box**

- The **thick line** in the middle is the **median**: half the babies
  weigh less, half more.
- The **box** covers the middle half of the babies: from the first
  quartile (25% weigh less) to the third quartile (75% weigh less). Its
  height is the **interquartile range, IQR**.
- The **whiskers** stretch to the most extreme babies within 1.5 × IQR
  of the box.
- **Dots** beyond the whiskers are unusual babies (“outliers”).

We can check the picture with the numbers behind it:

``` r
bwt |>
  group_by(smoke) |>
  summarise(n      = n(),
            q1     = quantile(bwt, 0.25),
            median = median(bwt),
            q3     = quantile(bwt, 0.75),
            iqr    = q3 - q1,
            .groups = "drop")
```

    ## # A tibble: 2 × 6
    ##   smoke          n    q1 median    q3   iqr
    ##   <fct>      <int> <dbl>  <dbl> <dbl> <dbl>
    ## 1 Non-smoker   115 2509   3100  3622. 1112.
    ## 2 Smoker        74 2370.  2776. 3246.  875.

**Hand check.** For non-smokers q1 = 2509 and q3 = 3622, so IQR = 3622 −
2509 = 1113 (the table rounds it to 1112 because q3 is 3621.5). The
whiskers may reach 1.5 × 1113 = 1670 beyond the box, i.e. from about 841
g to 5290 g. The lightest and heaviest non-smokers’ babies (1021 g and
4990 g) are inside these limits, so **no dots** appear for non-smokers.
For smokers q1 = 2370 and q3 = 3246 give IQR = 876 and limits of about
1058 g and 4559 g: the lightest baby in the whole study, 709 g, falls
below the lower limit and is the **one dot** at the bottom of the
smokers’ box. The medians (3100 g and 2776 g) are the thick lines.

### 3.3 Show every baby: boxplot plus jittered points

A box hides how many points there are. Add the points themselves:

``` r
ggplot(bwt, aes(x = smoke, y = birth_weight_kg)) +
  geom_boxplot(outlier.shape = NA, fill = "grey90") +
  geom_jitter(aes(colour = smoke), width = 0.15, alpha = 0.6, size = 2) +
  guides(colour = "none")
```

![](L33-comparing-groups-with-plots_files/figure-gfm/box-jitter-1.png)<!-- -->

- `outlier.shape = NA` hides the boxplot’s own outlier dots (the
  jittered points already show those babies, so they would be drawn
  twice).
- `geom_jitter()` is `geom_point()` with a small random sideways shift
  (`width = 0.15`) so that babies with the same weight do not sit on top
  of each other. The shift is only horizontal and means nothing: the
  **height is the true value**.
- `guides(colour = "none")` removes the legend, which repeats the x
  axis.

### 3.4 The shape of the distribution: density curves

``` r
ggplot(bwt, aes(x = birth_weight_kg, fill = smoke)) +
  geom_density(alpha = 0.5)
```

![](L33-comparing-groups-with-plots_files/figure-gfm/density-1.png)<!-- -->

A **density curve** is a smoothed histogram, scaled so that the **area
under each curve is 1**. That is what allows a fair comparison of groups
of different size (115 against 74). The smokers’ curve is shifted to the
left, and the left tail (low birth weights) is heavier. Both curves are
single-humped, so the mean and median describe them well.

### 3.5 Violin plots: box and density together

``` r
ggplot(bwt, aes(x = smoke, y = birth_weight_kg, fill = smoke)) +
  geom_violin(alpha = 0.5, draw_quantiles = 0.5) +
  guides(fill = "none")
```

    ## Warning: The `draw_quantiles` argument of `geom_violin()` is deprecated as of ggplot2
    ## 4.0.0.
    ## ℹ Please use the `quantiles.linetype` argument instead.
    ## This warning is displayed once per session.
    ## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
    ## generated.

![](L33-comparing-groups-with-plots_files/figure-gfm/violin-1.png)<!-- -->

A violin is a density curve turned on its side and mirrored. The width
at a height shows how many babies weigh that much; the line marks the
median. Violins are most useful when you suspect **two humps**.

### 3.6 Means with uncertainty: the error bar

A boxplot shows the **babies**. An error bar shows how well we know the
**group mean**. The standard error (SE) of a mean is:

$$SE = \frac{s}{\sqrt{n}}$$

where $s$ is the standard deviation of the group and $n$ the number of
babies. A rough 95% confidence interval (CI) is the mean ± 1.96 × SE.

First the numbers, then the plot:

``` r
summ <- bwt |>
  group_by(smoke) |>
  summarise(n    = n(),
            mean = mean(bwt),
            sd   = sd(bwt),
            se   = sd / sqrt(n),
            lo   = mean - 1.96 * se,
            hi   = mean + 1.96 * se,
            .groups = "drop")

summ |> mutate(across(where(is.numeric), \(x) round(x, 1)))
```

    ## # A tibble: 2 × 7
    ##   smoke          n  mean    sd    se    lo    hi
    ##   <fct>      <dbl> <dbl> <dbl> <dbl> <dbl> <dbl>
    ## 1 Non-smoker   115 3056.  753.  70.2 2918. 3193.
    ## 2 Smoker        74 2772.  660.  76.7 2622. 2922.

**Calculation by hand for the smokers.** From the table: $n = 74$, mean
= 2772 g, $s = 660$ g.

1.  $\sqrt{74} = 8.60$, so $SE = 660 / 8.60 = 76.7$ g.
2.  $1.96 \times 76.7 = 150.3$ g.
3.  The 95% interval is $2772 \pm 150$, which is 2622 g to 2922 g, the
    same as `lo` and `hi` in the table.

For the non-smokers the same steps give $753/\sqrt{115} = 70.2$ g and an
interval of 2918 g to 3193 g. The two intervals do not overlap, which is
a first hint (not a test) that the difference is not just chance.

The smokers’ interval (2622 to 2922) is a little wider in the SE sense
(76.7 against 70.2) because there are fewer smokers (74 against 115):
fewer babies, less certainty about their mean, even though their spread
(SD 660 g) is smaller.

``` r
ggplot(summ, aes(x = smoke, y = mean)) +
  geom_col(fill = "steelblue", alpha = 0.7, width = 0.6) +
  geom_errorbar(aes(ymin = lo, ymax = hi), width = 0.15) +
  labs(y = "Mean birth weight (g), with 95% CI")
```

![](L33-comparing-groups-with-plots_files/figure-gfm/errorbar-1.png)<!-- -->

**An honest warning about bars.** A bar starts at zero, so it suggests
that zero is a meaningful baseline and hides the spread. Whenever the
data are not too many, the boxplot with points in 3.3 is more honest. If
you want the mean only, a **point with error bar** is a cleaner choice:

``` r
ggplot(summ, aes(x = smoke, y = mean)) +
  geom_pointrange(aes(ymin = lo, ymax = hi), colour = "firebrick") +
  labs(y = "Mean birth weight (g), 95% CI")
```

![](L33-comparing-groups-with-plots_files/figure-gfm/pointrange-1.png)<!-- -->

### 3.7 Counts and percentages: bar charts

How many babies are “low birth weight” in each group?

``` r
ggplot(bwt, aes(x = smoke, fill = low)) +
  geom_bar()
```

![](L33-comparing-groups-with-plots_files/figure-gfm/bar-count-1.png)<!-- -->

By default bars are **stacked**. Two other positions answer different
questions:

``` r
ggplot(bwt, aes(x = smoke, fill = low)) +
  geom_bar(position = "dodge")
```

![](L33-comparing-groups-with-plots_files/figure-gfm/bar-dodge-1.png)<!-- -->

`position = "dodge"` puts the bars **side by side**: easy to compare the
counts.

``` r
ggplot(bwt, aes(x = smoke, fill = low)) +
  geom_bar(position = "fill") +
  labs(y = "Share of babies")
```

![](L33-comparing-groups-with-plots_files/figure-gfm/bar-fill-1.png)<!-- -->

`position = "fill"` stretches every bar to 100%, so you compare the
**shares** even when the groups have different sizes. This is the right
view for our question, and we can confirm the shares with arithmetic:

``` r
bwt |>
  count(smoke, low) |>
  group_by(smoke) |>
  mutate(percent = round(100 * n / sum(n), 1))
```

    ## # A tibble: 4 × 4
    ## # Groups:   smoke [2]
    ##   smoke      low        n percent
    ##   <fct>      <fct>  <int>   <dbl>
    ## 1 Non-smoker Normal    86    74.8
    ## 2 Non-smoker Low       29    25.2
    ## 3 Smoker     Normal    44    59.5
    ## 4 Smoker     Low       30    40.5

**How to read the output:** 29 of 115 non-smokers’ babies are low weight
(25.2%) against 30 of 74 smokers’ babies (40.5%). The “fill” plot shows
exactly these two shares.

### 3.8 Real comparison between countries: TB rates

For a second kind of group comparison we use the WHO tuberculosis table
from Lessons 27 to 29: smear-positive notifications in 2012 per 100,000
people.

``` r
tb <- who2 |>
  pivot_longer(!c(country, year),
               names_to = c("diagnosis", "sex", "age"), names_sep = "_",
               values_to = "count", values_drop_na = TRUE) |>
  filter(year == 2012, diagnosis == "sp") |>
  group_by(country) |>
  summarise(cases = sum(count), .groups = "drop")

tb_rates <- tb |>
  inner_join(filter(population, year == 2012), by = "country") |>
  mutate(rate = 100000 * cases / population) |>
  filter(population > 5e6)

nrow(tb_rates)
```

    ## [1] 111

`inner_join()` keeps only the countries present in **both** tables, and
we keep countries above 5 million people so that a handful of cases in a
tiny country does not top the list. Now the ten highest rates:

``` r
top10 <- tb_rates |> slice_max(rate, n = 10)

ggplot(top10, aes(x = rate, y = country)) +
  geom_col(fill = "steelblue")
```

![](L33-comparing-groups-with-plots_files/figure-gfm/tb-top-1.png)<!-- -->

The bars appear in **alphabetical** order, which is rarely what we want.
`fct_reorder()` sorts the country by the rate:

``` r
ggplot(top10, aes(x = rate, y = fct_reorder(country, rate))) +
  geom_col(fill = "steelblue") +
  labs(x = "Smear-positive TB notifications per 100,000 (2012)",
       y = NULL,
       caption = "Data: WHO via tidyr::who2 and tidyr::population")
```

![](L33-comparing-groups-with-plots_files/figure-gfm/tb-sorted-1.png)<!-- -->

- `fct_reorder(country, rate)` turns `country` into a factor whose level
  order follows `rate`, so the longest bar ends up at the top.
- A **horizontal** bar chart (country on y) is best when the labels are
  long: they stay readable and need no rotation.

**How to read it:** among the 111 countries with more than 5 million
people, South Africa is highest (about 229 per 100,000), then Sierra
Leone (134) and the Democratic People’s Republic of Korea (129). All ten
are above 88, far above India’s 50.9 per 100,000; remember from Lesson
29 that these are **notifications** that depend on how well each country
reports and on which TB types it counts.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| The boxes are in a strange order | Categories sort alphabetically | `fct_reorder()` or `factor(levels = ...)` |
| `geom_bar() ... Can't have both x and y` / `stat_count() must only have an x or y aesthetic` | You gave `geom_bar()` a y value | Use `geom_col()` when you already have the numbers |
| One huge bar and a tiny one | The y axis starts at zero and the difference is small, or the scale is not shared | Check the numbers; do not cut the axis of a bar chart |
| `Removed rows containing non-finite values` | Missing values were dropped | Check how many with `sum(is.na(x))` |
| Colours do not match the legend you wanted | `fill` was used where `colour` is needed (or the reverse) | Bars, boxes, areas use `fill`; points, lines, outlines use `colour` |
| A numeric 0/1 variable gives a continuous colour bar | The column is numeric | Make it a factor first |
| The legend repeats the x axis | Redundant colour | `guides(fill = "none")` |

------------------------------------------------------------------------

## 5. Practice

1.  Draw boxplots of birth weight by `race`, with the points jittered on
    top.
2.  Make density curves of the **mother’s age** by `smoke`.
3.  Compute the mean and 95% CI of birth weight by `race` and draw them
    as point-with-error-bar, ordered from the lowest mean to the
    highest.
4.  Draw the share of low birth weight babies by `race` (filled bars).

<details>

<summary>

Show answers
</summary>

``` r
# 1
ggplot(bwt, aes(x = race, y = birth_weight_kg)) +
  geom_boxplot(outlier.shape = NA, fill = "grey90") +
  geom_jitter(width = 0.15, alpha = 0.5)
```

![](L33-comparing-groups-with-plots_files/figure-gfm/answers-1.png)<!-- -->

``` r
# 2
ggplot(bwt, aes(x = age, fill = smoke)) +
  geom_density(alpha = 0.5)
```

![](L33-comparing-groups-with-plots_files/figure-gfm/answers-2.png)<!-- -->

``` r
# 3
bwt |>
  group_by(race) |>
  summarise(n = n(), mean = mean(bwt), se = sd(bwt) / sqrt(n), .groups = "drop") |>
  ggplot(aes(x = mean, y = fct_reorder(race, mean))) +
  geom_pointrange(aes(xmin = mean - 1.96 * se, xmax = mean + 1.96 * se)) +
  labs(x = "Mean birth weight (g), 95% CI", y = NULL)
```

![](L33-comparing-groups-with-plots_files/figure-gfm/answers-3.png)<!-- -->

``` r
# 4
ggplot(bwt, aes(x = race, fill = low)) +
  geom_bar(position = "fill") +
  labs(y = "Share of babies")
```

![](L33-comparing-groups-with-plots_files/figure-gfm/answers-4.png)<!-- -->

</details>

------------------------------------------------------------------------

## 6. Recap

- Use **boxplots** (plus jittered points) to compare spread and centre,
  **densities or violins** to compare shape, and **error bars** to show
  the uncertainty of a mean.
- $SE = s/\sqrt{n}$; the 95% CI is roughly the mean $\pm\ 1.96\,SE$, and
  it is wider for smaller groups.
- In bar charts choose `position`: stacked for totals, `"dodge"` for
  counts side by side, `"fill"` for shares.
- `geom_bar()` counts rows; `geom_col()` uses numbers you provide.
- Sort categories with `fct_reorder()` and use horizontal bars for long
  labels.

## 7. What comes next

In **Lesson 34** we split one plot into many small panels
(`facet_wrap`), control scales, colours and themes, and make plots ready
for a paper.

**My own idea for you:** for every group comparison you make this month,
draw the boxplot with points **first**, before you compute a p-value. If
the picture shows an obvious difference or an obvious mess, you will
know what to expect from the test, and why.
