# emr_referralavailability (ReferralAvailability)

app: emr | source: care/emr/models/referral.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `entity_type` string(100)
- `external_organization` foreign_key -> emr_organization [col: external_organization_id] NULL
- `internal_organization` foreign_key -> emr_facilityorganization [col: internal_organization_id] NULL
- `facility` foreign_key -> facility_facility [col: facility_id] NULL
- `external_entity` jsonb default=dict
- `status` string(100) idx default=draft
- `name` string(255)
- `description` string
- `is_public` boolean default=False
- `care_team` jsonb default=list
- `referral_type` string(100)
- `questionnaires` many_to_many -> emr_questionnaire (through ReferralAvailabilityQuestionnaire)

JSONB shapes (`history`, `meta`, `external_entity`, `care_team`): `jsonb/emr_referralavailability.md`

## Model meta

```json
{
 "constraints": "[models.CheckConstraint(condition=models.Q(entity_type='external_organization', external_organization__isnull=False, internal_organization__isnull=True, facility__isnull=True) | models.Q(entity_type='internal_organization', external_organization__isnull=True, internal_organization__isnull=False) | models.Q(entity_type='facility', external_organization__isnull=True, internal_organization__isnull=True, facility__isnull=False) | models.Q(entity_type='external', external_organization__isnull=True, internal_organization__isnull=True, facility__isnull=True), name='referral_availability_target')]"
}
```
