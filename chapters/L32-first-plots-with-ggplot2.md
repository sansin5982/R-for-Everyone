Lesson 32: Your First Plots with ggplot2
================
Dr. Sandeep Kumar Singh

**Level:** Intermediate · **Module 8:** Importing data and plotting ·
**Time:** about 45 minutes

> **The real question for today:** In the Baystate Medical Center data
> (189 babies), do heavier mothers have heavier babies? Does it look
> different for smokers and non-smokers? Before any test or model, we
> draw the data.

------------------------------------------------------------------------

## 1. Why this lesson matters

A table of 189 rows is unreadable; a picture of 189 points is understood
in two seconds. Plots find mistakes (a weight of 0 kg), show patterns (a
slope, two groups) and make your result understandable to people who do
not read code. `ggplot2` is the plotting package used in most papers and
reports built with R, and it follows one simple idea that, once learnt,
works for every plot.

------------------------------------------------------------------------

## 2. The idea in plain words: the grammar of graphics

Think of building a plot like **ordering a sandwich** at a counter. You
do not say “make me sandwich number 4”; you say what goes in it, layer
by layer:

| Sandwich step | ggplot2 piece | Meaning |
|----|----|----|
| The ingredients on the counter | `data` | Which table to use |
| Which ingredient goes where | `aes()` (“aesthetics”) | Which column goes on the x axis, the y axis, the colour… |
| How to present it | `geom_...()` | Points, bars, lines, boxes |
| Extras | `labs()`, `facet_...()`, `theme_...()` | Titles, panels, look |

You **add** the pieces with `+`. The plus sign at the **end of a line**
means “and also this layer”. (Not to be confused with the pipe `|>`,
which hands data forward.)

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
    mother_weight_kg = lwt * 0.4536,          # pounds to kilograms
    birth_weight_kg  = bwt / 1000             # grams to kilograms
  )

glimpse(bwt)
```

    ## Rows: 189
    ## Columns: 12
    ## $ low              <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,…
    ## $ age              <int> 19, 33, 20, 21, 18, 21, 22, 17, 29, 26, 19, 19, 22, 3…
    ## $ lwt              <int> 182, 155, 105, 108, 107, 124, 118, 103, 123, 113, 95,…
    ## $ race             <fct> Black, Other, White, White, White, Other, White, Othe…
    ## $ smoke            <fct> Non-smoker, Non-smoker, Smoker, Smoker, Smoker, Non-s…
    ## $ ptl              <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0,…
    ## $ ht               <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0,…
    ## $ ui               <int> 1, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0,…
    ## $ ftv              <int> 0, 3, 1, 2, 0, 0, 1, 1, 1, 0, 0, 1, 0, 2, 0, 0, 0, 3,…
    ## $ bwt              <int> 2523, 2551, 2557, 2594, 2600, 2622, 2637, 2637, 2663,…
    ## $ mother_weight_kg <dbl> 82.5552, 70.3080, 47.6280, 48.9888, 48.5352, 56.2464,…
    ## $ birth_weight_kg  <dbl> 2.523, 2.551, 2.557, 2.594, 2.600, 2.622, 2.637, 2.63…

- `as_tibble(MASS::birthwt)` is the real data (we call it with `MASS::`
  so that MASS does not hide `select()`, Lesson 23).
- `factor(..., labels = ...)` turns the 0/1 codes into readable words,
  so that plots show “Smoker” and not “1”.
- Pounds to kilograms: multiply by 0.4536; grams to kilograms: divide by
  1000. For a 130-pound mother, 130 × 0.4536 = 59.0 kg.

### 3.2 The empty canvas

``` r
ggplot(data = bwt, mapping = aes(x = mother_weight_kg, y = birth_weight_kg))
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/canvas-1.png)<!-- -->

**What it does:** `ggplot()` sets up the canvas and the **map**: x is
the mother’s weight, y the baby’s weight. The result is an empty grid
with axes: R knows the ranges but has not been told **how** to draw
anything.

### 3.3 Adding points: `geom_point()`

``` r
ggplot(bwt, aes(x = mother_weight_kg, y = birth_weight_kg)) +
  geom_point()
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/scatter-1.png)<!-- -->

**How to read the plot:** each dot is **one baby**. A dot’s horizontal
position is her mother’s weight and its height is her own birth weight.
The cloud rises only very slightly to the right: heavier mothers have
slightly heavier babies, but the spread is very wide. Four mothers above
100 kg stand out at the far right.

### 3.4 Aesthetics: mapping a column vs setting a fixed value

``` r
ggplot(bwt, aes(x = mother_weight_kg, y = birth_weight_kg, colour = smoke)) +
  geom_point(size = 2.5)
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/colour-mapped-1.png)<!-- -->

