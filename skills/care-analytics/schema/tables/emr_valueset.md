# emr_valueset (ValueSet)

app: emr | source: care/emr/models/valueset.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `facility` foreign_key -> facility_facility [col: facility_id] NULL
- `facility_organization` foreign_key -> emr_facilityorganization [col: facility_organization_id] NULL
- `parent` foreign_key -> emr_valueset [col: parent_id] NULL
- `auth_context` string(255) default=instance
- `slug` string(255)
- `inherited` boolean default=False
- `disable_composition` boolean default=False
- `name` string(255)
- `description` string
- `compose` jsonb default=dict
- `status` string(255)
- `is_system_defined` boolean default=False
- `internal_organization_cache` array<integer> default=list

JSONB shapes (`history`, `meta`, `compose`): `jsonb/emr_valueset.md`

## Model meta

```json
{
 "constraints": "[models.UniqueConstraint(fields=['slug'], condition=models.Q(deleted=False, auth_context='instance'), name='unique_valueset_slug_instance'), models.UniqueConstraint(fields=['slug', 'facility', 'created_by'], condition=models.Q(deleted=False, auth_context='user'), name='unique_valueset_slug_user'), models.UniqueConstraint(fields=['slug', 'facility'], condition=models.Q(deleted=False, auth_context='facility'), name='unique_valueset_slug_facility'), models.UniqueConstraint(fields=['slug', 'facility_organization'], condition=models.Q(deleted=False, auth_context='facility_organization'), name='unique_valueset_slug_facility_organization')]"
}
```
