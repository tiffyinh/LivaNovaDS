# Summary and Conclusions

## Process and File Structure

- `eda.ipynb`: Conducted EDA and preprocessing on 22,645 opportunity records.
- `modeling.ipynb`: Built and evaluated a logistic regression model to limit false implant predictions.
- `opportunity_data_clean.csv` (hidden): Exported cleaned data with imputed account values and missingness flags.
- `stakeholder_email.txt`: Example communication email to stakeholders regarding opportunity conversion status.

## Summary of EDA Results

- The target is moderately imbalanced: 15,262 opportunities (67.4%) were implanted and 7,383 (32.6%) were closed.
- Conversion by opportunity creation year fell from 79.7% in 2019 to 46.98% in 2025.
- Consult history was the strongest category-level association: opportunities with a consult converted at 74.4%, compared with 57.3% without a consult.
- First opportunities converted at 59.0%. Conversion was 75.82% for implant number 2, 75.84% for number 3, 77.54% for number 4, and 76.06% for number 5.
- Age and PIQ showed little difference. PIQ conversion was 67.51% without PIQ and 67.28% with PIQ.
- CEC conversion was 67.79% for CEC = 1 and 66.99% for CEC = 0.
- Regional average conversion was similar overall, but the Southeast and West Coast showed increasing conversion over time while most named regions declined.

| Region | 2020 conversion | 2025 conversion |
|---|---:|---:|
| Southeast | 55.15% | 73.11% |
| West Coast | 59.08% | 67.16% |
| Appalachian | 81.90% | 42.08% |
| Atlantic Coast | 82.05% | 42.06% |
| Chicago | 82.17% | 41.95% |
| Lone Star | 82.07% | 41.78% |
| Midsouth | 82.04% | 41.95% |
| North Central | 81.91% | 41.87% |
| Northeast | 82.19% | 41.81% |
| Northwest | 82.13% | 41.78% |
| Rocky Mountain | 82.05% | 41.95% |

## Data Preparation

- Seven opportunity account IDs did not match the account dataset.
- Before imputation, 785 region values, 22 CEC values, 287 active-referrer values, and 287 active-surgeon values were missing.
- Missing regions were labeled `Unknown` rather than assigning an unsupported geographic category.
- Missing numerical account values were median-imputed. The median is robust to skew and outliers, while dropping records would remove 287 or fewer opportunities and could introduce bias.
- Missingness flags were retained: `us_nm_region_missing`, `cec_missing`, `active_referrers_missing`, `active_surgeons_missing`, and `account_value_missing`.
- 320 records had an implant date earlier than their create date. They were retained and flagged in `date_inconsistent`.
- 18 potential duplicate rows represent nine pairs from the same hospital. Without patient identifiers, they were not assumed to be duplicates.
- The account lookup and imputation produce no remaining nulls in CEC, referrer count, surgeon count, or region in the clean export.

## Modeling

The primary model was logistic regression with:

- A chronological split: 2019-2023 for training, 2024 for threshold validation, and 2025 for testing.
- Standardized numerical features and one-hot encoded categorical features.
- A region-by-create-year interaction to capture the different temporal patterns in Southeast and West Coast.
- `class_weight="balanced"` during training.
- `stage`, `implant_date`, `account_idx`, and `Unnamed: 0` excluded to avoid outcome leakage or identifier effects.
- Imputation omitted from the modeling pipeline because the exported clean data is already imputed.

The threshold was selected on 2024 validation data to achieve at least 70% precision and maximize recall among thresholds meeting that goal.

| Metric | 2024 validation | 2025 test |
|---|---:|---:|
| ROC-AUC, without interaction | 0.584 | 0.557 |
| ROC-AUC, with interaction | 0.655 | 0.670 |
| PR-AUC | 0.663 | 0.635 |
| Precision | 70.4% | 69.4% |
| Recall | 36.4% | 29.0% |
| Specificity | Not reported | 88.7% |

The selected threshold was 0.4278. On 2025 test data, the model flagged 550 of 2,795 opportunities. Of those, 383 were implanted, while 167 were closed. It found 383 of 1,313 true implants and correctly rejected 1,315 of 1,482 closed opportunities.

## Model Interpretation

- Consult scheduled: odds ratio 2.157 per unit, with 1.457 as the standardized odds ratio. This is an association, not evidence that scheduling a consult causes implantation.
- Implant number: odds ratio 1.280 per additional implant.
- Regional year effects: each additional year had an odds ratio of 1.138 in the Southeast and 1.037 in the West Coast. The odds ratio was approximately 0.739-0.774 in the other named regions.
- PIQ, age, CEC, and staff counts had little or no effect in the model.
- Region-by-year odds ratios should be interpreted as associations in log-odds and not as causal effects.

## What other data would I include?

- Reason for closure, closure date and consult/PIQ dates.
- Insurance, prior authorization and reimbursement information.
- Sales activity, rep coverage and follow-up history.
- Patient, referrer and surgeon identifiers for duplicate and provider-level analysis.
- Clinical history and competing therapies.
- Account staffing and account characteristics over time.

## Conclusions

Conclusions from the model matched those found through EDA. 

1. Conversion declined overall for opportunities created from 2019 through 2025.
2. Southeast and West Coast improved over time while most named regions declined.
3. Replacement opportunities converted more often than first opportunities.
4. Consult status is associated with higher conversion.
5. PIQ, age, CEC and staff counts show weak or inconsistent associations.
6. The model identifies opportunities with moderate ranking performance, but false-positive and false-negative costs should determine whether and how it is used.

## Recommendations

- Additional focus on regions with declining implantation rates, since we know Southeast and West Coast regions are seeing increase.
- Compare implantation process between regions to find factors that may cause the different decline and increase trends.
- Test consult scheduling association with implant conversion.

## Limitations

- The data are observational and include only implanted or closed opportunities.
- The regional interaction was examined across the data before final test evaluation, so the 2025 result may be optimistic.
- Consult, CEC and account fields may not reflect the exact state at opportunity creation.
- The model does not establish causality or explain why conversion changed.
- The linear year effect may not remain valid beyond the observed period.

## AI Disclosure

AI coding agents within VS Code and Claude assisted with writing and organizing preprocessing, visualization, and modeling code. Utilized for editing and drafting written text.
