# Medicare Part D: Paying More for Similar Drugs

**Healthcare economics | Big data analytics | PySpark | Google Cloud Storage**

## Research question

**Why it matters:** Prescription spending can strain Medicare budgets and patient affordability; aggregate spending alone can obscure differences in treatment mix and prescribing patterns.

**Business question:** Where do prescription costs and utilization differ by specialty, drug type, prescriber and geography, and which patterns warrant further investigation for affordability or cost management?

## Data and methodology

Academic team project integrating CMS Part D provider/drug, provider summary and spending data for 2022–2024 with HUD ZIP-to-county and HRSA shortage-area data. PySpark standardized and joined the five sources into **80,688,291 rows × 36 columns**, with 99.94% county matching. Suppressed and unmatched values were retained as null; drug-year aggregates were not summed across provider rows. The master dataset was saved to Google Cloud Storage.

## Key findings

![Cost per claim by specialty](images/specialty-cost.png)

- **Specialty costs varied widely.** Among the ten highest-volume specialties, endocrinology averaged $443 per claim in 2024, while family and general practice stayed below $85. Cardiology’s cost per claim rose 24.8% from 2022 to 2024.

![Brand and generic spending and utilization](images/brand-generic.png)

- **Brand-name drugs dominated spending.** In the observed 2024 cohort, they accounted for 88% of spending and 15% of claims.
- **Spending above peer benchmarks clustered by specialty.** Nurse practitioners accounted for 10 of the 15 specialty–state groups with the most spending above expected costs.
- **Shortage-area measures added little predictive value.** High-cost flags were slightly more common in areas with greater shortages, and adding shortage measures barely improved prediction after accounting for other prescriber characteristics.
- **Modeled savings were larger in the peer-benchmark scenarios.** Bringing flagged prescribers closer to peer benchmarks yielded $34.3–$55.0 billion in hypothetical gross savings for 2024. Generic substitution yielded $1.3–$8.3 billion, with no comparable generic identified for 88.8% of brand spending under the study’s screening criteria.

## Business implications and limitations

Peer comparisons can help prioritize prescribing reviews. Clinical necessity, patient complexity and drug formulation can explain some of the observed cost differences. The brand/generic chart covers records with complete measures, about 53–55% annually. The savings scenarios assume fixed prescription volume, exclude rebates and overlap. HRSA designations reflect a later snapshot than the prescribing data.

## Explore the analysis

[Project notebook](QST6-Paying-More-for-Similar-Drugs.ipynb) · [CMS Part D data](https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-provider).
