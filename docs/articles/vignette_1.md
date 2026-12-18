# Vignette 1 - Waterborne Illness Outbreaks

## Water-borne Illness Outbreak Lethality and Water Type

### Overview and Research Question:

Motivated by CDC NORS surveillance findings that showed that 4% of
drinking water–associated illness cases resulted in at least one death
(with Legionella largely responsible) ([Kunz et al.
2024](#ref-Kunz2024)), I formulated the following research question to
explore the relationship between water type and outbreak lethality: is
water type associated with the presence of \>= 1 deaths stemming from
the outbreak, after adjusting for etiology and illnesses as potential
confounders? In order to investigate this relationship (at least
according to the data available), I chose to perform a logistic
regression analysis, with \>= 1 deaths as the binary outcome and water
type as a categorical predictor. Coefficient estimates resulting from
the fitted model were interpreted accordingly.

### Code and data setup

``` r

library("dplyr")
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r

library("httr")
library("purrr")
library("ggplot2")

# analysis 1
data(waterborne, package = "finalproject") # once package is installed

# some pre-processing steps to get the data into a friendly data.frame format
waterborne_df <- bind_rows(lapply(waterborne, function(row_data) {
  data.frame(row_data) %>% 
    select(-c(`X.id`, `X.version`, `X.created_at`, `X.updated_at`))
}))
```

### Exploratory Data Analysis and Descriptive Statistics

``` r

waterborne_df_analysis <- waterborne_df %>% 
  filter(grepl("Drinking water", water_exposure)) %>% 
  mutate(deaths = as.numeric(deaths), 
         illnesses = as.numeric(illnesses),
         death_occurred = ifelse(deaths > 0, 1, 0), 
         etiology = as.factor(etiology)) %>% 
  select(water_exposure, water_type, deaths, death_occurred, illnesses, etiology) %>% 
  filter(!grepl("Unknown|Tub|Pool", water_type)) %>% 
  filter(!is.na(water_type)) %>% 
  mutate(water_type = ifelse(grepl(";", water_type), "Multiple", water_type))

waterborne_df_analysis %>% pull(water_type) %>% unique() # to see all of the different water types we will consider in this analysis
```

    [1] "Community"                   "Individual/Private"
    [3] "Other"                       "Commercially-Bottled"
    [5] "Multiple"                    "Bulk Water Purchase"
    [7] "Non-Transient Non-Community" "Transient Noncommunity"     

From the overall available data set, a subset of the data set was
created that would serve as our analysis data set. It is important to
note that in this process, the following water type categories were
excluded: “Hot Tub/Spa/Whirlpool”, “Pool - Other Swimming Pool”, and
“Unknown”. Further, any outbreak with a water type value that included
more than one type was assigned a value of “Multiple”. After excluding
these, we were left with 8 different water type predictor categories.
Regarding the outcome variable, a new variable named “death_occurred”
was created that was defined as 1 if \>=1 death was recorded, and 0 if
no deaths were recorded. Regarding the predictors, illnesses was coded
as a numeric predictor and etiology was coded as a categorical factor
variable. The resulting subset dataset contained 1,196 rows
(i.e. different waterborne illness outbreaks). Since in this case I
chose to use a logistic regression model, we are modeling the log odds
of the outbreak resulting in \>=1 death (versus not), the exploratory
data analysis I chose to include consisted primarily of bar charts with
proportion of outbreaks resulting in \>=1 death for different subgroups.
Please refer to the summary table(s) and figures below:

``` r

# some EDA: 

# overall proportion of outbreaks with >=1 deaths, by water type, table
death_prop_by_water_type_v1 <- waterborne_df_analysis %>%
  group_by(water_type) %>%
  summarise(
    n_outbreaks = n(),
    n_deaths = sum(death_occurred, na.rm = TRUE),
    prop_deaths_pct = 100*round(mean(death_occurred, na.rm = TRUE), 3),
  ) %>%
  arrange(desc(prop_deaths_pct))
```

From the results of the above summary table, the decision was made to
incorporate the outbreaks from those low-sample size water type
categories into the “Other” category; this decision was made primarily
due to their proportions of \>= 1 death being either 0% or 100%, which
is not ideal for the following logistic regression. The categories of
water type that were absorbed into “Other” include: Bulk Water Purchase,
Commercially-Bottled, Non-Transient Non-Community, and Transient
Noncommunity. Another data decision I made was to collapse the 100 or so
categories for the etiology confounder variable into just a single
binary classifier, since most of the outbreaks resulting in death
stemmed from Legionella-related illnesses. Thus, the final categories
for this confounder variable were set to (via the code below) Legionella
vs Other.

``` r

categories_to_observe <- c("Bulk Water Purchase", "Non-Transient Non-Community", "Transient Noncommunity", "Commercially-Bottled")

waterborne_df_analysis_final <- waterborne_df_analysis %>% 
  filter(
    !is.na(death_occurred), 
    !is.na(etiology),
    etiology != "",
    !grepl("Unknown", etiology, ignore.case = TRUE) # not considering Unknown outbreaks
  ) %>% 
  mutate(
    water_type = as.factor(ifelse(water_type %in% categories_to_observe, 
                                  "Other", 
                                  water_type)),
    etiology = factor(
      ifelse(grepl("Legionella", etiology, ignore.case = TRUE), "Legionella",
              "Other"), levels = c("Other", "Legionella") # setting "Other etiology" as reference level
    )
  )

waterborne_df_analysis_final %>% pull(water_type) %>% unique()
```

    [1] Community          Individual/Private Other              Multiple
    Levels: Community Individual/Private Multiple Other

``` r

death_prop_by_water_type_v2 <- waterborne_df_analysis_final %>%
  group_by(water_type) %>%
  summarise(
    n_outbreaks = n(),
    n_deaths = sum(death_occurred, na.rm = TRUE),
    prop_deaths_pct = 100*round(mean(death_occurred, na.rm = TRUE), 3),
  ) %>%
  arrange(desc(prop_deaths_pct))

death_prop_by_etiology <- waterborne_df_analysis_final %>%
  group_by(etiology) %>%
  summarise(
    n_outbreaks     = n(),
    n_deaths        = sum(death_occurred, na.rm = TRUE),
    prop_deaths_pct = 100 * round(mean(death_occurred, na.rm = TRUE), 3),
    .groups         = "drop"
  ) %>%
  arrange(desc(prop_deaths_pct)) %>%
  mutate(etiology = reorder(etiology, prop_deaths_pct))

# overall probability of >=1 deaths
waterborne_df_analysis_final %>% pull(death_occurred) %>% mean()
```

    [1] 0.1631016

``` r

waterborne_df_analysis_final %>% pull(death_occurred) %>% median()
```

    [1] 0

``` r

hist(waterborne_df_analysis_final$death_occurred)
```

![](vignette_1_files/figure-html/unnamed-chunk-4-1.png)

``` r

# bar plot showing the different ">=1 death" proportions among the 5 water type categories
ggplot(death_prop_by_water_type_v2, aes(x = reorder(water_type, prop_deaths_pct), y = prop_deaths_pct)) +
  geom_col(fill = "#1f77b4", width = 0.7) +
  geom_text(
    aes(label = sprintf("%.1f%% (%d/%d)", prop_deaths_pct, n_deaths, n_outbreaks)),
    hjust = -0.1,
    size  = 3.5
  ) +
  coord_flip() +
  scale_y_continuous(
    labels = scales::percent_format(accuracy = 1, scale = 1),
    expand = expansion(mult = c(0, 0.25))
  ) +
  labs(
    title = "Proportion of Outbreaks with >= 1 Death, per Water Type",
    x     = "Water Type",
    y     = "Proportion of Outbreaks with >= 1 Death"
  ) +
  theme_minimal()
```

![](vignette_1_files/figure-html/unnamed-chunk-4-2.png)

``` r

# exploration of illnesses confounder variable
summary(waterborne_df_analysis_final$illnesses) # data is very heavy/dense towards 0, and right skewed
```

         Min.   1st Qu.    Median      Mean   3rd Qu.      Max.
         2.00      3.00      7.00    652.95     33.25 403000.00 

``` r

ggplot(waterborne_df_analysis_final, aes(
  x = factor(death_occurred, labels = c("0 deaths", ">= 1 death")),
  y = illnesses
)) +
  geom_boxplot(fill = "#3b82f6", alpha = 0.65, outlier.alpha = 0.4) +
  scale_y_log10(
    breaks = c(1, 10, 100, 1000, 10000),
    labels = scales::comma
  ) +
  labs(
    title = "Distribution of Illnesses by Mortality Status",
    x     = "Outbreak Outcome",
    y     = "Number of Illnesses (log10 scale)"
  ) +
  theme_minimal()
```

![](vignette_1_files/figure-html/unnamed-chunk-4-3.png)

``` r

# exploration of etiology confounder variable (in a similar fashion that )
ggplot(death_prop_by_etiology, aes(x = reorder(etiology, prop_deaths_pct), y = prop_deaths_pct)) +
  geom_col(fill = "#1f77b4", width = 0.7) +
  geom_text(
    aes(label = sprintf("%.1f%% (%d/%d)", prop_deaths_pct, n_deaths, n_outbreaks)),
    hjust = -0.1,
    size  = 3.5
  ) +
  coord_flip() +
  scale_y_continuous(
    labels = scales::percent_format(accuracy = 1, scale = 1),
    expand = expansion(mult = c(0, 0.25))
  ) +
  labs(
    title = "Proportion of Outbreaks with >= 1 Death, per Etiological Response",
    x     = "Etiological Response",
    y     = "Proportion of Outbreaks with >= 1 Death"
  ) +
  theme_minimal()
```

![](vignette_1_files/figure-html/unnamed-chunk-4-4.png)

``` r

# explore potential confounder by illness breakdown by water type (that potential assocation)
etiology_by_water_type <- waterborne_df_analysis_final %>%
  group_by(water_type) %>%
  summarise(
    n_outbreaks    = n(),
    n_legionella   = sum(etiology == "Legionella"),
    pct_legionella = round(100 * mean(etiology == "Legionella"), 1),
    .groups        = "drop"
  ) %>%
  arrange(desc(pct_legionella))

etiology_by_water_type
```

    # A tibble: 4 × 4
      water_type         n_outbreaks n_legionella pct_legionella
      <fct>                    <int>        <int>          <dbl>
    1 Community                  530          305           57.5
    2 Multiple                     6            3           50
    3 Individual/Private          71           14           19.7
    4 Other                      141           13            9.2

After excluding outbreaks with missing (NA) outcomes or missing/unknown
etiologies (n = 748 outbreaks remaining), lethality (i.e. proportion of
outbreaks with \>=1 death) varied substantially across water types, with
“Community” accounting for the most outbreaks and the highest lethality
rate (112/530, or 21.1%), followed by “Multiple” (1/6, 16.7%),
“Individual/Private” (6/71, 8.5%), and the “Other” group (3/141, 2.1%).
The number of illnesses per outbreak (in essence, the size of the
outbreak) was heavily right-skewed (median 7.0, IQR 3.0–33.25, mean
652.95, max 403,000), and Legionella prevalence differed dramatically by
water type, with 57.5% (305/530) of “Community” and 50.0% (3/6) of
“Multiple” outbreaks compared with 19.7% (14/71) of “Individual/Private”
and 9.2% (13/141) of “Other” outbreaks. This demonstrates the need to
include this variable as a potential confounder.

### Statistical Analysis (Regression)

``` r

# logistic regression model below, where water_type is the main effect, and illnesses and etiology are the confounding variables 
water_type_death_mod = glm(death_occurred ~ water_type + illnesses + etiology, family = binomial(), data = waterborne_df_analysis_final)

summary(water_type_death_mod)
```

    Call:
    glm(formula = death_occurred ~ water_type + illnesses + etiology,
        family = binomial(), data = waterborne_df_analysis_final)

    Coefficients:
                                   Estimate Std. Error z value Pr(>|z|)
    (Intercept)                  -3.136e+00  3.120e-01 -10.051  < 2e-16 ***
    water_typeIndividual/Private -2.044e-01  4.813e-01  -0.425   0.6710
    water_typeMultiple           -1.634e-01  1.176e+00  -0.139   0.8895
    water_typeOther              -1.323e+00  6.217e-01  -2.128   0.0334 *
    illnesses                     4.615e-05  2.544e-04   0.181   0.8561
    etiologyLegionella            2.440e+00  3.260e-01   7.486 7.08e-14 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 665.39  on 747  degrees of freedom
    Residual deviance: 530.41  on 742  degrees of freedom
    AIC: 542.41

    Number of Fisher Scoring iterations: 9

``` r

# reduced model without water_type
mod_no_water_type <- glm(death_occurred ~ illnesses + etiology, family = binomial(), data = waterborne_df_analysis_final
)

# Likelihood-ratio test: this is now performed to check whether adding water_type to the model improves the model fit at all, which is testing whether H0 all the indicator variables for water type are 0, vs. whether they are not. The below calculate a LRT statistic, which we can then compare to our Chi Square distribution (this is an alternative to checking each individual water_type indiciator Wald test p-value, so that we can look at just one singular p-value).
anova(mod_no_water_type, water_type_death_mod, test = "Chisq")
```

    Analysis of Deviance Table

    Model 1: death_occurred ~ illnesses + etiology
    Model 2: death_occurred ~ water_type + illnesses + etiology
      Resid. Df Resid. Dev Df Deviance Pr(>Chi)
    1       745     536.56
    2       742     530.41  3   6.1442   0.1048

From the results of the L.R.T. (performed via the anova function in R),
we obtain a p-value of 0.1048. Since this value is \> .05 (our standard
cut off), we are unable to reject the null hypothesis, which is that
water type is not associated with the probability of a particular
outbreak resulting in \>=1 death or not.

### Discussion and Interpretations

From the results of our likelihood-ratio test (LRT), according to the
data analyzed in this analysis, we were able to say that there is no
evidence of a statistically significant association between the type of
water containing the pathogen, and the probability that an outbreak will
result in \>=1 death. However, although our p-value was \>.05, it was
still close, which may potentially prompt others to explore this topic
further, potentially with a greater sample in order to try and detect a
more significant effect.

### Limitations and Future Exploration Suggestions

The objective of this analysis was to determine if the water type of a
waterborne illness outbreak impacted the chance of said outbreak
resulting in deaths. Overall, based on the data analyzed here, no
evidence was found to support this idea. However, no specific relative
associations were explored here (i.e. the difference between the water
types of Community and Individual/Private, specifically), as I was
simply approaching the broad, general relationship. Further more
targeted analyses could be performed to look into these 1 to 1
comparisons, to find out if anything is there. Regarding the limitations
of this analysis, there are several. First and foremost, one can point
to the drastically unequal sample sizes among water type categories, as
a problematic start. For instance, there were 530 outbreak data points
of type “Community”, but just 71 outbreak data points of type
Individual/Private. While this imbalance does not necessarily lead to
biased estimates, in future analyses more time could be taken to get
these counts closer to each other. Another limitation here is how
missing and “Unknown” data was handled. For the purposes of this
project, all missing and unknown data was excluded, without thorough
discussion of the category of the missing data (i.e. whether it was
MCAR, MAR, or MNAR). In future explorations, a more thorough discussion
and thought process for handling this missing data could be considered.
Lastly, one final limitation may be regarding how I handled the etiology
confounder variable; although compressing all of the categories into
just Legionella and Other made sense in this analysis, it does neglect
the information carried by separate non-Legionella broad categories of
pathogen. This may factor into future analyses on this topic as well.

Kunz, Jasen M., Hannah Lawinger, Shanna Miko, et al. 2024. “Surveillance
of Waterborne Disease Outbreaks Associated with Drinking Water - United
States, 2015-2020.” *Morbidity and Mortality Weekly Report. Surveillance
Summaries (Washington, D.C. : 2002)* (United States) 73 (1): 1–23.
<https://doi.org/10.15585/mmwr.ss7301a1>.
