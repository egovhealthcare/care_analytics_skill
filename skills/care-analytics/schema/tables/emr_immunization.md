# emr_immunization (Immunization)

app: emr | source: care/emr/models/immunisation.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `status` string(100)
- `reason` string(100) NULL
- `code` jsonb default=dict
- `occurrence` datetime NULL
- `primary_source` boolean
- `site` jsonb NULL
- `route` jsonb NULL
- `dose_quantity` jsonb NULL
- `note` string NULL
- `is_subpotent` boolean NULL
- `subpotent_reason` string NULL
- `recommendation` foreign_key -> emr_immunizationrecommendation [col: recommendation_id] NULL
- `product` foreign_key -> emr_product [col: product_id] NULL
- `location` foreign_key -> emr_facilitylocation [col: location_id] NULL
- `administered_by` foreign_key -> users_user [col: administered_by_id] NULL
- `encounter` foreign_key -> emr_encounter [col: encounter_id]
- `patient` foreign_key -> emr_patient [col: patient_id]
- `facility` foreign_key -> facility_facility [col: facility_id]

JSONB shapes (`history`, `meta`, `code`, `site`, `route`, `dose_quantity`): `jsonb/emr_immunization.md`