``` r
ggplot(bwt, aes(x = mother_weight_kg, y = birth_weight_kg)) +
  geom_point(colour = "steelblue", size = 2.5)
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/colour-fixed-1.png)<!-- -->

This is the most important rule in ggplot2:

- **Inside `aes()`**: the colour **depends on a column** (here `smoke`),
  so ggplot2 picks one colour per group and draws a legend.
- **Outside `aes()`**: one **fixed** colour for every point, no legend.

A common mistake is `aes(colour = "blue")`: it does not make points
blue; it makes a legend with a single entry called “blue”.

### 3.5 Overplotting: when points hide each other

``` r
ggplot(bwt, aes(x = mother_weight_kg, y = birth_weight_kg, colour = smoke)) +
  geom_point(size = 2.5, alpha = 0.6)
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/alpha-1.png)<!-- -->

`alpha` is transparency (0 invisible, 1 solid). With 0.6, two points on
top of each other look darker, so crowded regions are visible.

### 3.6 Adding a trend line: `geom_smooth()`

``` r
ggplot(bwt, aes(x = mother_weight_kg, y = birth_weight_kg)) +
  geom_point(colour = "grey50") +
  geom_smooth(method = "lm", se = TRUE, colour = "firebrick")
```

    ## `geom_smooth()` using formula = 'y ~ x'

![](L32-first-plots-with-ggplot2_files/figure-gfm/smooth-1.png)<!-- -->

- `method = "lm"` draws a straight line (a linear model, fitted by least
  squares).
- `se = TRUE` adds the shaded band: the uncertainty about where the line
  really is.

Let us check the slope with a calculation instead of just trusting the
picture:

``` r
fit <- lm(birth_weight_kg ~ mother_weight_kg, data = bwt)
round(coef(fit), 4)
```

    ##      (Intercept) mother_weight_kg 
    ##           2.3696           0.0098

**How to read it:** the slope is about 0.0098 kg per kg, so a mother who
is 10 kg heavier has a baby about **0.1 kg (about 100 g)** heavier on
average. Small next to the baby-to-baby spread of about 0.73 kg (729 g),
which is exactly why the dots look so scattered.

### 3.7 One layer, two groups

``` r
ggplot(bwt, aes(x = mother_weight_kg, y = birth_weight_kg, colour = smoke)) +
  geom_point(alpha = 0.6) +
  geom_smooth(method = "lm", se = FALSE)
```

    ## `geom_smooth()` using formula = 'y ~ x'

![](L32-first-plots-with-ggplot2_files/figure-gfm/smooth-groups-1.png)<!-- -->

Because `colour = smoke` was placed in the main `aes()`, **every layer
inherits it**, so `geom_smooth()` draws **one line per group**. If you
put `colour = smoke` inside `geom_point(aes(...))` instead, only the
points would be coloured and you would get a single line.

**How to read the plot:** the non-smokers’ line sits above the smokers’
line along the whole range. At a mother’s weight of 60 kg the two fitted
lines predict about 3.06 kg for non-smokers and 2.78 kg for smokers: a
gap of about 0.28 kg (280 g), matching the group means from Lesson 26
(3056 g against 2772 g). The slopes differ a little (0.0119 against
0.0065 kg per kg), but with 74 smokers the smokers’ line is much less
certain; this is a picture, not yet a test.

### 3.8 One variable: histogram

``` r
ggplot(bwt, aes(x = birth_weight_kg)) +
  geom_histogram(binwidth = 0.25, fill = "steelblue", colour = "white")
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/histogram-1.png)<!-- -->

A histogram cuts the x axis into **bins** (here each 0.25 kg wide) and
draws a bar as tall as the number of babies in each bin. We gave only
`x`: the height (`y`) is **computed by ggplot2** by counting. The
vertical line at 2.5 kg is the “low birth weight” cut-off:

``` r
ggplot(bwt, aes(x = birth_weight_kg)) +
  geom_histogram(binwidth = 0.25, fill = "steelblue", colour = "white") +
  geom_vline(xintercept = 2.5, linetype = "dashed", colour = "firebrick")
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/histogram-line-1.png)<!-- -->

**Check by counting:** 59 of the 189 babies (31.2%) weigh under 2.5 kg,
so about **one in three** babies in this hospital sample is to the left
of the dashed line.

``` r
sum(bwt$birth_weight_kg < 2.5)
```

    ## [1] 59

``` r
round(100 * mean(bwt$birth_weight_kg < 2.5), 1)
```

    ## [1] 31.2

