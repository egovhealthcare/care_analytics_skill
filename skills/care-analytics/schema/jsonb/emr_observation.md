# emr_observation JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — OTPObservationReadSpec, BaseObservationSpec, ObservationReadSpec, ObservationRetrieveSpec +2
- ClassVar, optional — ObservationCreateSpec

## category

- Coding?, optional — BaseObservationSpec, ObservationCreateSpec, ObservationReadSpec, ObservationRetrieveSpec +2

## main_code

- dict?, required — OTPObservationReadSpec
- Coding?, optional — BaseObservationSpec, ObservationReadSpec, ObservationRetrieveSpec, ObservationSpec +1
- Coding, required — ObservationCreateSpec

## alternate_coding

- CodeableConcept?, optional — BaseObservationSpec, ObservationCreateSpec, ObservationReadSpec, ObservationRetrieveSpec +2

## performer

- Performer?, optional — BaseObservationSpec, ObservationCreateSpec, ObservationReadSpec, ObservationRetrieveSpec +2

## value

- dict, required — OTPObservationReadSpec
- QuestionnaireSubmitResultValue, required — BaseObservationSpec, ObservationCreateSpec, ObservationReadSpec, ObservationRetrieveSpec +1
- QuestionnaireSubmitResultValue?, optional — ObservationUpdateSpec

## body_site

- Coding? (valueset-bound), optional — BaseObservationSpec, ObservationCreateSpec, ObservationReadSpec, ObservationRetrieveSpec +2

## method

- Coding? (valueset-bound), optional — BaseObservationSpec, ObservationCreateSpec, ObservationReadSpec, ObservationRetrieveSpec +2

## reference_range

- list[dict], required — OTPObservationReadSpec
- list[ReferenceRange], optional — BaseObservationSpec, ObservationReadSpec, ObservationRetrieveSpec, ObservationSpec +1

## interpretation

- dict | str?, required — OTPObservationReadSpec
- dict, optional — BaseObservationSpec, ObservationReadSpec, ObservationRetrieveSpec, ObservationSpec +1

## component

- list[dict], required — OTPObservationReadSpec
- list[Component], optional — BaseObservationSpec, ObservationCreateSpec, ObservationReadSpec, ObservationRetrieveSpec +2

## definitions

- `CodeableConcept`: {id: str?, coding: list[Coding]?, text: str?}
- `Component`: {value: QuestionnaireSubmitResultValue, interpretation: str | dict, reference_range: list[ReferenceRange], code: Coding?, note: str}
- `Performer`: {type: PerformerType, id: str}
- `QuestionnaireSubmitResultValue`: {value: str?, unit: Coding?, coding: Coding?}
- `ReferenceRange`: {min: float?, max: float?, unit: str?, interpretation: str, value: str?}
- `PerformerType`: 'related_person' | 'user'
- unresolved refs: ClassVar, Coding
