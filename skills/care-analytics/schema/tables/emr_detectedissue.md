# emr_detectedissue (DetectedIssue)

app: emr | source: care/emr/models/detected_issue.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `status` string(25)
- `category` string(25)
- `code` jsonb NULL
- `severity` string(25)
- `encounter` foreign_key -> emr_encounter [col: encounter_id]
- `patient` foreign_key -> emr_patient [col: patient_id]
- `note` string NULL

JSONB shapes (`history`, `meta`, `code`): `jsonb/emr_detectedissue.md`
