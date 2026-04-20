# Taiwan Health Standards (台灣健康標準資料集)

Machine-readable versions of official health reference values published by Taiwan's Ministry of Health and Welfare (衛生福利部, MoHW) and Health Promotion Administration (國民健康署, HPA).

> **Data provenance**: All values are transcribed from publicly available official publications. Source documents are cited per file. This repository does not generate or estimate reference values.

## Files

| File | Description | Primary Source |
|------|-------------|----------------|
| [`data/bmi-standards.json`](data/bmi-standards.json) | BMI classification cutoffs for adults, elderly, and adolescent percentile thresholds | MoHW / HPA |
| [`data/daily-nutrient-reference.json`](data/daily-nutrient-reference.json) | Dietary Reference Intakes (DRIs) for Taiwan — macronutrients and key micronutrients | HPA DRIs 2020 |
| [`data/waist-circumference.json`](data/waist-circumference.json) | Abdominal obesity thresholds by sex — metabolic syndrome criteria | MoHW metabolic syndrome guidelines |
| [`data/blood-pressure-reference.json`](data/blood-pressure-reference.json) | Blood pressure classification (normal, elevated, hypertension stages) | Taiwan Hypertension Society 2022 |
| [`data/blood-glucose-reference.json`](data/blood-glucose-reference.json) | Fasting blood glucose and HbA1c reference ranges — normal, prediabetes, diabetes | Taiwan Diabetes Society guidelines |

## Data Format

All files are UTF-8 encoded JSON. Each file includes:

- `_meta.source` — citation(s) for the official publication
- `_meta.updated` — year of the source document
- `_meta.notes` — any caveats or methodology notes

## Taiwan vs. WHO / Western Standards

Taiwan uses **Asia-Pacific–adjusted BMI cutoffs**, which differ from WHO global standards:

| Classification | WHO | Taiwan (MoHW) |
|---------------|-----|----------------|
| Underweight | < 18.5 | < 18.5 |
| Normal | 18.5–24.9 | 18.5–23.9 |
| Overweight | 25.0–29.9 | 24.0–26.9 |
| Obese | ≥ 30.0 | ≥ 27.0 |

For adults aged 65+, Taiwan recommends a higher BMI target (22.0–26.9) due to sarcopenia risk. See `data/bmi-standards.json` for full details.

## Usage

```js
import bmi from './data/bmi-standards.json'

const { adult } = bmi.classifications
// adult.normal → { min: 18.5, max: 23.9 }
```

## License

Data: [CC0 1.0 Universal](LICENSE) (Public Domain Dedication) — the underlying standards are public government publications.

## Related

- [Awesome Metabolic Health](https://github.com/twjojo/awesome-metabolic-health) — curated resources on metabolic health research
- [metabolab.tw](https://metabolab.tw) — interactive calculators applying these standards (BMI, TDEE, 211 meal planner)

## Contributing

If you find an outdated value or missing standard, please open an issue with a link to the official source. Pull requests adding new data files (e.g., pediatric growth charts, Taiwan cancer screening thresholds) are welcome.
