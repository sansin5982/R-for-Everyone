Lesson 37: Dates and Times with lubridate
================
Dr. Sandeep Kumar Singh

> **The real question for today:** The `MASS::Aids2` table holds **2843
> patients** diagnosed with AIDS in four Australian states between 1982
> and 1991. Each patient has a date of diagnosis and a date of death or
> last follow-up. How long did people live after diagnosis? How many
> were diagnosed in each year and each month? And what mistakes do dates
> make easy?

------------------------------------------------------------------------

## 1. Why this lesson matters

Dates are the quietest source of errors in health data. `"03/04/2026"`
is 3 April in India and the UK and 4 March in the USA. A date typed as
text cannot be sorted or subtracted. A date stored as a **number** (days
since some starting day) looks harmless until you realise that two
programs chose **different starting days**. Almost every study needs
dates: time to event, age at diagnosis, waiting times, trends by year or
month.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 A date is a number wearing a label

Imagine a long wall calendar where every day has a **running number**. R
counts the days from **1 January 1970** (day 0). Day 1 is 2 January 1970
and day −1 is 31 December 1969. A `Date` is that number plus a label
that tells R to print it as `"2026-12-14"`. Because it is a number you
can add, subtract and compare dates; because it has a label, it prints
readably.

### 2.2 Other programs count from other days

Excel on Windows starts at 1900, Stata and SAS start at 1960, R at 1970.
A file may give you just `10905`. Is it days from 1960 or from 1970? The
**origin** (starting day) decides the date. Our AIDS data count from 1
January 1960, so we must tell R.

### 2.3 The `lubridate` toolbox

| Job | Functions |
|----|----|
| Turn text into dates | `ymd()`, `dmy()`, `mdy()`, `ymd_hms()` |
| Turn numbers into dates | `as_date(x, origin = ...)` |
| Take a date apart | `year()`, `month()`, `day()`, `wday()`, `quarter()` |
| Round to a period | `floor_date()`, `ceiling_date()` |
| Time between dates | subtraction, `interval()`, `days()`, `months()` |
| Print a date your way | `format()` |

The letters in `ymd` mean the **order** in which year, month and day
appear in your text. `dmy("14/12/2026")` reads day first.

------------------------------------------------------------------------

## 3. The code, line by line

### 3.1 The data and the origin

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
head(aids, 4)
```

    ## # A tibble: 4 × 7
    ##   state sex    diag death status T.categ   age
    ##   <fct> <fct> <int> <int> <fct>  <fct>   <int>
    ## 1 NSW   M     10905 11081 D      hs         35
    ## 2 NSW   M     11029 11096 D      hs         53
    ## 3 NSW   M      9551  9983 D      hs         42
    ## 4 NSW   M      9577  9654 D      haem       44

**A note on honesty about the data:** the owners of these data added a
small random shift (“jitter”) to protect patient confidentiality, and
the MASS help page says so. The dates are therefore real in structure
but slightly altered, so use this table to **learn**, not to report
epidemiological facts about Australia. (`state` groups NSW with the ACT,
and puts WA, SA, NT and TAS in “Other”.)

`diag` is the date of diagnosis and `death` the date of death **or** of
last follow-up, both stored as integers. `status` is `D` (died) or `A`
(still alive at the end of the study).

``` r
as.numeric(as_date("1960-01-01"))       # day number of 1 Jan 1960 in R's calendar
```

    ## [1] -3653

``` r
as_date(10905, origin = "1960-01-01")   # the first patient, correct
```

    ## [1] "1989-11-09"

``` r
as_date(10905)                          # the same number, WRONG origin
```

    ## [1] "1999-11-10"

R’s own origin is 1970, so 1 January 1960 is day **−3653** (3653 days
before day 0: ten years, with two leap days in 1964 and 1968). Reading
the number 10905 as days from 1960 gives **9 November 1989**; reading it
from 1970 gives **10 November 1999**, which is ten years (3653 days)
later and after the study ended. A date that looks possible can still be
wrong, so always check the **range** of the converted dates:

``` r
aids <- aids |>
  mutate(diag_date  = as_date(diag,  origin = "1960-01-01"),
         death_date = as_date(death, origin = "1960-01-01"))

