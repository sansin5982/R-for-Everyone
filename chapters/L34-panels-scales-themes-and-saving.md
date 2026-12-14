Lesson 34: Panels, Scales, Themes and Saving Plots
================
Dr. Sandeep Kumar Singh

**Level:** Intermediate · **Module 8:** Importing data and plotting ·
**Time:** about 55 minutes

> **The real question for today:** How did the reported tuberculosis
> (TB) rate change between 1995 and 2012 in India, Brazil, Denmark and
> South Africa, when their levels differ by a factor of 100? One plot
> cannot show a rate of 2 and a rate of 276 clearly at the same time. We
> need **panels, scales and a clean style**, and then we must **save**
> the figure for a paper.

------------------------------------------------------------------------

## 1. Why this lesson matters

A default ggplot is a good draft. A figure in a paper, a thesis or a
slide needs more: readable panels, sensible axes, colours that work for
colour-blind readers and for black-and-white printing, text large enough
to read after the figure is shrunk to a journal column, and a file in
the right format and size. This lesson turns drafts into finished
figures.

------------------------------------------------------------------------

## 2. The ideas, in plain words

| Idea | Everyday picture | ggplot2 tool |
|----|----|----|
| **Facets** | A photo album: the same kind of picture, one page per group | `facet_wrap()`, `facet_grid()` |
| **Scales** | The ruler and the colour key: how data values become positions and colours | `scale_x_...()`, `scale_y_...()`, `scale_colour_...()` |
| **Themes** | The paper and frame: background, grid, fonts | `theme_...()`, `theme()` |
| **Saving** | Printing the photo | `ggsave()` |

------------------------------------------------------------------------

## 3. The code, line by line

### 3.0 Packages this lesson needs (install once)

This lesson uses two packages beyond the tidyverse. If R says
`there is no package called 'patchwork'`, run this once in the Console:

``` r
install.packages(c("patchwork", "png"))
```

(`patchwork` joins plots; `png` lets us check the size of a saved
picture.)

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
countries <- c("India", "Brazil", "Denmark", "South Africa")

tb <- who2 |>
  pivot_longer(!c(country, year),
               names_to = c("diagnosis", "sex", "age"), names_sep = "_",
               values_to = "count", values_drop_na = TRUE) |>
  filter(diagnosis == "sp", country %in% countries) |>
  group_by(country, year) |>
  summarise(cases = sum(count), .groups = "drop") |>
  inner_join(population, by = c("country", "year")) |>
  mutate(rate = 100000 * cases / population)

tb |>
  group_by(country) |>
  summarise(first_year = min(year), last_year = max(year), n_years = n(),
            lowest = round(min(rate), 1), highest = round(max(rate), 1))
```

    ## # A tibble: 4 × 6
    ##   country      first_year last_year n_years lowest highest
    ##   <chr>             <dbl>     <dbl>   <int>  <dbl>   <dbl>
    ## 1 Brazil             1999      2012      14   19.4    46.1
    ## 2 Denmark            1995      2012      18    1.8     3.2
    ## 3 India              1995      2012      18    0.2    52.6
    ## 4 South Africa       1999      2012      14   21.8   276.

This is the work of Lessons 27 to 29 in one pipeline: reshape the WHO
table, sum smear-positive cases per country and year, join the
population, compute the rate per 100,000. Note that the **countries
report for different years** (Brazil and South Africa only from 1999),
and the rates range from 0.2 to 276.

### 3.2 A line plot over time

``` r
ggplot(tb, aes(x = year, y = rate, colour = country)) +
  geom_line(linewidth = 1) +
  geom_point()
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/line-1.png)<!-- -->

`geom_line()` joins the points of **each colour group** in order of x.
It shows the problem at once: South Africa fills the plot, and Denmark
(about 2 per 100,000) is a flat line at the bottom. We have three
solutions: panels, a log scale, or both.

### 3.3 Facets: one small plot per country

``` r
ggplot(tb, aes(x = year, y = rate)) +
  geom_line(linewidth = 1, colour = "steelblue") +
  geom_point(colour = "steelblue") +
  facet_wrap(~ country)
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/facet-1.png)<!-- -->

`facet_wrap(~ country)` (read “facet by country”) makes one panel per
country, all with the **same axes**. Now each country has its own space,
but Denmark is still flat because South Africa’s range forces the shared
y axis up to 276. So we let each panel have its **own** y axis:

``` r
ggplot(tb, aes(x = year, y = rate)) +
  geom_line(linewidth = 1, colour = "steelblue") +
  geom_point(colour = "steelblue") +
  facet_wrap(~ country, scales = "free_y", ncol = 2)
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/facet-free-1.png)<!-- -->

