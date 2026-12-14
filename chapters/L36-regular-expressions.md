Lesson 36: Regular Expressions, Finding Patterns in Text
================
Dr. Sandeep Kumar Singh

> **The real question for today:** The 56 columns of the WHO
> tuberculosis table have names like `sp_m_014` and `rel_f_65`. Each
> name hides three facts: the **diagnosis**, the **sex** and the **age
> group**. Can we write **one rule** that checks that all 56 names
> follow the same format, and pulls the three facts out of each of them?

------------------------------------------------------------------------

## 1. Why this lesson matters

Searching for a **fixed word** (“Republic”) is easy. Real text problems
ask for a **shape**: “two letters, an underscore, one letter, an
underscore, then digits”. A **regular expression** (often called a
*regex*) is a short code that describes such a shape. Once you can read
it, you can validate sample IDs, extract numbers from free text, find
mistyped codes and split messy columns, in any language: the same syntax
works in R, Python, UNIX `grep` and `sed`.

------------------------------------------------------------------------

## 2. The ideas, in plain words

Think of a regex as a **description you give a security guard**: “let in
anyone whose badge reads two letters, a dash, then three digits”. The
guard (R) checks every badge (string) and says yes or no. A pattern is
made of two kinds of characters:

- **Ordinary characters** match themselves: `cat` matches “cat”.
- **Special characters** describe shapes: `.`, `*`, `+`, `?`, `^`, `$`,
  `[ ]`, `( )`, `|`, `\`.

### 2.1 The building blocks

| Pattern | Means | Example |
|----|----|----|
| `.` | any one character | `a.c` matches “abc”, “a-c” |
| `\\d` | one digit (0 to 9) | `\\d\\d` matches “07” |
| `\\w` | one letter, digit or `_` |  |
| `\\s` | one space (or tab) |  |
| `[abc]` | one of a, b or c | `[aeiou]` is any vowel |
| `[a-z]`, `[A-Z]`, `[0-9]` | one from a range | `[A-Z]` is a capital |
| `[^abc]` | one character that is **not** a, b or c |  |
| `^` | the **start** of the string | `^S` starts with S |
| `$` | the **end** of the string | `stan$` ends with stan |
| `*` | the previous thing **0 or more** times |  |
| `+` | the previous thing **1 or more** times | `\\d+` is a whole number |
| `?` | the previous thing **0 or 1** time (optional) |  |
| `{n}`, `{n,m}` | exactly n, or n to m times | `[A-Z]{2}` is two capitals |
| `a|b` | a **or** b | `sp|sn` |
| `( )` | a **group** (to treat several characters as one, or to capture) |  |

In R we write a backslash twice (`"\\d"`) because R itself reads the
first backslash. The regex engine receives `\d`.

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
codes     <- names(who2)[-(1:2)]      # all column names except country and year
countries <- unique(who2$country)

length(codes)
```

    ## [1] 56

``` r
head(codes, 8)
```

    ## [1] "sp_m_014"  "sp_m_1524" "sp_m_2534" "sp_m_3544" "sp_m_4554" "sp_m_5564"
    ## [7] "sp_m_65"   "sp_f_014"

`names(who2)[-(1:2)]` drops the first two names (`country`, `year`),
leaving the 56 diagnosis codes.

### 3.2 A first pattern: do all 56 names have the same shape?

``` r
pattern <- "^(sp|sn|ep|rel)_[mf]_\\d+$"

sum(str_detect(codes, pattern))
```

    ## [1] 56

Read the pattern from left to right, like a sentence:

1.  `^` the string **starts** here,
2.  `(sp|sn|ep|rel)` one of the four diagnosis words,
3.  `_` an underscore,
4.  `[mf]` one letter, `m` or `f`,
5.  `_` an underscore,
6.  `\\d+` **one or more digits**,
7.  `$` and the string **ends** here.

All **56 of 56** names match. This is **validation**: the rule is
written once, and if a future version of the table has a name like
`sp_x_014`, the count would drop below 56 and we would know before
analysing anything.

### 3.3 Pulling the pieces out: `str_match()`

``` r
m <- str_match(codes, "^(sp|sn|ep|rel)_([mf])_(\\d+)$")
head(m, 4)
```

    ##      [,1]        [,2] [,3] [,4]  
    ## [1,] "sp_m_014"  "sp" "m"  "014" 
    ## [2,] "sp_m_1524" "sp" "m"  "1524"
    ## [3,] "sp_m_2534" "sp" "m"  "2534"
    ## [4,] "sp_m_3544" "sp" "m"  "3544"

