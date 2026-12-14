Lesson 35: Working with Text using stringr
================
Dr. Sandeep Kumar Singh

> **The real question for today:** The WHO tuberculosis table has 219
> country names, such as `"Iran (Islamic Republic of)"` and
> `"United Kingdom of Great Britain and Northern Ireland"`. Which names
> are the longest? Which contain brackets we should clean before joining
> to another table (Lesson 29)? Which end in “-stan”? This is the kind
> of work that **text functions** do in seconds and that nobody should
> do by hand.

------------------------------------------------------------------------

## 1. Why this lesson matters

Real data is full of text: country names, hospital names, sample
identifiers, free-text diagnoses, column names, file names. Joins fail
because of a stray space or a bracket; groups split because of `"Male"`
and `"male"`; codes hide information inside a string (`sp_m_014` means
*smear-positive, male, age 0 to 14*). With `stringr` you can search,
cut, clean and rebuild text safely.

------------------------------------------------------------------------

## 2. The ideas, in plain words

### 2.1 A string is text between quotes

`"Chad"` is a **string** (R calls the type `character`). It can be in
single or double quotes; double quotes are the habit. A **vector of
strings** is a column of text, and `stringr` functions work on the whole
column at once, like every other vectorised function in R.

### 2.2 The `str_` family

All `stringr` functions start with `str_`, so typing `str_` and pressing
Tab in RStudio lists them. The string always comes **first**, so they
work well with the pipe. Think of them as the tools of a tailor:

| The tailor’s job | Function |
|----|----|
| Measure | `str_length()`, `str_count()` |
| Cut a piece | `str_sub()`, `str_split()` |
| Look for something | `str_detect()`, `str_starts()`, `str_ends()`, `str_subset()` |
| Replace or remove | `str_replace()`, `str_remove()` |
| Tidy the edges | `str_trim()`, `str_squish()`, `str_pad()` |
| Change the case | `str_to_lower()`, `str_to_upper()`, `str_to_title()` |
| Join pieces | `str_c()`, `str_glue()` |
| Sort | `str_sort()` |

------------------------------------------------------------------------

## 3. The code, line by line

### 3.1 Getting the text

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
countries <- unique(who2$country)

length(countries)
```

    ## [1] 219

``` r
head(countries, 8)
```

    ## [1] "Afghanistan"         "Albania"             "Algeria"            
    ## [4] "American Samoa"      "Andorra"             "Angola"             
    ## [7] "Anguilla"            "Antigua and Barbuda"

`unique()` keeps each country once (the table has one row per country
and year), giving 219 names.

### 3.2 Measuring: `str_length()` and `str_count()`

``` r
len <- str_length(countries)

summary(len)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##    4.00    6.00    8.00   10.68   11.00   52.00

``` r
tibble(country = countries, n_chars = len) |>
  slice_max(n_chars, n = 3, with_ties = FALSE)
```

    ## # A tibble: 3 × 2
    ##   country                                              n_chars
    ##   <chr>                                                  <int>
    ## 1 United Kingdom of Great Britain and Northern Ireland      52
    ## 2 The Former Yugoslav Republic of Macedonia                 41
    ## 3 Democratic People's Republic of Korea                     37

``` r
tibble(country = countries, n_chars = len) |>
  slice_min(n_chars, n = 4, with_ties = FALSE)
```

    ## # A tibble: 4 × 2
    ##   country n_chars
    ##   <chr>     <int>
    ## 1 Chad          4
    ## 2 Cuba          4
    ## 3 Fiji          4
    ## 4 Guam          4

`str_length()` counts **characters, spaces included**. The median name
has 8 characters; the longest has 52
(`"United Kingdom of Great Britain and Northern Ireland"`) and the
shortest have 4 (Chad, Cuba, Fiji, Guam). Very long names are a warning:
they will not fit on a plot axis, which is when you shorten them (Lesson
33).

`str_count(x, pattern)` counts how many times something occurs. To count
words, count spaces and add 1:

``` r
words <- str_count(countries, " ") + 1
table(words)
```

    ## words
    ##   1   2   3   4   5   6   8 
    ## 157  28  14  13   5   1   1

**How to read the output:** 157 names have one word, 28 have two, 14
have three, and so on up to 8 words. There is no function called “count
words” here; we built it from two small ideas (spaces separate words; n
spaces means n + 1 words).

### 3.3 Cutting pieces: `str_sub()` and `str_split()`

``` r
str_sub(countries[1:5], start = 1, end = 3)
```

    ## [1] "Afg" "Alb" "Alg" "Ame" "And"

