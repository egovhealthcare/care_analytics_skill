# emr_workspacefacilityorganization (WorkspaceFacilityOrganization)

app: emr | source: care/emr/models/workspace.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `workspace` foreign_key -> emr_workspace [col: workspace_id]
- `organization` foreign_key -> emr_facilityorganization [col: organization_id]

JSONB shapes (`history`, `meta`): `jsonb/emr_workspacefacilityorganization.md`
