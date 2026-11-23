# emr_immunizationrecommendation JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — ImmunizationPolicyTemplateSpec, BaseImmunizationRecommendationSpec, ImmunizationRecommendationCreateSpec, ImmunizationRecommendationListSpec +2

## codes

- list[Coding] | MISSING, optional — ImmunizationPolicyTemplateSpec, BaseImmunizationRecommendationSpec, ImmunizationRecommendationCreateSpec, ImmunizationRecommendationListSpec +2

## diseases

- list[Coding] | MISSING, optional — ImmunizationPolicyTemplateSpec, BaseImmunizationRecommendationSpec, ImmunizationRecommendationCreateSpec, ImmunizationRecommendationListSpec +2

## definitions

- `Coding`: {system: str?, version: str?, code: str, display: str?}
- unresolved refs: MISSING