`str_match()` returns a **matrix**: column 1 is the whole match and
columns 2, 3, 4 are what the **three groups** `( )` captured: the
diagnosis, the sex and the age group. Parentheses do two jobs: they
group characters, and they **capture** what matched, which is why this
pattern has three pairs.

``` r
table(diagnosis = m[, 2])
```

    ## diagnosis
    ##  ep rel  sn  sp 
    ##  14  14  14  14

``` r
table(age_group = m[, 4])
```

    ## age_group
    ##  014 1524 2534 3544 4554 5564   65 
    ##    8    8    8    8    8    8    8

**How to read the output:** every diagnosis (`ep`, `rel`, `sn`, `sp`)
has 14 columns (2 sexes × 7 age groups), and every age group appears 8
times (4 diagnoses × 2 sexes). 4 × 2 × 7 = 56, the number of columns.
The table of counts is a **check by multiplication** that the structure
is what we think it is.

### 3.4 From the age code to numbers

The age code `014` means 0 to 14, `1524` means 15 to 24, `65` means 65
and older. A pattern can pull out the first and last numbers:

``` r
ages <- tibble(code = unique(m[, 4])) |>
  mutate(
    lower = case_when(
      code == "014" ~ 0,
      code == "65"  ~ 65,
      .default      = as.numeric(str_sub(code, 1, 2))
    ),
    upper = case_when(
      code == "014" ~ 14,
      code == "65"  ~ Inf,
      .default      = as.numeric(str_sub(code, 3, 4))
    )
  )

ages
```

    ## # A tibble: 7 × 3
    ##   code  lower upper
    ##   <chr> <dbl> <dbl>
    ## 1 014       0    14
    ## 2 1524     15    24
    ## 3 2534     25    34
    ## 4 3544     35    44
    ## 5 4554     45    54
    ## 6 5564     55    64
    ## 7 65       65   Inf

Here a plain `case_when()` (Lesson 25) with `str_sub()` (Lesson 35) is
simpler than a regex: `"1524"` has its first two digits at positions 1
to 2 and its last two at 3 to 4. **Choose the simplest tool that is
correct.** A regex is for shapes that vary in length; fixed positions
are easier with `str_sub()`.

### 3.5 Extracting what matched: `str_extract()` and `str_extract_all()`

``` r
str_extract(countries[1:5], "^\\w+")
```

    ## [1] "Afghanistan" "Albania"     "Algeria"     "American"    "Andorra"

``` r
str_extract_all("Bonaire, Saint Eustatius and Saba", "[A-Z]\\w+")
```

    ## [[1]]
    ## [1] "Bonaire"   "Saint"     "Eustatius" "Saba"

- `str_extract()` returns the **first match** in each string: `"^\\w+"`
  is the first word (a run of word characters from the start).
- `str_extract_all()` returns **all matches** as a list: `"[A-Z]\\w+"`
  is a capital letter followed by letters, i.e. every capitalised word.

### 3.6 Groups and back-references: rearranging text

``` r
with_brackets <- countries[str_detect(countries, "\\(")]
str_match(with_brackets, "\\((.*)\\)")[, 2]
```

    ## [1] "Plurinational State of" "Islamic Republic of"    "Federated States of"   
    ## [4] "Dutch part"             "Bolivarian Republic of"

The pattern `\\((.*)\\)` says: a real opening bracket, then **anything**
captured in a group, then a real closing bracket. Column 2 of the result
holds just the **content in brackets**: “Plurinational State of”,
“Islamic Republic of”, “Federated States of”, “Dutch part”, “Bolivarian
Republic of”.

To rearrange, refer to a captured group by number (`\\1`, `\\2`) in
`str_replace()`:

``` r
str_replace("Iran (Islamic Republic of)", "^(\\w+) \\((.*)\\)$", "\\2: \\1")
```

    ## [1] "Islamic Republic of: Iran"

Group 1 is `Iran`, group 2 is `Islamic Republic of`, so `"\\2: \\1"`
produces `"Islamic Republic of: Iran"`.

### 3.7 More shapes in the country names

``` r
# two capital letters at the start
countries[str_detect(countries, "^[A-Z]{2}")]
```

    ## [1] "US Virgin Islands"