- `scales = "free_y"` lets every panel choose its own y range
  (`"free_x"` frees x, `"free"` frees both).
- `ncol = 2` arranges the panels in two columns.

**How to read it, and a warning.** Denmark’s rate drifts slowly from 2.4
(1995) to 1.9 (2012); India climbs from 0.2 to 50.9 because **reporting
expanded**, not because TB did (Lesson 29). With free scales a small
change in Denmark looks as dramatic as a large one in South Africa:
**always read the numbers on the axis** before you compare slopes
between panels.

### 3.4 A log scale: equal steps mean equal ratios

``` r
ggplot(tb, aes(x = year, y = rate, colour = country)) +
  geom_line(linewidth = 1) +
  scale_y_log10()
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/log-1.png)<!-- -->

On a log10 axis the gridlines are 1, 10, 100: **each step multiplies the
value by 10**. All four countries are now readable on one plot, and
steepness means **percent change per year** rather than absolute change.
India’s steep early rise is from 0.2 per 100,000 in 1995 to 18.5 in
2000, a ninety-fold increase in five years (a straight line this steep
on a log axis means very fast growth). Use a log scale when the values
span several powers of ten, and say so in the axis label.

### 3.5 Scales: breaks, limits and labels

``` r
ggplot(tb, aes(x = year, y = rate)) +
  geom_line(colour = "steelblue", linewidth = 1) +
  facet_wrap(~ country, scales = "free_y", ncol = 2) +
  scale_x_continuous(breaks = c(1995, 2005, 2012)) +
  scale_y_continuous(labels = scales::label_number(accuracy = 1)) +
  labs(x = NULL, y = "Smear-positive TB per 100,000")
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/scale-x-1.png)<!-- -->

- `scale_x_continuous(breaks = ...)` chooses exactly which ticks to
  show.
- `scales::label_number(accuracy = 1)` formats numbers without decimals
  (`scales` is installed with ggplot2; `scales::label_percent()` and
  `scales::label_comma()` are also very useful).
- To **zoom** without removing data, use
  `coord_cartesian(ylim = c(0, 60))`. By contrast `ylim()` or
  `scale_y_continuous(limits = ...)` **drops** points outside the
  limits, which changes smooth lines and statistics.

### 3.6 Colours that everybody can read

``` r
okabe_ito <- c("India" = "#E69F00", "Brazil" = "#009E73",
               "Denmark" = "#0072B2", "South Africa" = "#D55E00")

ggplot(tb, aes(x = year, y = rate, colour = country)) +
  geom_line(linewidth = 1) +
  scale_y_log10() +
  scale_colour_manual(values = okabe_ito)
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/colours-1.png)<!-- -->

`scale_colour_manual(values = ...)` assigns a colour to each group by
**name**, so India is the same colour in every figure of your paper. The
colours above are the Okabe-Ito set, designed to remain distinguishable
for people with the common types of colour blindness. For a **numeric**
variable use a continuous palette such as `scale_colour_viridis_c()`,
and for a **category** with many groups `scale_colour_viridis_d()`.

### 3.7 A second dataset: facets of a scatter plot, with an annotation

``` r
pima <- as_tibble(MASS::Pima.tr2) |>
  mutate(type = factor(type, levels = c("No", "Yes"),
                       labels = c("No diabetes", "Diabetes")))

pima |>
  group_by(type) |>
  summarise(n = n(), mean_bmi = round(mean(bmi, na.rm = TRUE), 1),
            mean_glucose = round(mean(glu), 1))
```

    ## # A tibble: 2 × 4
    ##   type            n mean_bmi mean_glucose
    ##   <fct>       <int>    <dbl>        <dbl>
    ## 1 No diabetes   194     30.7         113 
    ## 2 Diabetes      106     34.6         143.

``` r
ggplot(pima, aes(x = bmi, y = glu)) +
  geom_point(alpha = 0.6, colour = "grey30") +
  geom_smooth(method = "lm", colour = "firebrick") +
  geom_vline(xintercept = 30, linetype = "dashed") +
  annotate("text", x = 30.5, y = 215, label = "BMI 30", hjust = 0) +
  facet_wrap(~ type) +
  labs(x = "Body mass index (kg/m2)", y = "Plasma glucose (mg/dl)")
