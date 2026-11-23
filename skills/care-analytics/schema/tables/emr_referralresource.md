# emr_referralresource (ReferralResource)

app: emr | source: care/emr/models/referral.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `referral` foreign_key -> emr_referral [col: referral_id]
- `resource_type` string(100)
- `resource_id` uuid
- `attachment_type` string(100) default=source
- `metadata` jsonb default=dict

JSONB shapes (`history`, `meta`, `metadata`): `jsonb/emr_referralresource.md`

## Model meta

```json
{
 "constraints": "[models.UniqueConstraint(fields=['referral', 'resource_type', 'resource_id'], condition=models.Q(deleted=False), name='unique_referral_resource')]",
 "indexes": "[models.Index(fields=['resource_type', 'resource_id'], condition=models.Q(deleted=False), name='referral_resource_reverse_idx')]"
}
```
