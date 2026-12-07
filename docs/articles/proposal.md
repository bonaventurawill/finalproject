# BST260 Final Project Proposal

## Analysis 1:

### Research Question:

The following paper was chosen as a motivating bibliographic reference:
([Kunz et al. 2024](#ref-Kunz2024))

For the time period of 2015 - 2020, waterborne disease outbreak data
were collected via the National Outbreak Reporting System (NORS) to the
CDC that showed that 4% of drinking water-associated illness cases
resulted in deaths (with 88 deaths total), with the bacterium Legionella
largely responsible ([Kunz et al. 2024](#ref-Kunz2024)). Given that a
thorough understanding of the factors that contribute to this lethality
can drive effective outbreak response programs and public health
guidance, I formulated the following research question: within the
available CDC waterborne data set, among those outbreaks where drinking
water was responsible, how is water type related to the presence of \>=
1 death stemming from the outbreak, adjusting for etiology and
illnesses?

### Unit of Analysis and Population

The unit of analysis is a specific waterborne illness outbreak. The
original dataset was provided by the CDC, and for the purposes of this
analysis, the population at hand is all waterborne outbreaks in which
the type of exposure included drinking water. The sample size for this
population is 1286 (pre-removal of missing data, other decisions, etc.).

### Exposure Variable(s)

The exposure variable(s) in this analysis include our main effect ‘water
type’, as well as covariates (and potential confounders) etiology and
number of illnesses. Water type I will code as (nominal) categorical,
and will exclude units of analysis with missing information (or of
unknown type). Etiology will also be coded categorically, while
illnesses will be coded as (numeric) continuous. As for the main effect,
those outbreaks with either missing etiological or illness data will be
excluded.

### Outcome Variable

The outcome variable in this analysis will be coded into a binary
(dichotomous) outcome variable representing whether or not \>= 1 death
occurred from this outbreak. Therefore, it is dichotomous categorical,
and will be assessed via a logistic regression model.

### Confounder(s)

The potential confounders I choose to assess for this analysis include
etiology and illnesses. Regarding etiology, I choose this as different
pathogens vary in their lethality, and this etiology may also be
assocatied with the particular water type. It will be coded a nominal
categorical variables. Regarding illnesses, this serves as a proxy
covariate representing the spread (person-count wise) of the outbreak,
which influences the presence of \>=1 deaths of the outbreak, and may be
assocaited with water type.

## Analysis 2:

### Research Question:

Using the CDC WONDER (Wide-ranging Online Data for Epidemiologic
Research) database, data were retrieved and analyzed that showed that
while national age-adjusted firearm mortality rates remained fairly
constant from 1999 up until 2014 (when they began to increase), the
timing of this shift varied across states, with several subgroups and
states showing increases before 2014 ([Bailey et al.
2019](#ref-Bailey2019)). This geography-based heterogeneity in trends
motivates the following research question of mine: has the age-adjusted
firearm mortality rate changed differently, from 2005 to 2024, across
different US census regions? Put another way, is census region an effect
modifier in the relationship between time and age-adjusted firearm
mortality rate?

### Unit of Analysis and Population

The unit of analysis here is the specific firearm mortality information
for a particular state, for a particular year. The population is state
firearm mortality data between the years of 2005 and 2024, and is
provided in a dataset from the CDC.

### Exposure Variable(s)

Our main effect exposure variable will be continuous year, and will ran
from 2005 to 2024. I will code it as a numeric, continuous variable. Our
other covariate, for which we are assessing as a potential effect
modifier, will be a new variable (that I will defined and code) called
region. This will be coded as a (nominal) categorical variable, and will
have several categories.

### Outcome Variable

The outcome variable here is a continuous variable that represents the
age-adjusted firearm mortality rate (per 100,000 people).

### Confounder(s)

Due to how few variables are included in this CDC dataset, I am not
considering potential confounder covariates in this analysis.

Bailey, Hannah M., Yi Zuo, Feng Li, et al. 2019. “Changes in Patterns of
Mortality Rates and Years of Life Lost Due to Firearms in the United
States, 1999 to 2016: A Joinpoint Analysis.” *PloS One* (United States)
14 (11): e0225223. <https://doi.org/10.1371/journal.pone.0225223>.

Kunz, Jasen M., Hannah Lawinger, Shanna Miko, et al. 2024. “Surveillance
of Waterborne Disease Outbreaks Associated with Drinking Water - United
States, 2015-2020.” *Morbidity and Mortality Weekly Report. Surveillance
Summaries (Washington, D.C. : 2002)* (United States) 73 (1): 1–23.
<https://doi.org/10.15585/mmwr.ss7301a1>.
