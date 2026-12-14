Lesson 31: Importing and Exporting Data (CSV, Excel, Text, Stata, JSON,
RDS)
================
Dr. Sandeep Kumar Singh

**Level:** Intermediate · **Module 8:** Importing data and plotting ·
**Time:** about 60 minutes

> **The real question for today:** Data never arrives inside R. It
> arrives as a **file**: a CSV from a colleague, an Excel sheet from a
> clinic, a Stata file from a survey, a JSON file from a web service.
> How do we bring each of them into R **correctly**, check that nothing
> was damaged on the way in, and save our own results back out?

------------------------------------------------------------------------

## 1. Why this lesson matters

Most analysis mistakes are made **before** the analysis: a column of
numbers read as text, a decimal comma read as a full stop, a title row
read as data, a `9999` read as a real age. Reading a file is not a
technical detail; it is the first step of the analysis, and it deserves
care and a check.

In this lesson we will use the real data from earlier lessons (the
Baystate birth-weight study and the Pima women), save them in **seven
different file types**, and read each one back, exactly as you would
receive them from other people.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 Where is the file? Paths and the working directory

Think of the computer as a big **library**. A file is a book. To fetch
it, R needs its **address**:

- An **absolute path** is the full street address:
  `C:/Users/Sandeep/data/births.csv` (Windows) or
  `/home/sandeep/data/births.csv` (Linux, Mac). It works from anywhere,
  but only on **your** computer.
- A **relative path** is directions from where you are standing:
  `data/births.csv` means “from here, go into the folder `data` and take
  `births.csv`”. It also works on your colleague’s computer, as long as
  the folder structure is the same.

“Where you are standing” is called the **working directory**. Almost all
“file not found” errors are simply R looking in the wrong place.

### 2.2 Which file type, which function?

| File you receive | Typical extension | Function (package) |
|----|----|----|
| Comma-separated text | `.csv` | `read_csv()` (readr) |
| Semicolon-separated, decimal comma (many European files) | `.csv` | `read_csv2()` (readr) |
| Tab-separated text | `.tsv`, `.txt` | `read_tsv()` (readr) |
| Any other separator | `.txt`, `.dat` | `read_delim()` (readr) |
| Excel workbook | `.xlsx`, `.xls` | `read_excel()` (readxl) |
| Stata, SPSS, SAS | `.dta`, `.sav`, `.sas7bdat` | `read_dta()`, `read_sav()`, `read_sas()` (haven) |
| R’s own format | `.rds` | `readRDS()` (base R) |
| Web data | `.json` | `fromJSON()` (jsonlite) |

Every `read_` function has a matching `write_` function.

### 2.3 Text files lose information

A CSV is **plain text**. It cannot remember that a column is a factor
with levels in a certain order, or a date, or that `99` means “unknown”.
Every time you read a CSV, R **guesses** the type of each column from
the first 1000 rows. Our job is to check the guess. Formats like `.rds`
and `.dta` do remember the types, which is why they are better for
intermediate files that only R users will read.

------------------------------------------------------------------------

## 3. The code, line by line

### 3.0 Packages this lesson needs (install once)

Besides the tidyverse, this lesson uses four small packages. Packages
are installed **once per computer** and loaded with `library()` in every
session. The first chunk of this file installs any that are missing into
the R that is running it. If you work in the Console and R says
`there is no package called 'readxl'` (or any of these), run this line
in the Console, **not** inside your lesson file:

``` r
install.packages(c("readxl", "openxlsx", "haven", "jsonlite"))
```

| Package | Used for |
|----|----|
| `readxl` | reading Excel files |
| `openxlsx` | writing Excel files, and building our practice workbook with a title row |
| `haven` | Stata, SPSS and SAS files |
| `jsonlite` | JSON files |

### 3.1 Where am I, and what files are here?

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
getwd()
```

    ## [1] "E:/Github_Classes/R for Everyone/R-for-Everyone/chapters"

`getwd()` (“get working directory”) prints where R is standing now. In
this lesson we will not touch your folders: we create a **temporary
folder** that R deletes when the session ends, so you can practise
without any risk.

``` r
dir_data <- file.path(tempdir(), "lesson31")
dir.create(dir_data, showWarnings = FALSE)

