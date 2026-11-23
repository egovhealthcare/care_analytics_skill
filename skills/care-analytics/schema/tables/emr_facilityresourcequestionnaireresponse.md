# emr_facilityresourcequestionnaireresponse (FacilityResourceQuestionnaireResponse)

app: emr | source: care/emr/models/facility_resource.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `facility` foreign_key -> facility_facility [col: facility_id]
- `questionnaire` foreign_key -> emr_questionnaire [col: questionnaire_id]
- `revision` integer default=1
- `subject_type` string(255)
- `subject_id` uuid
- `responses` jsonb default=list
- `cleaned_response` jsonb default=dict
- `structured_responses` jsonb default=dict
- `structured_response_type` string NULL
- `status` string(255) default=completed

JSONB shapes (`history`, `meta`, `responses`, `cleaned_response`, `structured_responses`): `jsonb/emr_facilityresourcequestionnaireresponse.md`
