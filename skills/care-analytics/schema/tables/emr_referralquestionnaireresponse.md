# emr_referralquestionnaireresponse (ReferralQuestionnaireResponse)

app: emr | source: care/emr/models/referral.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `referral` foreign_key -> emr_referral [col: referral_id]
- `questionnaire` foreign_key -> emr_questionnaire [col: questionnaire_id]
- `questionnaire_response` jsonb default=dict
- `questionnaire_revision` integer default=1
- `questionnaire_snapshot` jsonb default=dict
- `status` string(100) default=completed
- `questionnaire_type` string(100) default=request

JSONB shapes (`history`, `meta`, `questionnaire_response`, `questionnaire_snapshot`): `jsonb/emr_referralquestionnaireresponse.md`
