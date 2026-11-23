# emr_procedure JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — BaseProcedureSpec, ProcedureCreateSpec, ProcedureReadSpec, ProcedureRetrieveSpec +1

## status_reason

- Coding? (valueset-bound), optional — ProcedureCreateSpec
- Coding?, optional — ProcedureReadSpec, ProcedureRetrieveSpec
- Coding? | MISSING, optional — ProcedureUpdateSpec

## category

- list[Coding], optional — ProcedureCreateSpec, ProcedureReadSpec, ProcedureRetrieveSpec
- list[Coding] | MISSING, optional — ProcedureUpdateSpec

## code

- Coding (valueset-bound), required — ProcedureCreateSpec
- Coding, required — ProcedureReadSpec, ProcedureRetrieveSpec
- Coding | MISSING, optional — ProcedureUpdateSpec

## occurrence

- ProcedureOccurrenceSpec, optional — ProcedureCreateSpec, ProcedureReadSpec, ProcedureRetrieveSpec
- ProcedureOccurrenceSpec | MISSING, optional — ProcedureUpdateSpec

## body_site

- list[Coding], optional — ProcedureCreateSpec, ProcedureReadSpec, ProcedureRetrieveSpec
- list[Coding] | MISSING, optional — ProcedureUpdateSpec

## reason

- list[Coding], optional — ProcedureCreateSpec, ProcedureReadSpec, ProcedureRetrieveSpec
- list[Coding] | MISSING, optional — ProcedureUpdateSpec

## definitions

- `Coding`: {system: str?, version: str?, code: str, display: str?}
- `PeriodSpec`: {start: datetime?, end: datetime?}
- `ProcedureOccurrenceSpec`: {occurrence_datetime: AwareDatetime?, occurrence_period: PeriodSpec?, occurrence_string: str?}
- unresolved refs: AwareDatetime, MISSING
