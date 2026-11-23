# emr_referralavailability_questionnaires (ReferralAvailabilityQuestionnaire)

app: emr | source: care/emr/models/referral.py
bases: models.Model (inherited columns: `_base_models.md`)

## Columns

- `availability` foreign_key -> emr_referralavailability [col: referralavailability_id]
- `questionnaire` foreign_key -> emr_questionnaire [col: questionnaire_id]
- `questionnaire_type` string(100) default=request

## Model meta

```json
{
 "db_table": "emr_referralavailability_questionnaires",
 "unique_together": [
  [
   "availability",
   "questionnaire"
  ]
 ]
}
```