``` r
str_to_upper(str_sub(countries[1:5], 1, 3))
```

    ## [1] "AFG" "ALB" "ALG" "AME" "AND"

`str_sub(x, start, end)` returns the characters from position `start` to
`end`. `str_sub(x, -3, -1)` counts from the **end** (the last three
characters). Upper-casing the first three letters gives a quick
three-letter code, though real country codes (ISO) are better because
different countries can share the same first three letters.

``` r
str_split("sp_m_014", pattern = "_")
```

    ## [[1]]
    ## [1] "sp"  "m"   "014"

``` r
str_split_fixed(names(who2)[3:8], pattern = "_", n = 3)
```

    ##      [,1] [,2] [,3]  
    ## [1,] "sp" "m"  "014" 
    ## [2,] "sp" "m"  "1524"
    ## [3,] "sp" "m"  "2534"
    ## [4,] "sp" "m"  "3544"
    ## [5,] "sp" "m"  "4554"
    ## [6,] "sp" "m"  "5564"

`str_split()` cuts one string at every `_` and returns a **list** (one
element per input string). `str_split_fixed(..., n = 3)` returns a
**matrix** with exactly 3 columns, which is easier to use. Here each
code is split into diagnosis (`sp`), sex (`m`) and age group (`014`,
`1524`…). In Lesson 27 `pivot_longer()` did the same split with
`names_sep`.

### 3.4 Looking for text: `str_detect()` and friends

``` r
sum(str_detect(countries, "Republic"))
```

    ## [1] 13

``` r
sum(str_starts(countries, "S"))
```

    ## [1] 28

``` r
sum(str_ends(countries, "stan"))
```

    ## [1] 7

`str_detect(x, pattern)` answers **TRUE or FALSE for every string**:
does it contain the pattern? Since `TRUE` counts as 1, `sum()` counts
the matches: 13 names contain “Republic”, 28 start with “S” and 7 end in
“stan”. To see them:

``` r
str_subset(countries, "stan$")
```

    ## [1] "Afghanistan"  "Kazakhstan"   "Kyrgyzstan"   "Pakistan"     "Tajikistan"  
    ## [6] "Turkmenistan" "Uzbekistan"

`str_subset()` returns the **matching strings themselves**. The `$` at
the end of the pattern means “at the end of the string” (the `^` at the
start means “at the beginning”); both are part of **regular
expressions**, the pattern language of Lesson 36.

**Case matters.** Searching for “island” will not find “Cook Islands”
because the capital letter differs:

``` r
sum(str_detect(countries, "island"))
```

    ## [1] 0

``` r
sum(str_detect(countries, regex("island", ignore_case = TRUE)))
```

    ## [1] 9

Zero matches with a small “i”, nine once case is ignored. Make a habit
of asking: could this word begin with a capital letter?

`str_detect()` is also the way to filter a table:

``` r
who2 |>
  distinct(country) |>
  filter(str_detect(country, "\\("))
```

    ## # A tibble: 5 × 1
    ##   country                           
    ##   <chr>                             
    ## 1 Bolivia (Plurinational State of)  
    ## 2 Iran (Islamic Republic of)        
    ## 3 Micronesia (Federated States of)  
    ## 4 Sint Maarten (Dutch part)         
    ## 5 Venezuela (Bolivarian Republic of)

Brackets have a special meaning in patterns, so to search for a real
bracket we write `\\(`: a backslash that switches off the special
meaning (`\\` because R itself needs the backslash doubled inside
quotes). The result is the five names with brackets (Bolivia, Iran,
Micronesia, Sint Maarten, Venezuela) which would **not** match other
tables that write them without brackets.

### 3.5 Replacing and removing: `str_replace()` and `str_remove()`

``` r
x <- "Iran (Islamic Republic of)"

str_remove(x, " \\(.*\\)")
```

    ## [1] "Iran"

``` r
str_replace(x, "Islamic Republic of", "IR")
```

    ## [1] "Iran (IR)"

- `str_remove(x, pattern)` deletes the matching part. The pattern
  `" \\(.*\\)"` means: a space, then a bracket, then **anything**
  (`.*`), then the closing bracket. So everything from the space to the
  end disappears and `"Iran"` remains.
- `str_replace(x, pattern, replacement)` swaps the **first** match; use
  `str_replace_all()` for every match.

Applied to the whole column:

``` r
clean <- countries |>
  str_remove(" \\(.*\\)")

setdiff(clean, countries)
```

    ## [1] "Bolivia"      "Iran"         "Micronesia"   "Sint Maarten" "Venezuela"

