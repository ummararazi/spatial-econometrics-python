<img width="649" height="470" alt="image" src="https://github.com/user-attachments/assets/4008f4b3-693a-4362-ad75-658b04e9d633" />

# Week 3 Guide: Spatial Panel Models

*Companion notes to the Week 3 notebook. Read the [Beginner's Guide](Beginners_Guide_Spatial_Econometrics.md) and the [Week 2 Guide](Week2_Guide_Model_Choice_and_W.md) first if you are new to spatial econometrics.*

**Author:** Dr. Ummara Razi, Center for Sustainable Development and Green Innovation Research, Bahçeşehir Cyprus University, and Institute of Energy Policy and Research (IEPRe), UNITEN Business School, Universiti Tenaga Nasional · [ummararazi.github.io](https://ummararazi.github.io) · [ORCID](https://orcid.org/0000-0002-5981-5736)

---

## 1. Why panels?

A cross-section is a single photograph. A panel is a series of photographs of the same places taken at different times.

That difference matters for spatial work. In Week 1, expensive counties sat next to expensive counties, and the model read this as a spillover. But some of that pattern is permanent: the Pacific coast, the Rocky Mountains, proximity to New York. These features make a whole region expensive and never change. A cross-section cannot separate them from genuine interaction between neighbours.

With a panel, each county can be compared **with itself** over time. Anything permanent about the county drops out. What remains is: when a county's income rose faster than usual, did its home values rise, and did its neighbours' home values rise too?

---

## 2. Fixed effects in plain words

A **county fixed effect** is a separate intercept for every county. It soaks up everything about that county that does not change during the study period, whether or not we can measure it.

A **year fixed effect** is a separate intercept for every year. It soaks up shocks that hit all counties at once: national interest rates, inflation, a recession.

A model with both is called a **two-way fixed effects** model. In practice, the computer does not estimate thousands of intercepts. It **demeans** the data instead: subtract each county's average and each year's average from every variable. Regressions on the demeaned data give the same slope estimates.

| What is removed | How | What is left for estimation |
|---|---|---|
| Nothing (pooled) | — | Differences between counties and over time |
| County effects | Subtract each county's average | Changes within each county |
| County and year effects | Subtract county and year averages | Changes within each county, relative to the national trend |

---

## 3. Between and within variation

Fixed effects only use **within** variation: how each county moves around its own average. Before estimating, check how much of each variable's variation is within counties.

If a variable hardly changes over time (for example, land area, or density in a stable rural county), fixed effects leave little to identify its effect, and estimates become imprecise. This is not a flaw of the method; it is the honest cost of removing permanent confounders.

---

## 4. Choosing the time periods

The ACS 5-year estimates are released every year, but each release averages five years of surveys. Releases one year apart share four years of data, so they are almost the same numbers. Using them as separate periods would make it look as if there is far more information than there really is.

The notebook uses three releases that do not overlap: 2008–2012, 2013–2017 and 2018–2022.

**What three periods can and cannot do:**

| Model | OK with T = 3? | Why |
|---|---|---|
| Static fixed-effects spatial panel | Yes | N is large (about 3,000), which is what these estimators need |
| Random-effects spatial panel | Yes, but test it | Requires effects uncorrelated with X, which is rarely true for counties |
| Dynamic spatial panel (lagged y) | No | Short panels with lagged y and fixed effects are biased (Nickell bias); these models need many more periods |

---

## 5. Why the Lee–Yu correction matters

Demeaning uses up information. With T periods, each county's average is estimated from those same T observations, so only T − 1 independent pieces of information remain per county.

The usual maximum likelihood estimator ignores this. With T = 3 it underestimates the error variance by a third, which also distorts ρ and the standard errors. Lee and Yu (2010) show how to fix this by adjusting the likelihood. The fix is small to implement, and Stata (`xsmle`) and R (`splm`) both offer it. The notebook shows both versions side by side.

A useful rule: **when T is small (under about 10), always report the bias-corrected estimates.**

---

## 6. Fixed or random effects?

**Random effects** assume the county effects are unrelated to the explanatory variables. If true, RE is more precise than FE.

For counties, this assumption is hard to believe. A county's permanent attractiveness affects both its income and its home values. The **Hausman test** checks whether FE and RE give systematically different coefficients. If they do, RE is biased and FE should be used.

---

## 7. What changes when fixed effects are added

In applied spatial panels, a few patterns appear again and again:

- **ρ falls**, often a lot. Part of the cross-sectional "spillover" was permanent regional similarity.
- **Spillover effects shrink** for the same reason.
- **Coefficients change meaning.** In a pooled model, the income coefficient compares rich and poor counties. With fixed effects, it measures what happens when a county's income changes.
- **Standard errors widen**, because only within variation is used.

None of this means the pooled model was "wrong" to estimate. It answered a different, less causal question.

---

## 8. Reading the two figures

**Figure 1 (where the spatial dependence goes).** The first bar is ρ from the pooled model. Each middle bar is one step: adding county fixed effects, adding year fixed effects, and applying the Lee–Yu correction. Orange steps lower ρ and purple steps raise it. The last bar is the spatial dependence that survives. A county-effects step that pushes ρ up is not an error: without year effects, a nationwide rise in home values looks like every county moving with its neighbours.

**Figure 2 (every effect under every specification).** Rows are effects (direct, indirect, total) for each variable; columns are the four specifications. Read each row from left to right to see how much of the effect survives. Shading is relative within each row, so the darkest cell marks that effect's largest value, not the largest number in the table.

---

## 9. How to report a spatial panel model

A short template for a methods section:

> We estimate a static spatial Durbin panel model with county and year fixed effects, using a balanced panel of [N] counties observed in [T] non-overlapping periods. County effects absorb time-invariant local characteristics, and year effects absorb common shocks. Because T is small, we use the bias-corrected maximum likelihood estimator of Lee and Yu (2010). We report direct, indirect and total effects (LeSage and Pace, 2009). A Hausman test rejects random effects (Table X). Results are robust to alternative weights matrices (Table Y), and residuals show no remaining spatial autocorrelation (Table Z).

---

## 10. Common mistakes with spatial panels

1. **Unbalanced panels with a fixed W.** Every unit must appear in every period, or W must change over time.
2. **Mixing up the data order.** Estimators expect a specific stacking (all units in period 1, then period 2, and so on). A wrong order produces nonsense without any error message.
3. **Using overlapping survey windows as separate periods.**
4. **Reporting direct-approach ML with small T** without the Lee–Yu correction.
5. **Comparing log-likelihoods across pooled and FE models.** They are estimated on differently transformed data.
6. **Adding a lagged dependent variable with three periods.**

---

## 11. Glossary for Week 3

| Term | Plain meaning |
|---|---|
| Panel data | The same units observed at several points in time |
| Balanced panel | Every unit is observed in every period |
| Fixed effect | A separate intercept per unit (or per period) that absorbs everything constant for it |
| Two-way fixed effects | Both unit and time fixed effects |
| Demeaning | Subtracting averages to remove fixed effects |
| Within variation | How a unit changes around its own average |
| Between variation | Differences in averages across units |
| Lee–Yu correction | Bias correction for spatial panel ML when the number of periods is small |
| Random effects | Treats unit effects as random and unrelated to X |
| Hausman test | Tests whether fixed and random effects give systematically different results |
| Nickell bias | Bias from combining a lagged dependent variable with fixed effects in short panels |

---

## Key references

- Elhorst, J.P. (2003). Specification and estimation of spatial panel data models. *International Regional Science Review*, 26(3), 244–268.
- Elhorst, J.P. (2014). *Spatial Econometrics: From Cross-Sectional Data to Spatial Panels*. Springer.
- Lee, L.-F. and Yu, J. (2010). Estimation of spatial autoregressive panel data models with fixed effects. *Journal of Econometrics*, 154(2), 165–185.
- Nickell, S. (1981). Biases in dynamic models with fixed effects. *Econometrica*, 49(6), 1417–1426.

---

## How to cite this guide

> Razi, U. (2026). *Spatial Econometrics in Python: US Counties* [Computer software and teaching materials]. GitHub. https://github.com/ummararazi/spatial-econometrics-python

© 2026 Ummara Razi. Shared under the MIT licence; please keep this attribution when reusing or adapting.
