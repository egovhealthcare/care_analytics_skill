# emr_userfacilityvaluesetpreference (UserFacilityValueSetPreference)

app: emr | source: care/emr/models/valueset.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `user` foreign_key -> users_user [col: user_id]
- `slug` string(255)
- `facility` foreign_key -> facility_facility [col: facility_id]
- `valueset` foreign_key -> emr_valueset [col: valueset_id]

JSONB shapes (`history`, `meta`): `jsonb/emr_userfacilityvaluesetpreference.md`

## Model meta

```json
{
 "constraints": "[models.UniqueConstraint(fields=['slug', 'facility', 'user'], condition=models.Q(deleted=False), name='unique_user_facility_valueset_preference')]"
}
```
