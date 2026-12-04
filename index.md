---
layout: default
title: LI ZHUORAN
description: Data Science Portfolio
---

<style>
.page-header{background:#102f3b;background-image:linear-gradient(115deg,#102f3b,#087e8b);padding:3.5rem 1.5rem}.main-content{max-width:1100px;font-size:1.08rem;color:#253b45}.main-content h2{color:#087483;border-top:1px solid #dce7eb;padding-top:1.5rem;margin-top:2.5rem}.main-content h3{color:#163d4a}.main-content img{border:1px solid #e1e8eb;border-radius:6px}.main-content a{color:#076b83;text-decoration:underline;text-underline-offset:3px}.main-content blockquote{border-left-color:#087e8b;color:#304f5e;background:#f2f8fa;padding:1rem 1.4rem}.page-header a{color:white}.main-content table{width:100%;display:table}.site-footer{color:#526b76}.project-tagline{opacity:1}@media(max-width:600px){.main-content{padding:1.5rem 1rem}.main-content table{font-size:.9rem}}
</style>

## About me

I am LI ZHUORAN, a student developing practical data science skills through CISC7204 at the University of Macau. I turn research questions into reproducible analyses and explain what the evidence can, and cannot, support.

My semester project investigates housing prices and first marriage in Hong Kong. I implemented the final data analysis and analytical visualizations within Class B, Team 03. My portfolio emphasizes statistical reasoning, clear documentation and honest communication of uncertainty.

## Technical skills

- **Python and data preparation:** pandas, NumPy, official spreadsheet/API snapshots, year alignment and validation.
- **Statistical analysis:** Pearson/Spearman correlation, regression with HAC uncertainty, multiple-testing adjustment and sensitivity checks.
- **Visualization and storytelling:** Matplotlib, time-series panels, composition charts, scatterplots and uncertainty displays.
- **Reproducible delivery:** Jupyter Notebook, dependency files, documented source provenance, GitHub and GitHub Pages.

## Featured project

### Housing Prices and First Marriage in Hong Kong

**Research question:** How were annual housing-price changes associated with first-marriage timing and age composition in Hong Kong from 1997 to 2025?

### Project at a glance

| What to identify | Summary |
|---|---|
| Purpose | Examine housing-price changes and first-marriage timing/composition in Hong Kong, using 29 annual observations from 1997 to 2025. |
| Main finding | First marriages shifted toward older ages. Among first-marrying women, the 30–34 share rose from 17.52% to 37.84%. Housing-price associations vary by timing and window; none of four primary regression tests passes Holm adjustment at 5%. |
| Main limitation | Annual aggregate, observational data with omitted economic variables cannot establish effects on individual marriage decisions. |

**Status:** Analysis completed. The portfolio remains open to feedback and improvements.

**My contribution:** I implemented the six-step analytical workflow, calculated the models and robustness checks, and produced the analytical charts and result tables. Team contributions also included research context, source-definition review, proposal planning and reporting.

[Explore the project repository and run instructions](https://github.com/bccyclwy/data-science-project)

### Start with the demographic change

![Separate time-series panels show the RVD price index, base 1999=100, and male/female median first-marriage ages in years, 1997-2025](housing_trends.png)

Men's median age at first marriage rose from **29.6 to 32.9 years**; women's rose from **26.8 to 31.3 years**. Housing prices moved through large rises and falls. The separate panels preserve each measure's units and avoid treating shared trends as evidence of causation.

### Define the denominator before interpreting the chart

![The share of first-marrying persons aged 25-29 or 30-34, with matched male and female panels and a percentage axis](marriage_composition.png)

Women aged 30-34 accounted for **17.52% of first-marrying women in 1997** and **37.84% in 2025**, a rise of **20.32 percentage points**. The denominator is all first-marrying persons of the same sex and year. This is a composition share, not the probability that a woman aged 30-34 marries.

### Check how stable the housing association is

![A matrix compares Pearson correlations across five study windows, showing sample sizes and a fixed colour scale from minus one to one](sensitivity.png)

The male same-year annual-change correlation is **-0.504**, but weakens to **-0.336** without 1997 and **-0.191** in 2004-2025. The direction is negative in these comparisons; the magnitude depends on the window.

> **Main conclusion:** First-marriage timing and composition shifted toward older ages. The annual housing-price association is sensitive to model timing and the observation window. None of the four primary HAC regression tests remains below 0.05 after Holm adjustment.

### How to read these results

- **A negative annual-change correlation** means years with higher price growth tended to have smaller increases in median marriage age. It does not mean marriage ages necessarily fell, or that prices caused individuals to marry earlier.
- **Same year versus lag:** the lagged comparison pairs last year's price growth with this year's change in median marriage age. It is a timing comparison, not a causal delay estimate.
- **HAC and Holm:** HAC adjusts a model's uncertainty for changing variability and serial dependence. Holm adjusts the four primary p-values for multiple comparisons. A small unadjusted p-value alone does not establish the overall conclusion.

### Method in six steps

1. Audit sources and describe 29 complete annual observations.
2. Compare long-run levels with year-to-year changes.
3. Examine age composition and sex differences.
4. Estimate same-year correlations and regressions.
5. Compare previous-year price growth with current-year median-age change.
6. Assess uncertainty, multiple comparisons, influential years and alternative windows.

### Limitation and next inquiry

The study contains only **29 annual aggregate observations**. It does not control for income, mortgage rates, education or public-housing conditions, and it cannot identify individual marriage decisions or causal effects. The raw snapshot is fixed at **6 November 2026**; later official revisions are not silently substituted.

Next, I will add economic controls, compare alternative lag structures and investigate how household-level evidence could test mechanisms more directly. I have added plain-language explanations after an AI-assisted review. A real classmate review is still a follow-up task and is not claimed as completed.

## Sources and responsible sharing

The analysis uses the RVD All Classes private domestic price index and C&SD Tables 115-01011 and 115-01013. Source statistics belong to the Government of the Hong Kong Special Administrative Region and the respective providers. RVD, C&SD and DATA.GOV.HK are acknowledged as sources. Project figures are independently calculated and transformed analytical outputs, not official government conclusions.

[Data sources, permissions and modifications](https://github.com/bccyclwy/data-science-project/blob/main/SOURCES.md) · [Executed Notebook](https://github.com/bccyclwy/data-science-project/blob/main/analysis.ipynb) · [Peer review and revision record](https://github.com/bccyclwy/data-science-portfolio/blob/main/FEEDBACK.md)

Only aggregate public statistics and project code are shared. This page contains no student IDs, private team records, passwords or API keys.
