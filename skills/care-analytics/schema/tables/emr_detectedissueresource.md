# emr_detectedissueresource (DetectedIssueResource)

app: emr | source: care/emr/models/detected_issue.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `detected_issue` foreign_key -> emr_detectedissue [col: detected_issue_id]
- `resource_type` string(100)
- `resource_id` uuid
- `metadata` jsonb default=dict

JSONB shapes (`history`, `meta`, `metadata`): `jsonb/emr_detectedissueresource.md`

## Model meta

```json
{
 "constraints": "[models.UniqueConstraint(fields=['resource_type', 'resource_id', 'detected_issue'], condition=models.Q(deleted=False), name='unique_detected_issue_resource')]"
}
```