`setdiff(clean, countries)` shows the five names that **changed**:
`"Bolivia"`, `"Iran"`, `"Micronesia"`, `"Sint Maarten"` and
`"Venezuela"`. Before using them in a join, check the other table spells
them the same way.

### 3.6 Tidying the edges: `str_trim()`, `str_squish()` and `str_pad()`

``` r
messy <- c("  Male", "male ", "MALE", "Male  ", "m a l e")

str_trim(messy)
```

    ## [1] "Male"    "male"    "MALE"    "Male"    "m a l e"

``` r
str_squish(messy)
```

    ## [1] "Male"    "male"    "MALE"    "Male"    "m a l e"

`str_trim()` removes spaces at both ends; `str_squish()` also reduces
**repeated spaces inside** to one. Spaces you cannot see are one of the
most common reasons that `"Male"` and `"Male "` become two different
groups. Changing the case finishes the job:

``` r
messy |> str_squish() |> str_to_lower() |> table()
```

    ## 
    ## m a l e    male 
    ##       1       4

Four of the five spellings collapse into `"male"` and one (`"m a l e"`)
stays different, because spaces **inside** the word are real characters
for R. Cleaning text removes the noise you can predict, and you must
still look at what is left.

`str_pad()` makes codes the same width, which is vital for sorting
identifiers:

``` r
str_pad(c(1, 25, 300), width = 4, pad = "0")
```

    ## [1] "0001" "0025" "0300"

Why this matters: as **text**, `"10"` sorts before `"9"` (because `"1"`
comes before `"9"`), but `"09"` sorts before `"10"` as it should:

``` r
sort(c("9", "10", "100"))
```

    ## [1] "10"  "100" "9"

``` r
sort(str_pad(c(9, 10, 100), width = 3, pad = "0"))
```

    ## [1] "009" "010" "100"

### 3.7 Building text: `str_c()` and `str_glue()`

``` r
str_c("TB-", str_pad(1:3, 3, pad = "0"))
```

    ## [1] "TB-001" "TB-002" "TB-003"

``` r
str_c(countries[1:3], collapse = "; ")
```

    ## [1] "Afghanistan; Albania; Algeria"

`str_c()` glues pieces together (like `paste0()` but it keeps `NA`
safe). With a vector and `collapse = "; "` it joins all the elements
into **one** string, handy for a sentence.

``` r
top <- who2 |>
  filter(year == 2012) |>
  group_by(country) |>
  summarise(cases = sum(sp_m_014, sp_f_014, na.rm = TRUE), .groups = "drop") |>
  slice_max(cases, n = 3)

str_glue("{top$country} reported {top$cases} smear-positive cases aged 0-14 in 2012.")
```

    ## India reported 12957 smear-positive cases aged 0-14 in 2012.
    ## Pakistan reported 3947 smear-positive cases aged 0-14 in 2012.
    ## Democratic Republic of the Congo reported 3138 smear-positive cases aged 0-14 in 2012.

`str_glue()` puts the **value of an R expression inside `{ }`** into the
text. It is the clean way to write labels, captions and report sentences
that update when the data change.

### 3.8 Sorting text: `str_sort()`

``` r
str_sort(c("b", "A", "a", "B"))
```

    ## [1] "a" "A" "b" "B"

`str_sort()` sorts text the way a dictionary would (a, A, b, B). Base
`sort()` follows the **locale of the computer**, so on some systems
capital letters come first (A, B, a, b). Use `str_sort()` when the
result must be the same everywhere.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `str_detect()` finds nothing you can see on screen | Capital letters, extra spaces, or special characters | `regex(..., ignore_case = TRUE)`, `str_squish()` |
| `Error: Unmatched ( or [` / “Missing closing bracket” | A bracket in the pattern is read as pattern syntax | Escape it: `"\\("` |
| `str_replace()` changed only the first match | It replaces one match | Use `str_replace_all()` |
| `str_sub()` returns `""` | The string is shorter than `start` | Check `str_length()` |
| Join still fails after cleaning | Hidden differences: spaces, case, accents, different spellings | `anti_join()` to list unmatched keys (Lesson 29) |
| `Error in str_detect(): argument "pattern" is missing` | You gave only the column | `str_detect(column, "text")` |
| Special letters (accents) look broken | Encoding of the file | Re-read with `locale(encoding = ...)` (Lesson 31) |

------------------------------------------------------------------------

## 5. Practice

1.  How many country names contain the word “and”? Print them.
2.  Make a table of the number of countries whose name starts with each
    letter, sorted from the most common to the least.