range(aids$diag_date)
```

    ## [1] "1982-09-24" "1991-06-30"

``` r
range(aids$death_date)
```

    ## [1] "1983-03-10" "1991-07-01"

Diagnoses run from **24 September 1982 to 30 June 1991**, and the last
follow-up date is **1 July 1991**: the study window of a 1991 report. If
the range had ended in 2001 we would know the origin was wrong.

### 3.2 Turning text into dates: `ymd()`, `dmy()`, `mdy()`

The same day, written four ways:

``` r
dmy("14/12/2026")
```

    ## [1] "2026-12-14"

``` r
mdy("12/14/2026")
```

    ## [1] "2026-12-14"

``` r
ymd("20261214")
```

    ## [1] "2026-12-14"

``` r
dmy("14 Dec 2026")
```

    ## [1] "2026-12-14"

All four print `2026-12-14`. The function name tells R **the order**; R
copes with the separators (`/`, `-`, space) and with month names on its
own. The danger is the **ambiguous** date:

``` r
dmy("03/04/2026")
```

    ## [1] "2026-04-03"

``` r
mdy("03/04/2026")
```

    ## [1] "2026-03-04"

One text, two different dates (3 April or 4 March). `lubridate` cannot
know which you meant. Decide the order from the **source** of the data
(a hospital in India usually writes day first), check a date with a day
above 12 (`"25/03/2026"` can only be day first), and **write down** the
decision.

``` r
dmy("31/02/2026")
```

    ## Warning: 1 failed to parse.

    ## [1] NA

A date that does not exist (31 February) becomes `NA` with a warning
“failed to parse”. That warning is useful: **count the `NA`s** after
parsing, as you did with `str_match()` in Lesson 36.

Times and time zones work the same way:

``` r
ymd_hms("2026-12-14 14:13:00", tz = "Asia/Kolkata")
```

    ## [1] "2026-12-14 14:13:00 IST"

`ymd_hms()` reads year-month-day hour-minute-second; `tz` is the time
zone (Indian Standard Time is `"Asia/Kolkata"`). A time without a zone
is read as UTC, so for events that cross time zones (international
multi-site trials) always give the zone.

### 3.3 Printing a date your way: `format()`

``` r
d <- as_date("2026-12-14")

format(d, "%d %B %Y")
```

    ## [1] "14 December 2026"

``` r
format(d, "%A")
```

    ## [1] "Monday"

``` r
format(d, "%b %Y")
```

    ## [1] "Dec 2026"

`format()` uses codes: `%d` day, `%m` month number, `%B` full month
name, `%b` short month name, `%Y` four-digit year, `%y` two-digit year,
`%A` weekday name. The result is **text**, to be used for labels and
reports; keep the real `Date` for calculations.

### 3.4 Taking dates apart: `year()`, `month()`, `wday()`

``` r
aids <- aids |>
  mutate(diag_year  = year(diag_date),
         diag_month = month(diag_date, label = TRUE),
         diag_wday  = wday(diag_date, label = TRUE))

aids |> count(diag_year)
```

    ## # A tibble: 10 × 2
    ##    diag_year     n
    ##        <dbl> <int>
    ##  1      1982     1
    ##  2      1983     6
    ##  3      1984    48
    ##  4      1985   126
    ##  5      1986   226
    ##  6      1987   376
    ##  7      1988   528
    ##  8      1989   575
    ##  9      1990   630
    ## 10      1991   327

**How to read the output:** only 1 diagnosis in 1982 (the study starts
in September 1982) and 6 in 1983, then the yearly numbers rise to 630 in
1990. The 1991 figure (327) looks like a fall but it is **half a year**:
the data end on 30 June. A common mistake is to read a partial last year
as a drop. Always check how much of the last period you have.

``` r
aids |> count(diag_wday)
```

    ## # A tibble: 7 × 2
    ##   diag_wday     n
    ##   <ord>     <int>
    ## 1 Sun         370
    ## 2 Mon         424
    ## 3 Tue         433
    ## 4 Wed         395
    ## 5 Thu         416
    ## 6 Fri         405
    ## 7 Sat         400

Diagnoses are spread over all weekdays (about 370 on Sundays and 420 to
430 on Mondays and Tuesdays), a little lower on Sundays when clinics are
closed. Unexpected weekday patterns in a date column are a sign that
dates are **registration** dates rather than **event** dates.

### 3.5 Date arithmetic: how long between two dates?

``` r
aids$death_date[1] - aids$diag_date[1]
```

    ## Time difference of 176 days

Subtracting two dates gives a **difference in days** (class `difftime`).
For calculations turn it into a plain number:

``` r
aids <- aids |>
  mutate(days  = as.numeric(death_date - diag_date),
         years = days / 365.25)

