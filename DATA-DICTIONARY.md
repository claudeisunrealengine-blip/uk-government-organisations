# Data dictionary: UK Government Organisations

File: `government-organisations.csv` (UTF-8, comma-separated, header row, RFC 4180 quoting). One row per organisation, sorted by `slug`.
Source: https://www.gov.uk/api/organisations (GOV.UK). Licence: Open Government Licence v3.0 (see LICENCE-OGL.md).

| Column | Type | Example | Description |
|---|---|---|---|
| slug | text | hm-revenue-customs | GOV.UK identifier for the organisation. Unique, never empty. |
| title | text | HM Revenue & Customs | Organisation name as published. Never empty. |
| format | text | Non-ministerial department | Organisation type as published by GOV.UK. May be empty. |
| status | text | live | GOV.UK status: `live`, `closed`, `changed_name`, `merged`, `split`, `joining`, `exempt`, `transitioning`. May be empty. |
| parent | text | Cabinet Office | Parent organisation titles, separated by "; ". Empty when none. |
| abbreviation | text | HMRC | Published abbreviation. Empty when none. |
| url | text, URL | https://www.gov.uk/government/organisations/hm-revenue-customs | Organisation page on GOV.UK. |

`source.json` records the snapshot date and row count. The free sample has the same columns and the first 20 rows.
