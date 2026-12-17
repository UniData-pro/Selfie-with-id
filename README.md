# Selfie Identity Dataset - 2 ID photo, 13 selfie


Selfie with ID Dataset pairs **13 selfies** of a person with **2 photos of the person from 2 different ID documents (e.g. a passport photo)**. It is built for **face matching, KYC and re-identification**: training and benchmarking models that verify a live selfie against an ID photo. – **[Get the full dataset](https://unidata.pro/datasets/selfie-with-id/?utm_source=github&utm_medium=referral&utm_campaign=selfie-with-id)**

## Example of photos in the dataset

![selfieID](https://cdn-uploads.huggingface.co/production/uploads/66b9a1accb3c168701cb4c5a/ev91UMhtKtsiIEfqQMQFY.png)

## Dataset at a glance
| | |
|---|---|
| Sets (people) | 4,629 |
| Files | 69,435 (15 per set: 2 ID + 13 selfies) |
| Countries | 99 |
| Age | 12–74 years, median 28 |
| Gender | Female 54% · Male 46% |
| Formats | JPG 99.9%, HEIC, PNG |
| Documents | passports, ID cards, driver licenses, student cards and other IDs |

## Demographics (by set)
**Age:** <18 – 1.5% · 18–24 – 31.1% · 25–34 – 40.5% · 35–44 – 20.2% · 45–54 – 5.6% · 55+ – 1.2%

**Ethnicity:** European 77.6% · Hispanic 11.6% · African 5.9% · Asian 3.7% · Middle Eastern 1.0%

**Continents:** Europe 76.4% · South America 10.9% · Africa 5.6% · Asia 4.4% · North America 2.8%

![selfie_meta](https://cdn-uploads.huggingface.co/production/uploads/66b9a1accb3c168701cb4c5a/xfsqgBGE5qL93UCqEBe_i.png)

## 💵 Buy the Dataset
This is a limited preview: 10 sets with metadata in `Selfie_ID.csv`. To access the full dataset, please contact us at [https://unidata.pro](https://unidata.pro/datasets/selfie-with-id/?utm_source=github&utm_medium=referral&utm_campaign=selfie-with-id) to discuss your requirements and pricing options.

## Metadata

| Field | Description |
|---|---|
| `photo_id` | Unique identifier of the photo |
| `set_id` | Identifier of the set; groups the 15 photos of one person (2 ID + 13 selfies) |
| `file_role` | Type of photo: `id` (photo from an ID document) or `selfie` |
| `file_index` | Number of the photo within its type: 1–2 for ID photos, 1–13 for selfies |
| `file_format` | Image format: JPG, HEIC or PNG |
| `width` / `height` | Image size in pixels |
| `age` | Age of the person at the time the selfies were taken |
| `gender` | Gender of the person: Female or Male |
| `country_code` | Country of the person, 2-letter ISO code |
| `ethnicity` | Ethnicity of the person: European, Hispanic, African, Asian or Middle Eastern |
| `device_model` | Phone model used to take the photos (available for part of the sets) |
| `worker_id` | Identifier of the contributor who submitted the set |

The preview CSV uses a simplified one-row-per-set format.

## Use cases
- KYC and remote onboarding in banks and fintech
- SIM registration and subscriber verification
- Digital identity in e-government services
- Training and benchmarking face verification and re-ID models

## How was the dataset collected?
Via crowdsourcing platforms; sets were checked for image quality.
