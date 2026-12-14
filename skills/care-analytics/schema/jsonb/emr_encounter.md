# emr_encounter JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — OTPEncounterBaseSpec, EncounterCreateSpec, EncounterListSpec, EncounterRetrieveSpec +1

## status_history

- dict, required — EncounterListSpec, EncounterRetrieveSpec

## period

- dict, required — OTPEncounterBaseSpec
- PeriodSpec, optional — EncounterCreateSpec, EncounterListSpec, EncounterRetrieveSpec, EncounterSpecBase

## hospitalization

- HospitalizationSpec?, optional — EncounterCreateSpec, EncounterListSpec, EncounterRetrieveSpec, EncounterSpecBase

## care_team

- list[dict], optional — EncounterListSpec, EncounterRetrieveSpec

## tags_data

- shape unknown — no spec declares this field (check serializers; default is dict)

## extensions

- dict, optional — EncounterRetrieveSpec

## definitions

- `HospitalizationSpec`: {re_admission: bool?, admit_source: AdmitSourcesChoices?, discharge_disposition: DischargeDispositionChoices?, diet_preference: DietPreferenceChoices?}
- `PeriodSpec`: {start: datetime?, end: datetime?}
- `AdmitSourcesChoices`: 'hosp_trans' | 'emd' | 'outp' | 'born' | 'gp' | 'mp' | 'nursing' | 'psych' | 'rehab' | 'other'
- `DietPreferenceChoices`: 'vegetarian' | 'dairy_free' | 'nut_free' | 'gluten_free' | 'vegan' | 'halal' | 'kosher' | 'none'
- `DischargeDispositionChoices`: 'home' | 'alt_home' | 'other_hcf' | 'hosp' | 'long' | 'aadvice' | 'exp' | 'psy' | 'rehab' | 'snf' | 'oth'