dir_data
```

    ## [1] "C:\\Users\\hp\\AppData\\Local\\Temp\\RtmpIhXmdx/lesson31"

``` r
file.exists(dir_data)
```

    ## [1] TRUE

- `tempdir()` is the system’s temporary folder.
- `file.path(a, b)` glues a folder and a name with the **correct slash**
  for your computer. Always use it instead of pasting `"/"` yourself.
- `dir.create()` makes the folder, and `file.exists()` answers `TRUE` or
  `FALSE`: the quickest check when R says “cannot open file”.

**Three habits that prevent path problems**

1.  Keep each project in **one folder**, with the data in a `data/`
    subfolder, and open R from that folder (an RStudio Project does this
    for you).
2.  Use **relative paths** such as `"data/births.csv"`.
3.  Avoid `setwd("C:/Users/...")` at the top of scripts: it breaks the
    moment someone else runs your code.

### 3.2 Making our practice files from real data

Here we prepare the real Baystate and Pima tables and write each one in
a different format. (This is also your first look at **exporting**.)

``` r
births <- as_tibble(MASS::birthwt) |>
  mutate(smoke = factor(smoke, levels = 0:1, labels = c("No", "Yes")),
         race  = factor(race,  levels = 1:3, labels = c("White", "Black", "Other")))

pima <- as_tibble(MASS::Pima.tr2)

dim(births)
```

    ## [1] 189  10

``` r
dim(pima)
```

    ## [1] 300   8

``` r
# 1. Plain CSV
write_csv(births, file.path(dir_data, "births.csv"))

# 2. European style CSV: semicolon separator, decimal comma
write_csv2(pima, file.path(dir_data, "pima_europe.csv"))

# 3. Tab-separated
write_tsv(births, file.path(dir_data, "births.tsv"))

# 4. R's own format
saveRDS(births, file.path(dir_data, "births.rds"))

files <- list.files(dir_data)
files
```

    ## [1] "births.csv"      "births.rds"      "births.tsv"      "pima_europe.csv"

`list.files()` shows what is in a folder: a second way to check your
work. Notice that each file has an extension that tells you the format.

### 3.3 Reading a CSV: `read_csv()`

``` r
b_csv <- read_csv(file.path(dir_data, "births.csv"))
```

    ## Rows: 189 Columns: 10
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (2): race, smoke
    ## dbl (8): low, age, lwt, ptl, ht, ui, ftv, bwt
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

**What the message tells you.** `readr` prints **how it understood the
file**: 189 rows, 10 columns, the delimiter `","`, and which columns it
decided were text (`chr`) and which numbers (`dbl`). **Read this message
every time.** It is the first quality check.

``` r
glimpse(b_csv)
```

    ## Rows: 189
    ## Columns: 10
    ## $ low   <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0…
    ## $ age   <dbl> 19, 33, 20, 21, 18, 21, 22, 17, 29, 26, 19, 19, 22, 30, 18, 18, …
    ## $ lwt   <dbl> 182, 155, 105, 108, 107, 124, 118, 103, 123, 113, 95, 150, 95, 1…
    ## $ race  <chr> "Black", "Other", "White", "White", "White", "Other", "White", "…
    ## $ smoke <chr> "No", "No", "Yes", "Yes", "Yes", "No", "No", "No", "Yes", "Yes",…
    ## $ ptl   <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0…
    ## $ ht    <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0…
    ## $ ui    <dbl> 1, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 1…
    ## $ ftv   <dbl> 0, 3, 1, 2, 0, 0, 1, 1, 1, 0, 0, 1, 0, 2, 0, 0, 0, 3, 0, 1, 2, 3…
    ## $ bwt   <dbl> 2523, 2551, 2557, 2594, 2600, 2622, 2637, 2637, 2663, 2665, 2722…

Look at `smoke` and `race`: they are now `<chr>` (text), not factors.
The factor information (the order White, Black, Other) did **not**
survive the CSV. That is expected for text files; we repair it after
reading:

``` r
b_csv <- b_csv |>
  mutate(smoke = factor(smoke, levels = c("No", "Yes")),
         race  = factor(race,  levels = c("White", "Black", "Other")))

levels(b_csv$race)
```

    ## [1] "White" "Black" "Other"

### 3.4 Telling `read_csv()` what you know: `col_types`

``` r
b_typed <- read_csv(
  file.path(dir_data, "births.csv"),
  col_types = cols(
    low   = col_integer(),
    smoke = col_factor(levels = c("No", "Yes")),
    race  = col_factor(levels = c("White", "Black", "Other")),
    .default = col_double()
  )
)