```

    ## `geom_smooth()` using formula = 'y ~ x'

    ## Warning: Removed 3 rows containing non-finite outside the scale range
    ## (`stat_smooth()`).

    ## Warning: Removed 3 rows containing missing values or values outside the scale range
    ## (`geom_point()`).

![](L34-panels-scales-themes-and-saving_files/figure-gfm/pima-plot-1.png)<!-- -->

**What each layer adds**

- `facet_wrap(~ type)`: the same scatter for women without and with
  diabetes.
- `geom_vline(xintercept = 30, ...)`: a dashed line at BMI 30, the usual
  cut-off for obesity.
- `annotate("text", x, y, label)` writes one label at a position in data
  units, in **every** panel.

R prints two warnings, `Removed 3 rows containing non-finite values` and
`Removed 3 rows containing missing values`: the three women with a
missing BMI cannot be used for the trend line or drawn as points. That
warning is the plot telling you **how many** observations it dropped,
which is why it should be read, not ignored.

**How to read the plot:** the women with diabetes are higher on the y
axis (mean glucose 143 against 113 mg/dl) and further right (mean BMI
34.6 against 30.7). Within each group the trend line rises only
slightly.

### 3.8 Themes: the look of the whole figure

``` r
base <- ggplot(tb, aes(x = year, y = rate, colour = country)) +
  geom_line(linewidth = 1) +
  scale_y_log10() +
  scale_colour_manual(values = okabe_ito) +
  labs(x = NULL, y = "Smear-positive TB per 100,000 (log scale)",
       colour = NULL)

base + theme_bw(base_size = 14)
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/theme-1.png)<!-- -->

`theme_bw()` gives a white background with a frame. Other complete
themes are `theme_minimal()`, `theme_classic()` and `theme_light()`; the
argument `base_size = 14` makes **all text** larger, which is the
quickest way to make a figure readable on a slide.

Individual details are changed with `theme()`:

``` r
base +
  theme_classic(base_size = 14) +
  theme(legend.position = "top",
        panel.grid.major.y = element_line(colour = "grey85"),
        axis.title = element_text(face = "bold"))
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/theme-custom-1.png)<!-- -->

- `legend.position = "top"` moves the legend (`"none"` removes it).
- `panel.grid.major.y = element_line(...)` adds light horizontal
  gridlines to an otherwise clean theme.
- `axis.title = element_text(face = "bold")` styles the axis titles.

### 3.9 Putting plots side by side with `patchwork`

``` r
library(patchwork)

p1 <- base + theme_classic(base_size = 12) + labs(title = "A. Log scale")

p2 <- ggplot(filter(tb, year == 2012),
             aes(x = fct_reorder(country, rate), y = rate, fill = country)) +
  geom_col() +
  scale_fill_manual(values = okabe_ito) +
  coord_flip() +
  theme_classic(base_size = 12) +
  labs(title = "B. Rate in 2012", x = NULL, y = "per 100,000") +
  guides(fill = "none")

p1 + p2
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/patchwork-1.png)<!-- -->

Store each plot in a **name**, then combine: `p1 + p2` puts them side by
side, `p1 / p2` stacks them, and `plot_annotation(tag_levels = "A")`
adds panel letters automatically. (Here we typed “A.” and “B.” in the
titles to keep the code simple.) Panel B is the 2012 snapshot of the
same data: South Africa 229, India 50.9, Brazil 20.2 and Denmark 1.9 per
100,000.

### 3.10 Saving: `ggsave()`

``` r
out <- file.path(tempdir(), "tb_four_countries.png")

ggsave(out, plot = p1 + p2, width = 9, height = 4, units = "in", dpi = 300)

file.exists(out)
```

    ## [1] TRUE

``` r
dim(png::readPNG(out))[1:2]
```

    ## [1] 1200 2700

- `ggsave(filename, plot, width, height, units, dpi)`: the **extension
  decides the format**: `.png` for slides and the web, `.pdf` or `.svg`
  (vector, never blurry) for papers, `.tiff` when a journal asks for it.
- **Size in inches and resolution in dpi (dots per inch)** work
  together: pixels = inches × dpi. Here 9 × 300 = 2700 pixels wide and 4
  × 300 = 1200 pixels high, exactly what R reports (height first, then
  width).