aids |>
  group_by(status) |>
  summarise(n = n(),
            median_days = median(days),
            mean_days   = round(mean(days)),
            shortest    = min(days),
            longest     = max(days),
            .groups = "drop")
```

    ## # A tibble: 2 × 6
    ##   status     n median_days mean_days shortest longest
    ##   <fct>  <int>       <dbl>     <dbl>    <dbl>   <dbl>
    ## 1 A       1082         361       482        0    2470
    ## 2 D       1761         299       359        0    2252

(We divide by **365.25**, the average length of a year including leap
years, to get years.)

**Read the two rows differently.**

- Patients with status `D` **died**: their `days` is the time from
  diagnosis to **death**. The median is **299 days**, about 9.8 months.
- Patients with status `A` were **still alive** at the end of the study:
  their `days` is only the time **observed so far** (diagnosis to 1 July
  1991), not their survival. Their median (361 days) is not a survival
  time and must **not** be averaged together with the deaths.

This difference, between “the event happened” and “we stopped watching”,
is called **censoring**. We do not need survival analysis in this
course; we just need the habit of asking, for every `date2 − date1`,
**what does date2 mean?**

``` r
aids |>
  filter(status == "D") |>
  summarise(n = n(),
            median_days = median(days),
            q1 = quantile(days, 0.25),
            q3 = quantile(days, 0.75))
```

    ## # A tibble: 1 × 4
    ##       n median_days    q1    q3
    ##   <int>       <dbl> <dbl> <dbl>
    ## 1  1761         299   109   537

Among the 1761 patients who died, half died within 299 days of
diagnosis, a quarter within 109 days and three-quarters within 537 days
(about 1.5 years).

A data-quality check on dates is always worth a line:

``` r
sum(aids$days < 0)     # death before diagnosis? impossible
```

    ## [1] 0

``` r
sum(aids$days == 0)    # same-day diagnosis and death or follow-up
```

    ## [1] 29

None is negative, which is reassuring; 29 patients have 0 days
(diagnosed and died, or last seen, on the same day: probably diagnosed
at death). A negative number would mean a typing error in one of the
dates.

### 3.6 Counting events by period: `floor_date()`

``` r
monthly <- aids |>
  mutate(month_start = floor_date(diag_date, "month")) |>
  count(month_start)

head(monthly, 4)
```

    ## # A tibble: 4 × 2
    ##   month_start     n
    ##   <date>      <int>
    ## 1 1982-09-01      1
    ## 2 1983-04-01      1
    ## 3 1983-07-01      1
    ## 4 1983-11-01      3

`floor_date(date, "month")` moves every date back to the **first day of
its month**, so all dates in one month become the same value and can be
counted. Other units are `"week"`, `"quarter"` and `"year"`.

Look at the first rows: September 1982, then **April 1983**. The months
in between are missing, because `count()` only lists months that **have
at least one case**; a month with no case has no row at all. (This is
the “absent row” problem of Lesson 30.) Before plotting, `complete()`
puts the empty months back with a count of zero:

``` r
all_months <- seq(min(monthly$month_start), max(monthly$month_start), by = "month")

monthly <- monthly |>
  complete(month_start = all_months, fill = list(n = 0))

