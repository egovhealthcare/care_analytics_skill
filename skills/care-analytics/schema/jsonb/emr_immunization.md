# emr_immunization JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — BaseImmunizationSpec, ImmunizationCreateSpec, ImmunizationListSpec, ImmunizationRetrieveSpec +2

## code

- Coding (valueset-bound), required — BaseImmunizationSpec, ImmunizationCreateSpec, ImmunizationListSpec, ImmunizationRetrieveSpec +1
- Coding | MISSING, optional — ImmunizationUpdateSpec

## site

- Coding | MISSING, optional — BaseImmunizationSpec, ImmunizationCreateSpec, ImmunizationListSpec, ImmunizationRetrieveSpec +2

## route

- Coding | MISSING, optional — BaseImmunizationSpec, ImmunizationCreateSpec, ImmunizationListSpec, ImmunizationRetrieveSpec +2

## dose_quantity

- Quantity | MISSING, optional — BaseImmunizationSpec, ImmunizationCreateSpec, ImmunizationListSpec, ImmunizationRetrieveSpec +2

## definitions

- `Coding`: {system: str?, version: str?, code: str, display: str?}
- `Quantity`: {value: decimal?, unit: Coding?, meta: dict?, code: Coding?}
- unresolved refs: Coding, MISSING