class(b_typed$smoke)
```

    ## [1] "factor"

Instead of letting R guess, we **declare** each type: `col_integer()`,
`col_factor(levels = ...)`, `col_double()`, `col_character()`,
`col_date()`. `.default` sets the type of every column not named. This
is more work than guessing, but it makes the import **repeatable**: next
month’s file will be read the same way, or fail loudly if it changed.

### 3.5 European files: `read_csv2()` and decimal commas

``` r
# Wrong way: treat a semicolon file as a comma file
wrong <- read_csv(file.path(dir_data, "pima_europe.csv"), show_col_types = FALSE)
```

    ## Warning: One or more parsing issues, call `problems()` on your data frame for details,
    ## e.g.:
    ##   dat <- vroom(...)
    ##   problems(dat)

``` r
dim(wrong)
```

    ## [1] 300   1

``` r
names(wrong)[1]
```

    ## [1] "npreg;glu;bp;skin;bmi;ped;age;type"

Because the separator is `;`, `read_csv()` finds **no commas**, so the
whole line becomes **one single column** with a very long name: 1 column
instead of 9. A file that “loads” is not always a file that loads
**correctly**.

``` r
pima_eu <- read_csv2(file.path(dir_data, "pima_europe.csv"), show_col_types = FALSE)
```

    ## ℹ Using "','" as decimal and "'.'" as grouping mark. Use `read_delim()` for more control.

``` r
dim(pima_eu)
```

    ## [1] 300   8

``` r
pima_eu |> select(bmi, ped) |> head(3)
```

    ## # A tibble: 3 × 2
    ##     bmi   ped
    ##   <dbl> <dbl>
    ## 1  30.2 0.364
    ## 2  25.1 0.163
    ## 3  35.8 0.156

`read_csv2()` expects `;` between fields and `,` as the decimal mark, so
BMI written as `30,2` in the file is read as the number 30.2. (R prints
a note that it uses `,` as the decimal mark; that is the confirmation
you want to see.) For other cases use the general function with explicit
settings:

``` r
read_delim(file.path(dir_data, "pima_europe.csv"),
           delim = ";",
           locale = locale(decimal_mark = ","),
           show_col_types = FALSE) |>
  dim()
```

    ## [1] 300   8

### 3.6 Tab-separated and awkward text files

``` r
b_tsv <- read_tsv(file.path(dir_data, "births.tsv"), show_col_types = FALSE)
dim(b_tsv)
```

    ## [1] 189  10

Real text files from labs and machines often have extra lines. Let us
simulate that with a **real** file whose first lines are notes. We write
the lines ourselves with `writeLines()`:

``` r
messy <- file.path(dir_data, "messy.txt")

writeLines(c(
  "# Baystate Medical Center, 1986",
  "# Exported by clinic office, weights in grams",
  "id,age,smoke,bwt",
  paste(1:5, births$age[1:5], births$smoke[1:5], births$bwt[1:5], sep = ",")
), messy)

readLines(messy)
```

    ## [1] "# Baystate Medical Center, 1986"              
    ## [2] "# Exported by clinic office, weights in grams"
    ## [3] "id,age,smoke,bwt"                             
    ## [4] "1,19,No,2523"                                 
    ## [5] "2,33,No,2551"                                 
    ## [6] "3,20,Yes,2557"                                
    ## [7] "4,21,Yes,2594"                                
    ## [8] "5,18,Yes,2600"

``` r
read_csv(messy, comment = "#", show_col_types = FALSE)
```

    ## # A tibble: 5 × 4
    ##      id   age smoke   bwt
    ##   <dbl> <dbl> <chr> <dbl>
    ## 1     1    19 No     2523
    ## 2     2    33 No     2551
    ## 3     3    20 Yes    2557
    ## 4     4    21 Yes    2594
    ## 5     5    18 Yes    2600

`comment = "#"` tells R to ignore every line starting with `#`. The
other useful arguments:

| Argument | What it does | Example |
|----|----|----|
| `skip = n` | Skip the first n lines | `skip = 2` |
| `n_max = n` | Read only n rows (good for a quick peek at a huge file) | `n_max = 100` |
| `col_names = FALSE` | The first line is data, not names |  |
| `col_names = c("a","b")` | Give your own names |  |
| `na = c("", "NA", "99", "-")` | Which strings mean missing | `na = c("", "9999")` |
| `trim_ws = TRUE` | Remove spaces around values |  |

**Missing-value codes.** Many datasets use `99` or `9999` for “unknown”.
If you do not tell R, they are read as real numbers and an age of 9999
quietly spoils every average. Always read the **data dictionary** and
set `na =` accordingly.

### 3.7 Excel files: `read_excel()`

