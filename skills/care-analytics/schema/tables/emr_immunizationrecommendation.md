# emr_immunizationrecommendation (ImmunizationRecommendation)

app: emr | source: care/emr/models/immunisation.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `codes` jsonb default=list
- `diseases` jsonb NULL
- `due_date` date NULL
- `earliest_date` date NULL
- `overdue_date` date NULL
- `description` string NULL
- `series` string(255) NULL
- `dose_number` string(255) NULL
- `series_number` string(255) NULL
- `forecast_status` string(100)
- `is_group` boolean
- `parent` foreign_key -> emr_immunizationrecommendation [col: parent_id] NULL
- `patient` foreign_key -> emr_patient [col: patient_id]
- `encounter` foreign_key -> emr_encounter [col: encounter_id] NULL

JSONB shapes (`history`, `meta`, `codes`, `diseases`): `jsonb/emr_immunizationrecommendation.md`