nrow(monthly)
```

    ## [1] 106

``` r
sum(monthly$n == 0)
```

    ## [1] 12

The study covers 106 months, and 12 of them had **no** diagnosis (all
between October 1982 and March 1984). (Here `seq(..., by = "month")` is
safe because every date is the **first** of a month, which exists in
every month.)

``` r
ggplot(monthly, aes(x = month_start, y = n)) +
  geom_line(colour = "firebrick", linewidth = 0.9) +
  labs(x = NULL, y = "AIDS diagnoses per month",
       title = "AIDS diagnoses in four Australian states, 1982 to 1991",
       caption = "Data: MASS::Aids2. Months with no diagnosis are drawn as zero.")
```

![](L37-dates-and-times-with-lubridate_files/figure-gfm/monthly-plot-1.png)<!-- -->

**How to read the plot:** the curve climbs from a few cases a month in
1984 (4.4 on average, at most 10) to a plateau of about **50 to 60 a
month** from 1989 on (in 1990 the monthly count ranged from 42 to 61,
averaging 52.5). The data end on 30 June 1991, so the last point is a
full month; it is only the **yearly** count of 1991 that covers half a
year. A date axis shows labels such as `1985`, `1990`;
`scale_x_date(date_breaks = "2 years", date_labels = "%Y")` controls
them.

### 3.7 Rates and shares need the right denominator

``` r
aids |>
  group_by(diag_year) |>
  summarise(n = n(),
            died = sum(status == "D"),
            percent_died = round(100 * died / n, 1),
            .groups = "drop")
```

    ## # A tibble: 10 × 4
    ##    diag_year     n  died percent_died
    ##        <dbl> <int> <int>        <dbl>
    ##  1      1982     1     1        100  
    ##  2      1983     6     6        100  
    ##  3      1984    48    46         95.8
    ##  4      1985   126   118         93.7
    ##  5      1986   226   209         92.5
    ##  6      1987   376   346         92  
    ##  7      1988   528   425         80.5
    ##  8      1989   575   372         64.7
    ##  9      1990   630   207         32.9
    ## 10      1991   327    31          9.5

The percentage who died falls from 100% (1982, 1983) and 92% (1987) to
**9.5% for people diagnosed in 1991**. That does **not** mean the
disease became harmless: patients diagnosed in 1991 had at most six
months of follow-up, while those diagnosed in 1986 had five years or
more. Counts of events depend on **how long people were watched**. It is
the same logic as comparing TB notifications in Lesson 29: ask what each
number had a chance to include.

### 3.8 Moving dates: `days()`, `months()` and a famous trap

``` r
last <- as_date("1991-06-30")

last - days(90)
```

    ## [1] "1991-04-01"

``` r
last %m+% months(1)
```

    ## [1] "1991-07-30"

`days(90)` and `months(1)` are **periods** (lengths of time) that you
add to a date. For months there is a trap because months have different
lengths:

``` r
jan31 <- as_date("1991-01-31")

jan31 + months(1)        # there is no 31 February
```

    ## [1] NA

``` r
jan31 %m+% months(1)     # rolls back to the last day of February
```

    ## [1] "1991-02-28"

``` r
seq(jan31, by = "month", length.out = 4)
```

    ## [1] "1991-01-31" "1991-03-03" "1991-03-31" "1991-05-01"

`jan31 + months(1)` gives `NA` (31 February does not exist). The
operator `%m+%` (“add months safely”) returns **28 February**. And
`seq(..., by = "month")` from the 31st **skips** to 3 March, 31 March, 1
May. If you need month-by-month dates, build them from the **first of
the month** (`floor_date()`), which exists in every month.

### 3.9 Time between two dates in years or months: `interval()`

``` r
start <- as_date("1985-01-15")
end   <- as_date("1991-06-30")

