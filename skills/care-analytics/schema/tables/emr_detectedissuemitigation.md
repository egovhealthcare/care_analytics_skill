# emr_detectedissuemitigation (DetectedIssueMitigation)

app: emr | source: care/emr/models/detected_issue.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `detected_issue` foreign_key -> emr_detectedissue [col: detected_issue_id]
- `note` string
- `status` string(25) default=active
- `entered_in_error_by` foreign_key -> users_user [col: entered_in_error_by_id] NULL
- `entered_in_error_at` datetime NULL

JSONB shapes (`history`, `meta`): `jsonb/emr_detectedissuemitigation.md`