3.  Create `short_name` by removing the brackets part and the words
    “Republic of”, “Islamic” and “Democratic” from the country names.
    Show the rows where the short name differs from the original.
4.  Use `str_glue()` to print a sentence for **India, Brazil and
    Denmark**: “India has N characters in its name.”

<details>

<summary>

Show answers
</summary>

``` r
# 1
and <- str_subset(countries, " and ")
length(and)
```

    ## [1] 11

``` r
and
```

    ##  [1] "Antigua and Barbuda"                                 
    ##  [2] "Bonaire, Saint Eustatius and Saba"                   
    ##  [3] "Bosnia and Herzegovina"                              
    ##  [4] "Saint Kitts and Nevis"                               
    ##  [5] "Saint Vincent and the Grenadines"                    
    ##  [6] "Sao Tome and Principe"                               
    ##  [7] "Trinidad and Tobago"                                 
    ##  [8] "Turks and Caicos Islands"                            
    ##  [9] "United Kingdom of Great Britain and Northern Ireland"
    ## [10] "Wallis and Futuna Islands"                           
    ## [11] "West Bank and Gaza Strip"

``` r
# 2
tibble(country = countries) |>
  mutate(first = str_sub(country, 1, 1)) |>
  count(first, sort = TRUE) |>
  head(6)
```

    ## # A tibble: 6 × 2
    ##   first     n
    ##   <chr> <int>
    ## 1 S        28
    ## 2 C        22
    ## 3 B        20
    ## 4 M        18
    ## 5 A        14
    ## 6 G        13

``` r
# 3
tibble(country = countries) |>
  mutate(short_name = country |>
           str_remove(" \\(.*\\)") |>
           str_remove_all("Republic of |Islamic |Democratic ") |>
           str_squish()) |>
  filter(short_name != country)
```

    ## # A tibble: 12 × 2
    ##    country                                   short_name                   
    ##    <chr>                                     <chr>                        
    ##  1 Bolivia (Plurinational State of)          Bolivia                      
    ##  2 Democratic People's Republic of Korea     People's Korea               
    ##  3 Democratic Republic of the Congo          the Congo                    
    ##  4 Iran (Islamic Republic of)                Iran                         
    ##  5 Lao People's Democratic Republic          Lao People's Republic        
    ##  6 Micronesia (Federated States of)          Micronesia                   
    ##  7 Republic of Korea                         Korea                        
    ##  8 Republic of Moldova                       Moldova                      
    ##  9 Sint Maarten (Dutch part)                 Sint Maarten                 
    ## 10 The Former Yugoslav Republic of Macedonia The Former Yugoslav Macedonia
    ## 11 United Republic of Tanzania               United Tanzania              
    ## 12 Venezuela (Bolivarian Republic of)        Venezuela

``` r
# 4
three <- c("India", "Brazil", "Denmark")
str_glue("{three} has {str_length(three)} characters in its name.")
```

    ## India has 5 characters in its name.
    ## Brazil has 6 characters in its name.
    ## Denmark has 7 characters in its name.

**A lesson hidden in answer 3:** the output shows 12 changed names, and
some are now **worse**, not cleaner (“the Congo”, “United Tanzania”,
“The Former Yugoslav Macedonia”). Removing words by pattern can destroy
meaning. Always print the rows that changed and read them before using a
cleaned column.

</details>

------------------------------------------------------------------------

## 6. Recap

- A string is text; `stringr` functions all start with `str_`, take the
  string first, and work on whole columns.
- Measure with `str_length()`; cut with `str_sub()` and `str_split()`;
  search with `str_detect()`, `str_starts()`, `str_ends()`,
  `str_subset()`; change with `str_replace()` and `str_remove()`.
- Clean the edges with `str_squish()`, then fix the case with
  `str_to_lower()`; then still check what is left.
- Build text with `str_c()` and `str_glue()`; sort with `str_sort()`.
- Special characters such as `(`, `.`, `*`, `^` and `$` are pattern
  language; escape a real bracket with `\\(`.

## 7. What comes next

We touched patterns like `" \\(.*\\)"` without explaining them. In
**Lesson 36** we learn that pattern language, **regular expressions**,
properly, and use it to pull values out of codes and messy text.

**My own idea for you:** write a one-page “string cleaning recipe” for
the kind of text you meet most (sample IDs, hospital names, drug names,
free text) as a function `clean_text()` that squishes, lower-cases and
removes punctuation. Reusing the same recipe in every project is the
surest way to make joins and groupings behave.