Excel is where most health data lives, and also where most trouble
starts: several sheets, title rows above the table, merged cells,
footnotes below. We build a realistic workbook from real data with two
sheets: the Baystate babies, and the Pima women under a title.

``` r
library(readxl)
library(openxlsx)

xlsx_path <- file.path(dir_data, "clinic_book.xlsx")

wb <- createWorkbook()

addWorksheet(wb, "Births")
writeData(wb, "Births", births)

addWorksheet(wb, "Pima")
writeData(wb, "Pima", "Pima Indian women, Phoenix, Arizona", startRow = 1)
writeData(wb, "Pima", "Prepared by the clinic office. Skin fold in mm.", startRow = 2)
writeData(wb, "Pima", head(pima, 20), startRow = 4)
writeData(wb, "Pima", "Source: MASS::Pima.tr2 (first 20 women)", startRow = 26)

saveWorkbook(wb, xlsx_path, overwrite = TRUE)
file.exists(xlsx_path)
```

The `openxlsx` code above only **builds the practice workbook**; you
will not need it to read Excel files. Now we read it as a stranger
would:

``` r
excel_sheets(xlsx_path)
```

`excel_sheets()` lists the sheet names: **always start here** with a
workbook you have not seen.

``` r
read_excel(xlsx_path, sheet = "Births") |> dim()
```

`sheet =` takes a name or a number (`sheet = 1`). Without it, R reads
the first sheet only.

``` r
read_excel(xlsx_path, sheet = "Pima") |> head(6)
```

This is exactly what a real “clinic” sheet looks like: the title became
the column name, the real header (`npreg`, `glu`…) is sitting in row 3
of the table as if it were data, and so every column is read as text.
The fix is to **skip the title block** and **stop before the footnote**:

``` r
pima_x <- read_excel(xlsx_path, sheet = "Pima", skip = 3, n_max = 20)
dim(pima_x)
glimpse(pima_x)
```

- `skip = 3` skips rows 1 to 3 (title, note and the blank row), so row 4
  becomes the header.
- `n_max = 20` reads only 20 data rows, so the footnote in row 26 is not
  read as data.

Another way is to name the **cell range** exactly as you would in Excel:

``` r
read_excel(xlsx_path, sheet = "Pima", range = "A4:H24") |> dim()
```

Other useful arguments are `col_types = c("numeric", "text", ...)`,
`na = c("", "-")` and `col_names = FALSE`.

### 3.8 Writing Excel: `write.xlsx()`

``` r
out_xlsx <- file.path(dir_data, "results.xlsx")

smoking_summary <- births |>
  group_by(smoke) |>
  summarise(n = n(), mean_bwt = round(mean(bwt), 1), .groups = "drop")

write.xlsx(list(Summary = smoking_summary, Babies = births), out_xlsx)

excel_sheets(out_xlsx)
```

Giving `write.xlsx()` (from `openxlsx`) a **named list** of tables makes
one sheet per table, named by the list names. This is the easiest way to
hand your results to a colleague who lives in Excel.

### 3.9 R’s own format: `.rds`

``` r
b_rds <- readRDS(file.path(dir_data, "births.rds"))

class(b_rds$smoke)
```

    ## [1] "factor"

``` r
levels(b_rds$race)
```

    ## [1] "White" "Black" "Other"

``` r
identical(b_rds, births)
```

    ## [1] TRUE

`readRDS()` returns **exactly** what was saved: factors, their order,
dates, everything (`identical()` is `TRUE`). Use `.rds` for the cleaned
table you will reuse in later scripts, and CSV or Excel only for sharing
with people who do not use R.

### 3.10 Stata, SPSS and SAS: the `haven` package

Surveys and cohort studies (for example the National Family Health
Survey, DHS, UK Biobank phenotype exports) often arrive as Stata `.dta`
or SPSS `.sav` files. These formats keep **variable labels** and **value
labels**.

``` r
library(haven)

dta_path <- file.path(dir_data, "births.dta")
write_dta(births, dta_path)

b_dta <- read_dta(dta_path)
class(b_dta$smoke)
```

The factor became a “labelled” column (`haven_labelled`): the numbers 1
and 2 plus a dictionary saying 1 = No, 2 = Yes. To work with it in the
tidyverse, convert it to an ordinary factor:

``` r
b_dta <- b_dta |> mutate(smoke = as_factor(smoke), race = as_factor(race))

count(b_dta, smoke)
```

For SPSS use `read_sav()` and for SAS `read_sas()`, with the same
`as_factor()` step.

