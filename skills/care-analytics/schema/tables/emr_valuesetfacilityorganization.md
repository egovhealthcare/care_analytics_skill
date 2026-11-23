# emr_valuesetfacilityorganization (ValueSetFacilityOrganization)

app: emr | source: care/emr/models/valueset.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `valueset` foreign_key -> emr_valueset [col: valueset_id]
- `organization` foreign_key -> emr_facilityorganization [col: organization_id]

JSONB shapes (`history`, `meta`): `jsonb/emr_valuesetfacilityorganization.md`
