# Vignette 2 - Age-Adjusted Firearm Mortality

## Change in Age-Adjusted Firearm Mortality Rates, per US Census Region

### Overview and Research Question:

From the CDC WONDER (Wide-ranging Online Data for Epidemiologic
Research) database, data were obtained and analyzed that showed that
although national (overall) age-adjusted firearm mortality rates
remained fairly constant from 1999 up until 2014 (when they started to
increase), the timing of this shift varied across states, with several
subgroups and states showing increases before 2014 ([Bailey et al.
2019](#ref-Bailey2019)). One potential cause of this geographic
divergence is firearm policy and legislation that vary at state level.
On this topic, RAND’s The Science of Gun Policy (4th ed., 2024)
documents findings across a slew of studies that look at the impact of
various law and policy categories, including: child-access prevention,
stand-your-ground, shall-issue, waiting period, etc ([RAND Corporation
2024](#ref-RAND2024)). For instance, regarding stand-your-ground laws,
several recent studies reported statistically significant increases in
(specifically) firearm homicide rates (IRR = 1.08, 95% CI (1.03, 1.13)
and (1.01, 1.15), respectively) as a consequence of such laws ([Degli
Esposti et al. 2022](#ref-DegliEsposti2022); [McClellan and Tekin
2017](#ref-McClellanTekin2017)). This geography-based heterogeneity in
both mortality trends and legislative evidence motivates the following
research question: has the age-adjusted firearm mortality rate changed
differently, from 2005 to 2024, across the various US census regions? In
other words, should we consider census region as an effect modifier in
the association between time (year) and age-adjusted firearm mortality
rate? A linear regression model based statistical analysis was
performed, and the significance level of the interaction terms was
assessed in order to answer this question (according to the available
data).

### Code and data setup

``` r

library(ggplot2)
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r

data(cdcfiremort, package = "finalproject")
```

### Exploratory Data Analysis and Descriptive Statistics

The first step in my pre-processing for analysis was to create a new
census region variable, that would be used as the potential effect
modifier variable. This variable included the following 4 categories:
Northeast, South, Midwest, and West.

``` r

cdcfiremort_analysis <- cdcfiremort %>% 
  mutate(region = case_when(
    Location %in% c(
      "Connecticut", "Maine", "Massachusetts", "New Hampshire",
      "New Jersey", "New York", "Pennsylvania", "Rhode Island", "Vermont"
    ) ~ "Northeast",
    Location %in% c(
      "Alabama", "Arkansas", "Delaware", "District of Columbia", "Florida",
      "Georgia", "Kentucky", "Louisiana", "Maryland", "Mississippi",
      "North Carolina", "Oklahoma", "South Carolina", "Tennessee",
      "Texas", "Virginia", "West Virginia"
    ) ~ "South",
    Location %in% c(
      "Alaska", "Arizona", "California", "Colorado", "Hawaii", "Idaho",
      "Montana", "Nevada", "New Mexico", "Oregon", "Utah", "Washington", "Wyoming"
    ) ~ "West",
    Location %in% c(
      "Illinois", "Indiana", "Iowa", "Kansas", "Michigan", "Minnesota",
      "Missouri", "Nebraska", "North Dakota", "Ohio", "South Dakota", "Wisconsin"
    ) ~ "Midwest",
    TRUE ~ NA_character_
  )) %>% 
  rename(year = YEAR, 
         death_rate = Death.Rate) %>% 
  mutate(region = factor(region, levels = c("Northeast", "Midwest", "South", "West"))) %>% 
  select(death_rate, year, region)

# eda, exploration of changing firearm mortality rates, by region - scatter plot, 
# points colored by region, with a bit of transparency, and trendlines for each (also colored)
ggplot(cdcfiremort_analysis, aes(x = year, y = death_rate, color = region)) +
  geom_jitter(width = 0.2, alpha = 0.45, size = 1.8) +
  geom_smooth(method = "lm", se = FALSE, linewidth = 1.1) +
  labs(
    title = "Age-Adjusted Firearm Mortality Rate Over Time, by US Census Region (2005–2024)",
    x     = "Year",
    y     = "Age-Adjusted Mortality Rate (per 100,000)",
    color = "Region"
  ) +
  theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](vignette_2_files/figure-html/unnamed-chunk-2-1.png)

``` r

# some descriptive statistics of the variables
summary(cdcfiremort_analysis$death_rate)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.
       2.10   10.40   13.50   13.85   17.32   33.90 

``` r

table(cdcfiremort_analysis$region)
```

    Northeast   Midwest     South      West
          108       144       204       156 

``` r

# death rate summaries
cdcfiremort_analysis %>%
  group_by(region) %>%
  summarise(n = n(),
            mean = round(mean(death_rate, na.rm = TRUE), 2),
            sd = round(sd(death_rate, na.rm = TRUE), 2),
            median = round(median(death_rate, na.rm = TRUE), 2),
            min = min(death_rate, na.rm = TRUE),
            max = max(death_rate, na.rm = TRUE),
            .groups = "drop"
  )
```

    # A tibble: 4 × 7
      region        n  mean    sd median   min   max
      <fct>     <int> <dbl> <dbl>  <dbl> <dbl> <dbl>
    1 Northeast   108  7.36  3.45   5.55   3    14.8
    2 Midwest     144 12.7   3.63  12.2    6.6  24.2
    3 South       204 17.1   4.73  16.6    8.8  33.9
    4 West        156 15.1   5.76  15.2    2.1  27.8

``` r

ggplot(cdcfiremort_analysis, aes(x = reorder(region, death_rate, FUN = median), y = death_rate, fill = region)) +
  geom_boxplot(alpha = 0.7, show.legend = FALSE) +
  labs(
    title = "Distribution of Age-Adjusted Firearm Mortality Rate, by Census Region",
    x     = "Census Region",
    y     = "Age-Adjusted Mortality Rate (per 100,000)"
  ) +
  theme_minimal()
```

![](vignette_2_files/figure-html/unnamed-chunk-2-2.png)

In the final data set prepped for analysis, the number of observations
was n = 612. Across the full study period, being 2005 - 2024, the
age-adjusted firearm mortality rate had a mean of 13.85 per 100,000
(median = 13.50, IQR: 10.40–17.32, range: 2.10–33.90) with 108, 144,
204, and 156 (state-year) observations in the Northeast, Midwest, South,
and West groups, respectively. When stratified by region, the South
displayed the highest mean mortality rate (of 17.11), followed by the
West (15.13), Midwest (12.72), and Northeast (7.36). The region-colored
scatter plot with linear trend lines and the side-by-side boxplots
indicate distinct baseline levels and (in the scatter plot specifically)
potentially different rate slopes across the various regions. It is this
plot in the full exploratory data analysis that most motivates the
research question of this vignette, that is to statistically check
wheter based on these data, US census region is an effect modifier in
the relationship (slope) between time (year) and age-adjusted firearm
mortality. Additionally, because it is clear that the Northeast region
has the flattest slope of all the regions (and since it has the lowest
baseline level), I chose to set this as the reference group.

### Statistical Analysis (Regression)

``` r

mort_rate_year_mod <- lm(death_rate ~ year*region, data = cdcfiremort_analysis)
summary(mort_rate_year_mod)
```

    Call:
    lm(formula = death_rate ~ year * region, data = cdcfiremort_analysis)

    Residuals:
         Min       1Q   Median       3Q      Max
    -13.1767  -2.9108  -0.2252   2.7869  15.6511

    Coefficients:
                         Estimate Std. Error t value Pr(>|t|)
    (Intercept)        -214.04049  172.50493  -1.241   0.2152
    year                  0.10972    0.08549   1.283   0.1998
    regionMidwest      -421.18390  228.20257  -1.846   0.0654 .
    regionSouth        -491.87378  213.33579  -2.306   0.0215 *
    regionWest         -341.27446  224.40946  -1.521   0.1288
    year:regionMidwest    0.21138    0.11309   1.869   0.0621 .
    year:regionSouth      0.24860    0.10572   2.351   0.0190 *
    year:regionWest       0.17298    0.11121   1.555   0.1204
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 4.365 on 604 degrees of freedom
    Multiple R-squared:  0.4243,    Adjusted R-squared:  0.4177
    F-statistic:  63.6 on 7 and 604 DF,  p-value: < 2.2e-16

From the results of the linear regression model above, at the 0.05
significance level, we see that 1 of the 3 year:region interaction terms
is significant (p-value 0.019, for South vs Northeast), one is very
close to being significant (p-value = 0.0621, for Midwest vs Northeast),
and one is not significant (p-value = 0.120, for West vs Northeast).
Because of this, we can overall say that we reject the null hypothesis
regarding interaction, i.e. that there is evidence that region does
modify the relationship between year and age-adjusted firearm mortality
rate, according to these data in this analysis.

### Discussion and Interpretations

From the conclusion above, we can say, in answer to the research
question posed, that indeed the age-adjusted firearm mortality rate has
changed differently, from 2005 to 2024, across the various US census
regions. Specifically, when compared to the fairly constant rate of the
Northeast during that time period, the South changed differently to the
largest extent, followed by the Midwest and the West. Furthermore, for
all three of these, their age-adjusted firearm mortality rates rose more
quickly when compared to the Northeast.

### Limitations and Future Exploration Suggestions

Based on the discussions above, one natural next exploration would be a
fully fleshed out analysis comparing each region to one another (instead
of just the Northeast serving as the reference). Furthermore, the
results of this analysis may prompt further research into the root
causes leading to these discrepancies; for instance, several analyses
each investigating a specific policy and how it relates in context of
this data. Regarding the limitations of this analysis, one that
immediately stands out is that the states were grouped very broadly,
into only 4 regions here. For finer insight, one may want to extend the
idea of this analysis to a large number of sub-regions, to tease out the
heterogeneity between locations that was lost in the aggregating
performed in this specific analysis. Lastly, another big limitation here
was that the relationship between year and age-adjusted firearm
mortality rates was assumed to be linear; in future analyses, more
thought and exploration could go into modeling that main effect, for
each region, a little more flexibly and robustly.

Bailey, Hannah M., Yi Zuo, Feng Li, et al. 2019. “Changes in Patterns of
Mortality Rates and Years of Life Lost Due to Firearms in the United
States, 1999 to 2016: A Joinpoint Analysis.” *PloS One* (United States)
14 (11): e0225223. <https://doi.org/10.1371/journal.pone.0225223>.

Degli Esposti, Michelle, Douglas J. Wiebe, Antonio Gasparrini, and David
K. Humphreys. 2022. “Analysis of ‘Stand Your Ground’ Self-Defense Laws
and Statewide Rates of Homicides and Firearm Homicides.” *JAMA Network
Open* (United States) 5 (2): e220077.
<https://doi.org/10.1001/jamanetworkopen.2022.0077>.

McClellan, Chandler, and Erdal Tekin. 2017. “Stand Your Ground Laws,
Homicides, and Injuries.” *Journal of Human Resources* 52 (3): 621–53.
<https://doi.org/10.3368/jhr.52.3.0613-5723R2>.

RAND Corporation. 2024. *The Science of Gun Policy: A Critical Synthesis
of Research Evidence on the Effects of Gun Policies in the United
States*. 4th ed. RAND Corporation.
