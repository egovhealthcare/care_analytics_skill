# emr_workspaceorganization (WorkspaceOrganization)

app: emr | source: care/emr/models/workspace.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `workspace` foreign_key -> emr_workspace [col: workspace_id]
- `organization` foreign_key -> emr_organization [col: organization_id]

JSONB shapes (`history`, `meta`): `jsonb/emr_workspaceorganization.md`
