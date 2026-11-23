# emr_facilityresourceobservation JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## category

- Coding?, optional — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## main_code

- Coding?, optional — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## alternate_coding

- CodeableConcept?, optional — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## performer

- Performer?, optional — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## value

- QuestionnaireSubmitResultValue, required — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## method

- Coding? (valueset-bound), optional — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## reference_range

- list[ReferenceRange], optional — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## interpretation

- dict, optional — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## component

- list[Component], optional — BaseResourceObservationSpec, ResourceObservationReadSpec, ResourceObservationRetrieveSpec, ResourceObservationSpec

## definitions

- `CodeableConcept`: {id: str?, coding: list[Coding]?, text: str?}
- `Component`: {value: QuestionnaireSubmitResultValue, interpretation: str | dict, reference_range: list[ReferenceRange], code: Coding?, note: str}
- `Performer`: {type: PerformerType, id: str}
- `QuestionnaireSubmitResultValue`: {value: str?, unit: Coding?, coding: Coding?}
- `ReferenceRange`: {min: float?, max: float?, unit: str?, interpretation: str, value: str?}
- `PerformerType`: 'related_person' | 'user'
- unresolved refs: Coding