``` r
# any character that is not a letter or a space
countries[str_detect(countries, "[^A-Za-z ]")]
```

    ##  [1] "Bolivia (Plurinational State of)"     
    ##  [2] "Bonaire, Saint Eustatius and Saba"    
    ##  [3] "China, Hong Kong SAR"                 
    ##  [4] "China, Macao SAR"                     
    ##  [5] "Cote d'Ivoire"                        
    ##  [6] "Democratic People's Republic of Korea"
    ##  [7] "Guinea-Bissau"                        
    ##  [8] "Iran (Islamic Republic of)"           
    ##  [9] "Lao People's Democratic Republic"     
    ## [10] "Micronesia (Federated States of)"     
    ## [11] "Serbia & Montenegro"                  
    ## [12] "Sint Maarten (Dutch part)"            
    ## [13] "Timor-Leste"                          
    ## [14] "Venezuela (Bolivarian Republic of)"

``` r
# a doubled letter ("rr", "ss", "ll"...)
sum(str_detect(countries, "(.)\\1"))
```

    ## [1] 19

- `[^A-Za-z ]` is “a character that is **not** a letter or a space”:
  this finds names with brackets, commas, hyphens, apostrophes or an
  ampersand (14 names), including `"Serbia & Montenegro"` and
  `"Timor-Leste"`. Those characters often make joins fail.
- `(.)\\1` is “any character, then **the same character again**”: the
  group captures one character and `\\1` demands a repeat. 19 names have
  a doubled letter (Andorra, Anguilla, Cameroon, Greece…).

### 3.8 Choosing how much to match: greedy against lazy

``` r
x <- "United Kingdom of Great Britain and Northern Ireland"

str_extract(x, "^.*o")     # greedy: as much as possible
```

    ## [1] "United Kingdom of Great Britain and No"

``` r
str_extract(x, "^.*?o")    # lazy: as little as possible
```

    ## [1] "United Kingdo"

`.*` is **greedy**: it takes as much text as it can and then backs up to
the **last** “o” it can find, giving
`"United Kingdom of Great Britain and No"`. Adding `?` makes it
**lazy**: it stops at the **first** “o”, giving `"United Kingdo"`. This
difference decides most surprising results with `.*`: when your match is
too long, try `.*?`.

### 3.9 When you do not want a pattern: `fixed()`

``` r
str_detect(c("a.b", "axb"), "a.b")           # . means any character
```

    ## [1] TRUE TRUE

``` r
str_detect(c("a.b", "axb"), fixed("a.b"))    # exactly these characters
```

    ## [1]  TRUE FALSE

``` r
str_detect(c("a.b", "axb"), "a\\.b")         # escaped dot
```

    ## [1]  TRUE FALSE

In the first line the dot matches any character, so **both** strings
match. `fixed("a.b")` or an escaped dot `"a\\.b"` matches only the real
dot. Use `fixed()` whenever you search for an ordinary piece of text
that happens to contain special characters (a file name, a price, a
formula).

### 3.10 Case and options: `regex()`

``` r
sum(str_detect(countries, "^(north|south|east|west)"))
```

    ## [1] 0

``` r
sum(str_detect(countries, regex("^(north|south|east|west)", ignore_case = TRUE)))
```

    ## [1] 4

``` r
countries[str_detect(countries, regex("^(north|south|east|west)", ignore_case = TRUE))]
```

    ## [1] "Northern Mariana Islands" "South Africa"            
    ## [3] "South Sudan"              "West Bank and Gaza Strip"

Patterns are case-sensitive. Wrapping the pattern in
`regex(..., ignore_case = TRUE)` ignores case. The four hits are
Northern Mariana Islands, South Africa, South Sudan and West Bank and
Gaza Strip.

### 3.11 Putting it together: tidy the codes into a table

``` r
code_table <- tibble(code = codes) |>
  mutate(
    parts     = str_match(code, "^(sp|sn|ep|rel)_([mf])_(\\d+)$"),
    diagnosis = parts[, 2],
    sex       = parts[, 3],
    age_group = parts[, 4]
  ) |>
  select(-parts)

code_table |> slice(c(1, 8, 15, 29, 56))
```

    ## # A tibble: 5 × 4
    ##   code     diagnosis sex   age_group
    ##   <chr>    <chr>     <chr> <chr>    
    ## 1 sp_m_014 sp        m     014      
    ## 2 sp_f_014 sp        f     014      
    ## 3 sn_m_014 sn        m     014      
    ## 4 ep_m_014 ep        m     014      
    ## 5 rel_f_65 rel       f     65

`str_match()` gives a matrix, and `parts[, 2]` picks column 2 of it. We
have turned 56 pieces of text into a table with three real columns, the
same thing `pivot_longer()` achieved in Lesson 27 with `names_sep`, now
done by hand, so you understand what it does for you. When the names do
**not** have a neat separator, regex is the tool that still works.