### 3.9 One categorical variable: bar chart

``` r
ggplot(bwt, aes(x = smoke)) +
  geom_bar(fill = "steelblue")
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/bar-1.png)<!-- -->

`geom_bar()` counts rows in each category: 115 non-smokers and 74
smokers. If you already have a table of counts, use `geom_col()` with
the counts as `y`:

``` r
bwt |>
  count(smoke) |>
  ggplot(aes(x = smoke, y = n)) +
  geom_col(fill = "steelblue")
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/col-1.png)<!-- -->

Notice the pipe sending the counted table into `ggplot()`, and the `+`
joining layers: the two plus-and-pipe habits sit happily together.

### 3.10 Titles and labels: `labs()`

``` r
ggplot(bwt, aes(x = mother_weight_kg, y = birth_weight_kg, colour = smoke)) +
  geom_point(alpha = 0.6) +
  labs(
    title    = "Heavier mothers have slightly heavier babies",
    subtitle = "Baystate Medical Center, 189 births",
    x        = "Mother's weight before pregnancy (kg)",
    y        = "Birth weight (kg)",
    colour   = "Smoking in pregnancy",
    caption  = "Data: MASS::birthwt"
  )
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/labs-1.png)<!-- -->

A good plot **tells its message in the title** and puts **units on the
axes**. `colour = "..."` inside `labs()` renames the legend title.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `Error: Cannot add ggproto objects together` or `could not find function "+"` style errors | A `+` is at the **start** of a line instead of the end | Put `+` at the end of the previous line |
| `object 'xyz' not found` | The column name is misspelt or you forgot `data` | Check `names(data)` |
| A legend with one entry “blue” | The colour was put inside `aes()` | Move fixed colours **outside** `aes()` |
| `Removed 3 rows containing missing values` | `NA` values cannot be drawn | Read the warning: it is telling you how many points are missing |
| A histogram looks different with a different `binwidth` | Bin choice changes the picture | Try two or three widths before deciding |
| `stat_bin() using bins = 30` message | No `binwidth` was given | Set `binwidth` yourself |

------------------------------------------------------------------------

## 5. Practice

1.  Draw a scatter plot of **mother’s age** (`age`, x) and **birth
    weight** in kg (y), coloured by `smoke`.
2.  Draw a histogram of the mother’s age with a bin width of 2 years.
3.  Make a bar chart of the number of babies by `race`.
4.  Add a straight trend line to question 1 and give the plot a title,
    axis labels with units and a caption.

<details>

<summary>

Show answers
</summary>

``` r
# 1
ggplot(bwt, aes(x = age, y = birth_weight_kg, colour = smoke)) +
  geom_point(alpha = 0.6)
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/answers-1.png)<!-- -->

``` r
# 2
ggplot(bwt, aes(x = age)) +
  geom_histogram(binwidth = 2, fill = "steelblue", colour = "white")
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/answers-2.png)<!-- -->

``` r
# 3
ggplot(bwt, aes(x = race)) +
  geom_bar(fill = "steelblue")
```

![](L32-first-plots-with-ggplot2_files/figure-gfm/answers-3.png)<!-- -->

``` r
# 4
ggplot(bwt, aes(x = age, y = birth_weight_kg)) +
  geom_point(alpha = 0.6, colour = "grey40") +
  geom_smooth(method = "lm", colour = "firebrick") +
  labs(title = "Mother's age and birth weight",
       x = "Mother's age (years)", y = "Birth weight (kg)",
       caption = "Data: MASS::birthwt")
```

    ## `geom_smooth()` using formula = 'y ~ x'

![](L32-first-plots-with-ggplot2_files/figure-gfm/answers-4.png)<!-- -->

</details>

------------------------------------------------------------------------

## 6. Recap

- A ggplot is **data + aesthetics + geoms + extras**, joined with `+`.
- Inside `aes()` a column controls the look; outside `aes()` you set one
  fixed value.
- `geom_point()` for two numbers, `geom_histogram()` for one number,
  `geom_bar()` for counts of categories, `geom_smooth()` for a trend.
- Use `alpha` for crowded points and `labs()` for a message-bearing
  title and axes with units.
- Always check a picture with a number, for example the slope or a
  count.

## 7. What comes next

In **Lesson 33** we compare groups properly: boxplots, violin plots,
density curves and bars with error bars, using the same hospital data
and the TB notifications.

**My own idea for you:** take one plot from your own work and write the
sentence that should be its **title** before you draw it. If you cannot
state the message in one sentence, the plot is not ready, and your
reader will not find the message either.
