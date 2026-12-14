# Medicare Part D: Paying More for Similar Drugs

**Healthcare economics | Big data analytics | PySpark | Google Cloud Dataproc**

## Research question

**Why it matters:** Prescription spending can strain Medicare budgets and patient affordability; aggregate spending alone can obscure differences in treatment mix and prescribing patterns.

**Business question:** Where do prescription costs and utilization differ by specialty, drug type, prescriber and geography, and which patterns warrant further investigation for affordability or cost management?

## Data and methodology

Academic team project integrating CMS Part D provider/drug, provider summary and spending data for 2022–2024 with HUD ZIP-to-county and HRSA shortage-area data. PySpark standardized and joined the five sources into **80,688,291 rows × 36 columns**, with 99.94% county matching. Suppressed and unmatched values were retained as null; drug-year aggregates were not summed across provider rows. The master dataset was saved to Google Cloud Storage. The team used exploratory analysis, Ridge regression for peer benchmarking, classification to test the value of shortage measures, and clustering to compare prescribing profiles.

## Key findings

| Area | Main finding |
| --- | --- |
| Brand-name drugs | In the observed 2024 cohort, brand-name drugs accounted for 88% of spending and 15% of claims. |
| Prescriber specialty | Endocrinology and neurology were among the highest-cost specialties per claim. Family and general practice stayed below $85 per claim. |
| Urban and rural prescribing | Rural nurse practitioners and physician assistants spent about 31% less per claim than their urban counterparts in 2024. |
| High-cost prescribers | The Ridge regression benchmark flagged 108,554 prescribers, or 9.9% of eligible prescribers. |
| Healthcare shortages | Shortage-area measures added almost no predictive value after accounting for other prescriber characteristics. |
| Prescriber clusters | The clusters differed more in prescribing volume, drug diversity, and brand share than in shortage measures. |
| Priority groups | Nurse practitioners made up 10 of the 15 specialty–state groups with the greatest spending above expected costs. |
| Generic availability | The study’s screening criteria found a comparable generic for only 11.2% of 2024 brand-name spending. |

### Spending and prescribing patterns

![Cost per claim by prescriber specialty, 2022–2024](images/specialty-cost.png)

![Brand and generic spending and claims, 2022–2024](images/brand-generic.png)

![Rural and urban cost per claim by primary care specialty in 2024](images/rural-urban-cost.png)

### Shortage areas and priorities for review

![Model performance with and without shortage-area features](images/shortage-prediction.png)

![The 15 specialty–state groups with the most spending above expected costs](images/priority-segments.png)

## Estimated financial impact

| 2024 scenario | Modeled gross savings |
| --- | --- |
| Bring flagged prescribers closer to their peer benchmarks | **$34.3–$55.0 billion**, or **12.2–19.6%** of eligible prescribers’ gross spending |
| Substitute comparable lower-cost versions where identified | **$1.3–$8.3 billion**, with much of the upper estimate concentrated in drugs with recently introduced lower-cost alternatives |

![Peer-benchmark savings scenarios by specialty](images/peer-savings.png)

![Estimated savings from generic substitution by drug](images/generic-savings.png)

## Business recommendation

Start with peer-based reviews of flagged prescribers, prioritizing urban nurse practitioners and physician assistants in higher-spending groups. Review selected drugs for clinically appropriate substitution. Use individual prescribing patterns and clinical context to decide where to focus reviews.

## Limitations

Both savings estimates are hypothetical, overlap, exclude rebates, and assume unchanged prescription volume. A high-cost flag is a signal for review. Clinical necessity, patient complexity, and drug formulation can explain some of the differences. The brand and generic chart covers records with complete measures, about 53–55% annually. The shortage-area designations reflect a later snapshot than the prescribing data.

## Explore the analysis

[Project notebook](QST6-Paying-More-for-Similar-Drugs.ipynb) · [Interactive project website](https://annaweii.github.io/qst843-fall26-team06/#map) · [CMS Part D data](https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-provider).
