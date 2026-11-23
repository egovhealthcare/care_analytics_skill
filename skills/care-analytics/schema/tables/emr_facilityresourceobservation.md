# emr_facilityresourceobservation (FacilityResourceObservation)

app: emr | source: care/emr/models/facility_resource.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `facility` foreign_key -> facility_facility [col: facility_id]
- `status` string(255)
- `is_group` boolean default=False
- `category` jsonb default=dict
- `main_code` jsonb default=dict
- `alternate_coding` jsonb default=list
- `subject_type` string(255)
- `subject_id` uuid
- `effective_datetime` datetime NULL
- `data_entered_by` foreign_key -> users_user [col: data_entered_by_id] NULL
- `performer` jsonb default=dict
- `value_type` string(255)
- `value` jsonb
- `note` string
- `method` jsonb default=dict
- `reference_range` jsonb default=list
- `interpretation` jsonb default=dict
- `parent` uuid NULL
- `questionnaire_response` foreign_key -> emr_facilityresourcequestionnaireresponse [col: questionnaire_response_id] NULL
- `component` jsonb default=list
- `observation_definition` foreign_key -> emr_observationdefinition [col: observation_definition_id] NULL

JSONB shapes (`history`, `meta`, `category`, `main_code`, `alternate_coding`, `performer`, `value`, `method`, `reference_range`, `interpretation`, `component`): `jsonb/emr_facilityresourceobservation.md`