### 3.11 JSON: data from the web

JSON is the format most web services (APIs) return. It is text with
**nested** structure.

``` r
library(jsonlite)

json_path <- file.path(dir_data, "births_head.json")
write_json(head(births, 3), json_path, pretty = TRUE)

cat(readLines(json_path), sep = "\n")
```

Each baby is an object between `{ }`, and the list of babies is inside
`[ ]`. Reading it back is one line:

``` r
fromJSON(json_path) |> as_tibble() |> select(low, age, smoke, bwt)
```

`fromJSON()` turns a list of flat objects into a table directly. When
the JSON is nested (a patient with a list of visits inside), you get
**list-columns**; `tidyr::unnest()` (Lesson 28) flattens them.

### 3.12 Reading directly from a web address

`read_csv()` also accepts a URL:

``` r
covid <- read_csv("https://example.org/data/file.csv")
```

(This chunk is not run here because it needs a live address.) For files
you will use again, **download once and save a local copy**: the website
may change or disappear, and your analysis must be repeatable.

### 3.13 Cleaning column names right after import

Files from clinics often have names like `Mother Weight (kg)` or
`Age at Birth`. Spaces and brackets force you to type backticks forever.
Fix them at once:

``` r
messy_names <- tibble(`Mother Weight (kg)` = c(59.0, 70.3),
                      `Age at Birth`        = c(19, 33),
                      `Smoker?`             = c("Yes", "No"))

clean <- messy_names |>
  rename_with(\(x) x |>
                str_to_lower() |>
                str_replace_all("[^a-z0-9]+", "_") |>
                str_remove("_$"))

names(messy_names)
```

    ## [1] "Mother Weight (kg)" "Age at Birth"       "Smoker?"

``` r
names(clean)
```

    ## [1] "mother_weight_kg" "age_at_birth"     "smoker"

**What the cleaning does, step by step**

- `str_to_lower()` makes everything lower case.
- `str_replace_all("[^a-z0-9]+", "_")` replaces every run of characters
  that is **not** a letter or digit (`[^...]` means “not these”) with
  one underscore.
- `str_remove("_$")` removes an underscore left at the **end** (`$`
  marks the end), such as after `?`.
- `rename_with()` applies a function to **all** names, and `\(x)` is the
  short function form from Lesson 25.

(The `janitor` package has `clean_names()` for this, but the code above
needs nothing extra and shows you what happens.)

### 3.14 The five-line check after every import

Whatever the file, run the same checks before you analyse:

``` r
dim(b_typed)                 # right number of rows and columns?
```

    ## [1] 189  10

``` r
glimpse(b_typed)             # right column types?
```

    ## Rows: 189
    ## Columns: 10
    ## $ low   <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0…
    ## $ age   <dbl> 19, 33, 20, 21, 18, 21, 22, 17, 29, 26, 19, 19, 22, 30, 18, 18, …
    ## $ lwt   <dbl> 182, 155, 105, 108, 107, 124, 118, 103, 123, 113, 95, 150, 95, 1…
    ## $ race  <fct> Black, Other, White, White, White, Other, White, Other, White, W…
    ## $ smoke <fct> No, No, Yes, Yes, Yes, No, No, No, Yes, Yes, No, No, No, No, Yes…
    ## $ ptl   <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0…
    ## $ ht    <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0…
    ## $ ui    <dbl> 1, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 1…
    ## $ ftv   <dbl> 0, 3, 1, 2, 0, 0, 1, 1, 1, 0, 0, 1, 0, 2, 0, 0, 0, 3, 0, 1, 2, 3…
    ## $ bwt   <dbl> 2523, 2551, 2557, 2594, 2600, 2622, 2637, 2637, 2663, 2665, 2722…

``` r
colSums(is.na(b_typed))      # unexpected missing values?
```

    ##   low   age   lwt  race smoke   ptl    ht    ui   ftv   bwt 
    ##     0     0     0     0     0     0     0     0     0     0

