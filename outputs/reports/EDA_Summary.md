# EDA Summary - Titanic Passenger Survival

*InternCircle Project 01 | Data Science & AI*

## Dataset
891 passengers and 15 columns (Seaborn `titanic` dataset). Cleaning: missing `age` (177 values) filled with the
median of the same class and sex; `deck` (77.2% missing) dropped; `embarked` (2 values) filled with the mode
(S); 118 duplicate rows kept because the data has no unique passenger ID. No rows were removed.

## Overall survival
342 of 891 passengers survived (**38.4%**); 549 did not (**61.6%**).

## Finding 1 - Did women survive more frequently than men?
**Yes - women survived at about 74% compared with about 19% for men (p < 0.001).**

Women: 233 of 314 survived (74.2%). Men: 109 of 577 survived (18.9%). The gap is 55.3 percentage points; women's survival rate was 3.9 times the men's rate.

*Interpretation:* Sex is very strongly associated with survival on the Titanic. This fits the historical 'women and children first' boarding approach, but our data only shows the association and cannot prove that this rule was the cause.

| Gender | Passengers | Survivors | Non-survivors | Survival rate (%) | Share of all passengers (%) |
| --- | --- | --- | --- | --- | --- |
| female | 314.0 | 233.0 | 81.0 | 74.2 | 35.2 |
| male | 577.0 | 109.0 | 468.0 | 18.9 | 64.8 |

## Finding 2 - Did passenger class influence survival rates?
**Yes - First class passengers survived at about 63%, Second class 47% and Third class 24% (p < 0.001).**

Ranking by survival rate: First > Second > Third. First class survived 38.8 percentage points more often than Third class. Women survived more often than men in every class: yes.

*Interpretation:* Survival went down with every step down in class, so ticket class is strongly associated with survival. Class is linked to other things (where cabins were located, age, sex), so the data cannot tell us that class itself caused survival.

| Class | Passengers | Survivors | Non-survivors | Survival rate (%) | Share of all passengers (%) |
| --- | --- | --- | --- | --- | --- |
| First | 216.0 | 136.0 | 80.0 | 63.0 | 24.2 |
| Second | 184.0 | 87.0 | 97.0 | 47.3 | 20.7 |
| Third | 491.0 | 119.0 | 372.0 | 24.2 | 55.1 |

## Finding 3 - Was passenger age related to survival?
**Yes, somewhat - Child passengers survived at about 58% versus about 23% for Senior passengers (p = 0.004), although age's straight-line correlation with survival is weak (r = -0.06).**

Highest: Child (58.0%). Lowest: Senior (22.7%) - a difference of 35.3 percentage points. Overall straight-line correlation between age and survival: r = -0.06. Using only recorded ages, the highest-survival group is Child (58.0%) - the same group as with filled ages.

*Interpretation:* Age is related to survival mainly at the extremes of the age range (Child highest, Senior lowest), so it is a modest factor compared with sex and class. About 19.9% of ages were estimated, so these results are slightly less certain, and this is an association - age alone is not proven to have caused survival.

| Age group | Passengers | Survivors | Non-survivors | Survival rate (%) | Share of all passengers (%) |
| --- | --- | --- | --- | --- | --- |
| Child | 69.0 | 40.0 | 29.0 | 58.0 | 7.7 |
| Teen | 70.0 | 30.0 | 40.0 | 42.9 | 7.9 |
| Adult | 602.0 | 217.0 | 385.0 | 36.0 | 67.6 |
| Middle-aged | 128.0 | 50.0 | 78.0 | 39.1 | 14.4 |
| Senior | 22.0 | 5.0 | 17.0 | 22.7 | 2.5 |

## Other statistics
* Mean age: 29.1 years; median age: 26.0 years (after filling missing ages).
* Mean / median age using recorded ages only: 29.7 / 28.0.
* Gender mix: 64.8% male, 35.2% female.
* Class mix: 24.2% First, 20.7% Second, 55.1% Third.
* Correlations with survival: Female +0.54, Passenger class -0.34, Fare +0.26, Parents/children +0.08, Age -0.06, Siblings/spouses -0.04.

## Conclusion
The Titanic data shows clear survival differences between groups. Women (74.2%) survived far more often than men (18.9%); First class passengers (63.0%) survived far more often than Third class passengers (24.2%); and age mattered mostly at the extremes (Child 58.0% vs Senior 22.7%). These are associations found in observational data - they do not prove that sex, class or age caused survival. Limitations: 19.9% of ages were estimated from class and sex medians, and the dataset has no unique passenger identifier, so duplicate rows were kept. Further work could test several factors together with a statistical model.

> **Correlation is not causation.** These results describe patterns in historical data; they do not prove why individual passengers survived.
