# emr_questionnaire (Questionnaire)

app: emr | source: care/emr/models/questionnaire.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `internal_revision` integer default=1
- `latest_revision` foreign_key -> emr_questionnaire [col: latest_revision_id] NULL
- `questions_hash` string(255)
- `facility` foreign_key -> facility_facility [col: facility_id] NULL
- `facility_organization` foreign_key -> emr_facilityorganization [col: facility_organization_id] NULL
- `version` string(255)
- `slug` string(255) default=uuid.uuid4
- `auth_context` string(255) default=instance
- `title` string(255)
- `description` string
- `subject_type` string(255)
- `status` string(255)
- `styling_metadata` jsonb default=dict
- `questions` jsonb default=dict
- `organization_cache` array<integer> default=list
- `internal_organization_cache` array<integer> default=list
- `actions` jsonb default=list

JSONB shapes (`history`, `meta`, `styling_metadata`, `questions`, `actions`): `jsonb/emr_questionnaire.md`

## Model meta

```json
{
 "constraints": "[models.UniqueConstraint(fields=['slug'], condition=models.Q(deleted=False, auth_context='instance', latest_revision__isnull=True), name='unique_questionnaire_slug_instance'), models.UniqueConstraint(fields=['slug', 'facility', 'created_by'], condition=models.Q(deleted=False, auth_context='user', latest_revision__isnull=True), name='unique_questionnaire_slug_user'), models.UniqueConstraint(fields=['slug', 'facility'], condition=models.Q(deleted=False, auth_context='facility', latest_revision__isnull=True), name='unique_questionnaire_slug_facility'), models.UniqueConstraint(fields=['slug', 'facility_organization'], condition=models.Q(deleted=False, auth_context='facility_organization', latest_revision__isnull=True), name='unique_questionnaire_slug_facility_organization')]"
}
```
