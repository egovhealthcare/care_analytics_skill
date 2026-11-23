# emr_workspaceuserdefault (WorkSpaceUserDefault)

app: emr | source: care/emr/models/workspace.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `workspace` foreign_key -> emr_workspace [col: workspace_id]
- `user` foreign_key -> users_user [col: user_id]
- `attribute` string(255) NULL
- `value` string(255) NULL

JSONB shapes (`history`, `meta`): `jsonb/emr_workspaceuserdefault.md`

## Model meta

```json
{
 "constraints": "[models.UniqueConstraint(fields=['workspace', 'user', 'attribute', 'value'], condition=models.Q(deleted=False), nulls_distinct=False, name='unique_workspace_user_attribute_value')]"
}
```