interval(start, end) / years(1)
```

    ## [1] 6.454795

``` r
interval(start, end) / months(1)
```

    ## [1] 77.5

`interval(start, end)` is the **exact** stretch between two dates.
Dividing by `years(1)` or `months(1)` gives the length in those units:
6.45 years or 77.5 months. Use this for **ages** and **durations**,
rather than dividing days by 365 by hand when exactness matters.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| Dates ten years off | Wrong origin (1960, 1970, 1900) | `as_date(x, origin = "1960-01-01")` and check the range |
| `failed to parse` warning, `NA` dates | Date does not exist, or the wrong order function | Count `NA`s; check a few raw values; choose `dmy`/`mdy` correctly |
| `03/04` read as the wrong day | Ambiguous day/month order | Find a value with day above 12; confirm with the data owner |
| Dates sort alphabetically | They are still **text** | Convert with `ymd()` etc. before `arrange()` |
| `Error: Incompatible types` when subtracting | One side is text | Convert both sides to `Date` |
| `difftime` printed with “days” in tables | Class is `difftime` | `as.numeric()` before summarising |
| A fall in the last year or month | Incomplete period | Check the range; drop or flag the last period |
| `NA` from `date + months(1)` | End-of-month trap | `%m+%` or start from the first of the month |
| Excel dates show as 44927 | Excel’s day counter | `as_date(x, origin = "1899-12-30")` |

------------------------------------------------------------------------

## 5. Practice

1.  Convert `"7 March 1988"` and `"1988-03-07"` and `"07/03/88"` (day
    first) to dates. Do all three give the same date?
2.  How many patients were diagnosed in each **quarter** of 1990? (Use
    `floor_date(diag_date, "quarter")`.)
3.  Among those who died (`status == "D"`), what percentage died within
    **one year** (365 days) of diagnosis?
4.  Which **month of the year** (January to December) has the most
    diagnoses, ignoring the year? Is the difference large?

<details>

<summary>

Show answers
</summary>

``` r
# 1
c(dmy("7 March 1988"), ymd("1988-03-07"), dmy("07/03/88"))
```

    ## [1] "1988-03-07" "1988-03-07" "1988-03-07"

``` r
# 2
aids |>
  filter(diag_year == 1990) |>
  count(quarter = floor_date(diag_date, "quarter"))
```

    ## # A tibble: 4 × 2
    ##   quarter        n
    ##   <date>     <int>
    ## 1 1990-01-01   153
    ## 2 1990-04-01   149
    ## 3 1990-07-01   154
    ## 4 1990-10-01   174

``` r
# 3
aids |>
  filter(status == "D") |>
  summarise(percent_within_1yr = round(100 * mean(days <= 365), 1))
```

    ## # A tibble: 1 × 1
    ##   percent_within_1yr
    ##                <dbl>
    ## 1                 58

``` r
# 4
aids |> count(diag_month)
```

    ## # A tibble: 12 × 2
    ##    diag_month     n
    ##    <ord>      <int>
    ##  1 Jan          245
    ##  2 Feb          226
    ##  3 Mar          259
    ##  4 Apr          259
    ##  5 May          243
    ##  6 Jun          246
    ##  7 Jul          211
    ##  8 Aug          220
    ##  9 Sep          234
    ## 10 Oct          218
    ## 11 Nov          229
    ## 12 Dec          253

For question 4, March and April (259 each) are the highest and July
(211) the lowest: about 20% fewer. A modest difference like this can
come from chance and from reporting practice; it does not by itself show
a seasonal pattern of infection, because AIDS diagnoses followed
infections acquired years earlier.

</details>

------------------------------------------------------------------------

## 6. Recap

- A `Date` is a number of days from an **origin** (R: 1970, Stata and
  SAS: 1960, Excel: 1899/1900). Always check the **range** after
  converting.
- `ymd()`, `dmy()`, `mdy()` turn text into dates; the letters are the
  order; ambiguous `03/04` needs a decision; impossible dates become
  `NA`.
- `year()`, `month()`, `wday()` take a date apart; `floor_date()` rounds
  to a period for counting; `format()` prints a date as text.
- Subtracting dates gives days (`as.numeric()` it); ask what each end
  means: death, or just the end of follow-up (censoring).
- Beware partial last periods, unequal follow-up, and end-of-month
  arithmetic (`%m+%`).

## 7. What comes next

Many columns in our data are not numbers or dates but **categories**
(state, sex, transmission category). In **Lesson 38** we learn how R
stores categories as **factors**, and how `forcats` reorders, merges and
cleans them so tables and plots come out the way you want.

**My own idea for you:** for every study you handle, write a one-line
“date dictionary” at the top of your script: which column, what the date
**means** (diagnosis, registration, last follow-up), the origin or
format, and the first and last values. It takes a minute and prevents
most date mistakes.
