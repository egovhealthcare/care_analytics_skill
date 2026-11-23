# emr_workspace (Workspace)

app: emr | source: care/emr/models/workspace.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `facility` foreign_key -> facility_facility [col: facility_id] NULL
- `facility_organization` foreign_key -> emr_facilityorganization [col: facility_organization_id] NULL
- `auth_context` string(255) default=instance
- `name` string(255)
- `description` string
- `template` jsonb default=dict
- `internal_organization_cache` array<integer> default=list
- `organization_cache` array<integer> default=list
- `status` string(255)

JSONB shapes (`history`, `meta`, `template`): `jsonb/emr_workspace.md`
