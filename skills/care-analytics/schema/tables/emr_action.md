# emr_action (Action)

app: emr | source: care/emr/models/action.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `name` string(255)
- `description` string
- `action_context` string(255)
- `actions` jsonb
- `facility` foreign_key -> facility_facility [col: facility_id] NULL
- `performable` boolean default=True
- `organization_cache` array<integer> default=list
- `internal_organization_cache` array<integer> default=list

JSONB shapes (`history`, `meta`, `actions`): `jsonb/emr_action.md`
