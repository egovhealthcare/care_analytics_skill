# emr_tagdeleterequest (TagDeleteRequest)

app: emr | source: care/emr/models/tag_config.py
bases: models.Model (inherited columns: `_base_models.md`)

## Columns

- `resource_type` string(255)
- `resource_id` integer
- `tag_config` foreign_key -> emr_tagconfig [col: tag_config_id]
- `trigger_at` datetime idx

## Model meta

```json
{
 "constraints": "[models.UniqueConstraint(fields=['resource_type', 'resource_id', 'tag_config'], name='unique_tag_delete_request')]"
}
```