- Journals usually ask for 300 to 600 dpi and a width of about 3.5
  inches (one column) or 7 inches (two columns). Set `width` to that,
  and choose `base_size` so the text is about 8 to 10 points at the
  final size.
- Without `plot =`, `ggsave()` saves **the last plot you drew**. Passing
  the plot explicitly is safer in scripts.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| Facets in the wrong order | Factor levels | Set `factor(levels = ...)` or use `fct_reorder()` |
| `Removed n rows containing missing values` | `NA` or data outside scale limits | Check `sum(is.na(x))`; use `coord_cartesian()` to zoom without dropping |
| `Discrete value supplied to continuous scale` | You used `scale_x_continuous()` on a categorical axis | Use `scale_x_discrete()` |
| `Continuous value supplied to discrete scale` | Reverse of above, often a numeric 0/1 column used as colour | Convert with `factor()` |
| Log scale error with zero values | `log(0)` does not exist | Check for zeros; add a small constant only if you can justify it |
| Saved file looks different from the screen | The device size differs | Set `width`, `height` and `base_size` in `ggsave()` and the theme |
| Text unreadable in the paper | `base_size` too small for the final size | Increase `base_size` (12 to 14) or reduce `width` |
| Legend labels use column names | Not renamed | `labs(colour = "...")` or `scale_colour_manual(name = ...)` |

------------------------------------------------------------------------

## 5. Practice

1.  Facet the Pima scatter plot (BMI against glucose) by **diabetes
    status** and by **age group** (`age < 40` and `age >= 40`) using
    `facet_grid(rows = vars(type), cols = vars(older))`.
2.  Redraw the four-country TB plot with `theme_minimal()`, the legend
    at the bottom and a title that states the finding in a sentence.
3.  Using `coord_cartesian()`, zoom the **India** line to 1995 to 2000.
4.  Save plot 2 as a PDF 7 inches wide and 4 inches high, and check that
    the file exists.

<details>

<summary>

Show answers
</summary>

``` r
# 1
pima |>
  mutate(older = if_else(age >= 40, "40 and older", "Under 40")) |>
  ggplot(aes(x = bmi, y = glu)) +
  geom_point(alpha = 0.6) +
  facet_grid(rows = vars(type), cols = vars(older))
```

    ## Warning: Removed 3 rows containing missing values or values outside the scale range
    ## (`geom_point()`).

![](L34-panels-scales-themes-and-saving_files/figure-gfm/answers-1.png)<!-- -->

``` r
# 2
plot2 <- base +
  theme_minimal(base_size = 13) +
  theme(legend.position = "bottom") +
  labs(title = "Reported TB rates differ 100-fold between countries")
plot2
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/answers-2.png)<!-- -->

``` r
# 3
tb |>
  filter(country == "India") |>
  ggplot(aes(x = year, y = rate)) +
  geom_line(colour = "steelblue") +
  coord_cartesian(xlim = c(1995, 2000))
```

![](L34-panels-scales-themes-and-saving_files/figure-gfm/answers-3.png)<!-- -->

``` r
# 4
out_pdf <- file.path(tempdir(), "plot2.pdf")
ggsave(out_pdf, plot2, width = 7, height = 4)
file.exists(out_pdf)
```

    ## [1] TRUE

</details>

------------------------------------------------------------------------

## 6. Recap

- `facet_wrap(~ group)` and `facet_grid()` split a plot into panels;
  free scales help the shape but can mislead, so read the axis numbers.
- A **log scale** shows ratios across several powers of ten; say so in
  the label.
- Scales control breaks, labels, limits and colours; `coord_cartesian()`
  zooms without dropping data.
- Use colour-blind-safe palettes (Okabe-Ito, viridis) and name colours
  by group.
- `theme_*()` sets the whole look and `base_size` the text size;
  `theme()` adjusts details.
- `patchwork` combines named plots with `+` and `/`; `ggsave()` sets the
  format by extension and the size by inches and dpi.

## 7. What comes next

That completes the plotting module. Your data can now go **in** from any
file, be reshaped, joined, summarised and **drawn**. In the next module
we work on the types of data that cause the most silent errors in real
studies: **text, dates and factors**.

**My own idea for you:** take the one figure you are most proud of from
your own papers and redraw it in R with a named colour for every group,
a `base_size` that survives shrinking to one column and a vector PDF.
Then keep that script as your **figure template**: next time you only
change the data and the labels.
