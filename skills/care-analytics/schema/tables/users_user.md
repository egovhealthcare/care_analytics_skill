# users_user (User)

app: users | source: care/users/models.py
bases: AbstractUser (inherited columns: `_base_models.md`)

## Columns

- `external_id` uuid UNIQUE default=uuid.uuid4
- `username` string(150) UNIQUE
- `user_type` string(100) NULL
- `created_by` foreign_key -> users_user [col: created_by_id] NULL
- `geo_organization` foreign_key -> emr_organization [col: geo_organization_id] NULL
- `phone_number` string(14)
- `alt_phone_number` string(14) NULL
- `old_gender` integer NULL choices=[1|2|3]
- `gender` string(100) NULL
- `date_of_birth` date NULL
- `profile_picture_url` string(500) NULL
- `prefix` string(10) NULL
- `suffix` string(50) NULL
- `is_service_account` boolean default=False
- `deleted` boolean default=False
- `pf_endpoint` string NULL
- `pf_p256dh` string NULL
- `pf_auth` string NULL
- `totp_secret` string NULL
- `mfa_settings` jsonb default=dict
- `preferences` jsonb default=dict
- `cached_role_orgs` jsonb NULL
- `role_org_ids` array<integer> default=list
- `qualifications` jsonb default=list
- `communication` jsonb default=list

JSONB shapes (`mfa_settings`, `preferences`, `cached_role_orgs`, `qualifications`, `communication`): `jsonb/users_user.md`
