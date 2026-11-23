# emr_immunizationpolicy JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — ImmunizationPolicyCreateSpec, ImmunizationPolicyListSpec, ImmunizationPolicyRetrieveSpec, ImmunizationPolicySpec +1

## policy_template

- ImmunizationPolicyTemplateSpec, required — ImmunizationPolicyCreateSpec, ImmunizationPolicyListSpec, ImmunizationPolicyRetrieveSpec, ImmunizationPolicySpec +1

## definitions

- `Coding`: {system: str?, version: str?, code: str, display: str?}
- `ImmunizationPolicyTemplateSpec`: {meta: dict, id: uuid?, codes: list[Coding] | MISSING, diseases: list[Coding] | MISSING, due_date: int | MISSING, earliest_date: int | MISSING, overdue_date: int | MISSING, description: str | MISSING, series: str | MISSING, dose_number: str | MISSING, series_number: str | MISSING, is_group: bool, children: list[?]}
- unresolved refs: MISSING
