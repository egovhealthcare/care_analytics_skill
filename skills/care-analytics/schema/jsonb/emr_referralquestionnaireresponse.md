# emr_referralquestionnaireresponse JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — ReferralQuestionnaireResponseCreateSpec, ReferralQuestionnaireResponseReadSpec

## questionnaire_response

- QuestionnaireResponseSubmission, required — ReferralQuestionnaireResponseCreateSpec
- dict, required — ReferralQuestionnaireResponseReadSpec

## questionnaire_snapshot

- dict, required — ReferralQuestionnaireResponseReadSpec

## definitions

- `QuestionnaireResponseSubmission`: {results: list[QuestionnaireSubmitResult]}
- `QuestionnaireSubmitResult`: {question_id: uuid | uuid, body_site: Coding?, method: Coding?, taken_at: datetime?, values: list[QuestionnaireSubmitResultValue], note: str?, sub_results: list[list[?]]}
- `QuestionnaireSubmitResultValue`: {value: str?, unit: Coding?, coding: Coding?}
- unresolved refs: Coding
