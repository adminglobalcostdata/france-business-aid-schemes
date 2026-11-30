# France Business Aid Schemes (national, regional, EU)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/france-business-aid-schemes) ![Licence](https://img.shields.io/badge/licence-Licence_Ouverte-blue) ![Records](https://img.shields.io/badge/records-2%2C433-green)

Search 2,433 public aid schemes for French businesses (subsidies, loans, guarantees, tax relief): purpose, conditions, amounts, target companies, funders, territories and end date. No contact data. Embedded data, pay per record.

## What you get
- **2,433 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [France Business Aid Schemes (national, regional, EU) on Apify](https://apify.com/phonic_lily/france-business-aid-schemes).

## One record
```json
{
  "aid_id": "8649",
  "name": "Aide Régionale au Démarrage et au Développement d'Activités (ARDDA)",
  "purpose": "Soutenir les projets de création et de développement de très petites entreprises portés par les demandeurs d’emploi, les bénéficiaires de contrats précaires, les bénéficiaires de minima sociaux.La date limite de demande d'aide est fixée au 31 octobre 2026.",
  "operations": "Acquisition de matériel d’équipement, matériel de production ;Travaux d'aménagement des locaux ou du véhicule professionnel ;Véhicules utilitaires ou spécifiques liés à l'activité (hors 4x4) ;Brevets, licences d’exploitation ;Fonds de commerce.",
  "conditions": "Le bénéficiaire devra :- maintenir son activité pendant au moins trois ans dans la région ;- se soumettre à tout contrôle administratif et financier sur pièces et/ou sur place effectué par le service dument habilité du conseil régional ;- déclarer sur l’honneur, lors de sa demande d’aide, les différentes aides publiques reçues au cours des trois dernières années.- achever le projet dans le délai d’un an à compter de la date de versement de l’avance.",
  "amount_text": "Subvention plafonnée à 10 000 €, calculée en fonction du montant total des investissements (ne dépassant pas 25 000 € HT) envisagés par l’entreprise.",
  "beneficiaries": "Entreprises en création et en développement de moins de 5 salariés.Activités éligibles :- commerce,- artisanat,- tourisme (activités liées à l’animation ou aux loisirs),- services (hors professions libérales).Ne sont pas éligibles :- entreprises exerçant dans le domaine de la santé ;- professions libérales (réglementées et non réglementées) ;- associations ;- entreprises du secteur agricole, de la pêche et de l’aquaculture ;- activités liées à l’exportation et au transport de marchandise ;- hébergement touristique.",
  "validated_on": "2026-06-26",
  "end_date": "2026-10-31",
  "scope": "aide territoriale",
  "domain": "Economie",
  "target_workforce": "-5"
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/france-business-aid-schemes').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~france-business-aid-schemes/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `aid_id` | DGE aid id. |
| `name` | Scheme name. |
| `purpose` | Purpose. |
| `operations` | Eligible operations. |
| `conditions` | Conditions. |
| `amount_text` | Amount as stated (free text). |
| `beneficiaries` | Target beneficiaries. |
| `validated_on` | Last validation date. |
| `end_date` | End date, null if open or unknown. |
| `scope` | territorial / national / european. |
| `domain` | Domain. |
| `target_workforce` | Target workforce bands. |
| `target_company_age` | Target company age. |
| `sources` | Source text and URLs. |
| `funders` | Funders (semicolon separated). |
| `aid_types` | Aid types. |
| `project_types` | Project types. |
| `company_profiles` | Company profiles. |
| `territories` | Territories (first 25). |
| `territory_count` | Number of territories. |

## Data, licence and attribution
DGE 'Aides aux entreprises' database republished under Licence Ouverte (validation dates 2025-08 to 2026-07). Reference lists (funders, aid types, project types, company profiles, territories) are resolved to labels. Contact persons, e-mails and telephone numbers are NOT included. Amount is the free text of the scheme; end date null when the source gives none or a zero date.

**Licence:** Licence Ouverte (Etalab)

**Attribution:** Source: Direction Generale des Entreprises (DGE), base des aides aux entreprises, Licence Ouverte (Etalab).

Snapshot date: 2026-07. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Related
Business-sale prices and market analysis for French businesses, by sector and department, are browsable on [Le Registre (cessiondefonds.com)](https://cessiondefonds.com/).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/france-business-aid-schemes.html](https://adminglobalcostdata.github.io/datasets/france-business-aid-schemes.html).

Same theme:
- [France Company 360 by SIREN: Contracts, BODACC](https://github.com/adminglobalcostdata/france-company-360-siren)
- [France Company Creations and Radiations (BODACC)](https://github.com/adminglobalcostdata/france-company-registrations)
- [France Business Sales Notices (BODACC, companies)](https://github.com/adminglobalcostdata/france-business-sales-bodacc)
- [France Business Sale Price Benchmarks by NAF and Dept](https://github.com/adminglobalcostdata/france-business-sale-price-benchmarks)
