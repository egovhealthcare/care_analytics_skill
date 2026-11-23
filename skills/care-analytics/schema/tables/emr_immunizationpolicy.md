# emr_immunizationpolicy (ImmunizationPolicy)

app: emr | source: care/emr/models/immunisation.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `policy_template` jsonb default=dict
- `name` string(255)
- `description` string NULL
- `facility` foreign_key -> facility_facility [col: facility_id] NULL

JSONB shapes (`history`, `meta`, `policy_template`): `jsonb/emr_immunizationpolicy.md`
