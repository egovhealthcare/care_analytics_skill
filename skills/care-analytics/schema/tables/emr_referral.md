# emr_referral (Referral)

app: emr | source: care/emr/models/referral.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `availability` foreign_key -> emr_referralavailability [col: availability_id]
- `patient` foreign_key -> emr_patient [col: patient_id]
- `encounter` foreign_key -> emr_encounter [col: encounter_id] NULL
- `title` string(255)
- `note` string
- `status` string(100) idx default=pending
- `assignees` jsonb default=list
- `assignee_users` array<integer> default=list
- `thread` one_to_one -> emr_notethread [col: thread_id] NULL

JSONB shapes (`history`, `meta`, `assignees`): `jsonb/emr_referral.md`

## Model meta

```json
{
 "indexes": "[GinIndex(fields=['assignee_users'], name='referral_assignees_gin')]"
}
```