------------------------------------------------------------------------

## 4. Common errors and how to read them

| What you see | What it means | Fix |
|----|----|----|
| `Error: Unmatched ( or [` / `missing closing bracket` | A special character in the pattern is not escaped or balanced | Escape with `\\(`, or use `fixed()` |
| `Error: '\d' is an unrecognized escape` | You wrote one backslash in an R string | Write `\\d` |
| Pattern matches too much | `.*` is greedy | Use `.*?` or a more exact set like `[^)]*` |
| Pattern matches nothing | Case, a space, or the wrong anchor `^`/`$` | Print a few real strings; try `regex(ignore_case = TRUE)`; remove anchors to test |
| `.` matches a real dot **and** everything else | `.` is a wildcard | Escape it `\\.` or use `fixed()` |
| `str_match()` gives `NA` rows | The string does not fit the pattern | Count with `sum(is.na(m[, 1]))` and inspect them |
| The pattern works in Python but not in R | The escaping differs | In R write each backslash twice |

**A habit that saves hours:** build a pattern **in small steps**. Test
`"^(sp|sn|ep|rel)"`, then add `_[mf]`, then add the rest, checking the
count of matches after each step.

------------------------------------------------------------------------

## 5. Practice

1.  How many of the 56 codes belong to **females** aged **15 to 24**?
    (Use `str_detect()` with one pattern.)
2.  Which country names contain **exactly one vowel** (a, e, i, o, u)?
    (Hint: count vowels with `str_count()` and keep the names where the
    count is 1.)
3.  Extract the **last word** of each country name and show the five
    most common last words.
4.  A hospital file has these patient codes:
    `c("TB-001", "TB-17", "tb-045", "HIV-003", "TB_022")`. Write one
    pattern that accepts only codes shaped like `TB-` followed by
    exactly **three digits**, in capital letters. Which codes pass?

<details>

<summary>

Show answers
</summary>

``` r
# 1
sum(str_detect(codes, "_f_1524$"))
```

    ## [1] 4

``` r
# 2
countries[str_count(countries, "[aeiouAEIOU]") == 1]
```

    ## [1] "Chad"       "Cyprus"     "Egypt"      "Kyrgyzstan"

``` r
# 3
tibble(country = countries) |>
  mutate(last_word = str_extract(country, "\\w+$")) |>
  count(last_word, sort = TRUE) |>
  head(5)
```

    ## # A tibble: 5 × 2
    ##   last_word     n
    ##   <chr>     <int>
    ## 1 Islands       9
    ## 2 Republic      5
    ## 3 <NA>          5
    ## 4 Guinea        3
    ## 5 Congo         2

``` r
# 4
ids <- c("TB-001", "TB-17", "tb-045", "HIV-003", "TB_022")
ids[str_detect(ids, "^TB-\\d{3}$")]
```

    ## [1] "TB-001"

**Notice in answer 3** that five names give `NA` as the last word. The
pattern `\\w+$` demands that the string **ends** with letters, but those
five names end with a closing bracket (`"Iran (Islamic Republic of)"`).
`NA` is the pattern telling you it did not fit: always count the `NA`s
after `str_extract()` or `str_match()`. (Fix: remove the bracket part
first, as in Lesson 35.)

</details>

------------------------------------------------------------------------

## 6. Recap

- A regular expression describes a **shape**: `^` start, `$` end, `.`
  any character, `\\d` digit, `[ ]` a set, `+ * ?` how many times, `|`
  or, `( )` group and capture.
- `str_detect()` asks “does it match?”, `str_match()` returns the
  captured groups, `str_extract()` returns the matched text,
  `str_replace()` can use `\\1`, `\\2` to rearrange.
- `.*` is greedy; add `?` to make it lazy. Use `fixed()` for plain text
  and `regex(ignore_case = TRUE)` for case-insensitive search.
- Validate a whole column with one pattern and `sum(str_detect(...))`:
  the count shows at once whether any value breaks the rule.
- Build patterns in small steps and test each step.

## 7. What comes next

Text is only one kind of “messy” column. In **Lesson 37** we turn the
next one into real numbers: **dates**. We will use real Australian AIDS
surveillance data (2843 patients) to calculate how long people survived
after diagnosis, with the `lubridate` package.

**My own idea for you:** keep a “regex notebook” with one line for every
pattern that solved a real problem for you (what it matches, what it
should not match, one example). Within a few months you will have your
own cheat sheet, tested on your own data, which is far more useful than
any list from a book.
