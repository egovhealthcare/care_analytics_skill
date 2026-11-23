# emr_procedure (Procedure)

app: emr | source: care/emr/models/procedure.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `patient` foreign_key -> emr_patient [col: patient_id]
- `encounter` foreign_key -> emr_encounter [col: encounter_id]
- `status` string(100)
- `status_reason` jsonb NULL
- `category` jsonb default=list
- `code` jsonb default=dict
- `occurrence` jsonb default=dict
- `recorded_date` datetime NULL
- `is_primary_source` boolean default=False
- `body_site` jsonb default=list
- `reason` jsonb default=list
- `outcome` string(32) NULL
- `note` string NULL

JSONB shapes (`history`, `meta`, `status_reason`, `category`, `code`, `occurrence`, `body_site`, `reason`): `jsonb/emr_procedure.md`
