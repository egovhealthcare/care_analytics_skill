# emr_condition JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — BaseConditionSpec, ChronicConditionUpdateSpec, ConditionReadSpec, ConditionSpec +3

## code

- Coding (valueset-bound), required — ChronicConditionUpdateSpec, ConditionSpec, ConditionUpdateSpec, SymptomSpec +1
- Coding, required — ConditionReadSpec

## body_site

- Coding? (valueset-bound), optional — ChronicConditionUpdateSpec, ConditionSpec, ConditionUpdateSpec, SymptomSpec +1
- Coding?, optional — ConditionReadSpec

## onset

- ConditionOnSetSpec, optional — ChronicConditionUpdateSpec, ConditionReadSpec, ConditionSpec, ConditionUpdateSpec +2

## abatement

- ConditionAbatementSpec, optional — ChronicConditionUpdateSpec, ConditionReadSpec, ConditionSpec, ConditionUpdateSpec +2

## definitions

- `Coding`: {system: str?, version: str?, code: str, display: str?}
- `ConditionAbatementSpec`: {meta: dict, abatement_datetime: datetime?, abatement_age: int?, abatement_string: str?, note: str?}
- `ConditionOnSetSpec`: {meta: dict, onset_datetime: datetime?, onset_age: int?, onset_string: str?, note: str?}