``` r
summary(b_typed$bwt)         # sensible range? (grams: ~700 to ~5000)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##     709    2414    2977    2945    3487    4990

``` r
problems(b_csv)              # did readr report any parsing problems?
```

**How to read the output:** 189 rows and 10 columns, the factors are
factors, no missing values, and birth weight runs from 709 to 4990 g,
which is realistic for newborn babies. If birth weight ranged up to
`9999`, you would have found a missing-value code. `problems()` returns
an **empty table** when nothing went wrong.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `cannot open file 'x.csv': No such file or directory` / `'x.csv' does not exist in current working directory` | The file is not where R is looking | `getwd()`, `list.files()`, `file.exists("x.csv")`; use the correct relative path |
| Data has **1 column** with a very long name | Wrong delimiter (semicolon or tab file read as CSV) | `read_csv2()`, `read_tsv()` or `read_delim(delim = ...)` |
| Numbers read as text, or `30,2` kept as text | Decimal comma | `read_csv2()` or `locale(decimal_mark = ",")` |
| The first row of data is the title of the sheet | Title rows above the table | `skip =` or `range =` |
| `Warning: One or more parsing issues` | Some cells did not fit the guessed type | Run `problems(x)`; set `col_types` for that column |
| Mean age is 85 with babies aged 9999 | A missing-value code was read as a number | `na = c("", "9999")` |
| Special letters look broken | Wrong encoding | `locale = locale(encoding = "latin1")` or `"UTF-8"` |
| `there is no package called 'readxl'` | Package not installed | `install.packages("readxl")` once, then `library(readxl)` |
| Excel dates appear as numbers like 44927 | Date stored as Excel’s day counter | `as_date(44927, origin = "1899-12-30")` or set the column type to `"date"` |

------------------------------------------------------------------------

## 5. Practice

1.  Read `births.csv` again, declaring `age`, `lwt` and `bwt` as
    integers, `race` and `smoke` as text, and everything else as double.
    How many rows and columns? (Try leaving out the text declarations
    and read what `problems()` says: a double cannot hold the word
    “Black”.)
2.  Read the **Births** sheet of `clinic_book.xlsx` and compute the mean
    birth weight of smokers and non-smokers.
3.  Read the Pima sheet so that only women **number 5 to 10** are in the
    table (hint: `range =` with the header in row 4).
4.  Save the table of mean birth weight by race as `race_summary.csv`
    and as `race_summary.rds`. Which one remembers that `race` is a
    factor?

<details>

<summary>

Show answers
</summary>

``` r
# 1
q1 <- read_csv(file.path(dir_data, "births.csv"),
               col_types = cols(age = col_integer(), lwt = col_integer(),
                                bwt = col_integer(), race = col_character(),
                                smoke = col_character(), .default = col_double()))
dim(q1)
problems(q1)

# 2
read_excel(xlsx_path, sheet = "Births") |>
  group_by(smoke) |>
  summarise(mean_bwt = round(mean(bwt), 1))

# 3  (header row 4, data rows 5-24; women 5 to 10 are rows 9 to 14)
read_excel(xlsx_path, sheet = "Pima", range = "A9:H14", col_names = FALSE)

# 4
race_summary <- births |>
  group_by(race) |>
  summarise(mean_bwt = round(mean(bwt), 1))

write_csv(race_summary, file.path(dir_data, "race_summary.csv"))
saveRDS(race_summary,  file.path(dir_data, "race_summary.rds"))

class(read_csv(file.path(dir_data, "race_summary.csv"), show_col_types = FALSE)$race)
class(readRDS(file.path(dir_data, "race_summary.rds"))$race)
```

</details>

------------------------------------------------------------------------

## 6. Recap

- A file is found by its **path**; use relative paths, `file.path()`,
  and check with `getwd()`, `list.files()` and `file.exists()`.
- `read_csv()`, `read_csv2()`, `read_tsv()` and `read_delim()` read text
  tables; **read the message** R prints about what it understood.
- Control the import with `col_types`, `na`, `skip`, `n_max`, `comment`
  and `locale`, instead of repairing the table afterwards.
- `read_excel()` needs a **sheet**, and often `skip`, `range` or `n_max`
  to ignore titles and footnotes; `write.xlsx()` writes one sheet per
  table in a named list.
- `.rds` keeps every detail of an R object, `haven` reads Stata, SPSS
  and SAS, and `jsonlite` reads JSON.
- After every import: `dim()`, `glimpse()`, missing counts, a range
  check, and `problems()`.

## 7. What comes next

Now that data can come in and go out, we can finally **look** at it. In
**Lesson 32** we start `ggplot2`, the plotting system used in most
scientific papers, with the Baystate babies.

**My own idea for you:** build a small **import script** for one real
dataset you use at work: a single `.R` file with the `read_*` call, the
`col_types`, the `na` codes, the name cleaning and the five-line check,
ending with `saveRDS()`. Every later analysis then starts with
`readRDS()` of a clean file, and you can show anybody exactly how the
raw file became the analysis file.
