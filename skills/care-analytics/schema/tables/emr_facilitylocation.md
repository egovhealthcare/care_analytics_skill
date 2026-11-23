# emr_facilitylocation (FacilityLocation)

app: emr | source: care/emr/models/location.py
bases: EMRBaseModel (inherited columns: `_base_models.md`)

## Columns

- `status` string(255)
- `operational_status` string(255)
- `system_availability_status` string(255)
- `name` string(255)
- `description` string(255)
- `mode` string(255)
- `location_type` jsonb NULL default=dict
- `form` string(255)
- `inventory_usage` string(255) default=none
- `facility_organization_cache` array<integer> default=list
- `facility` foreign_key -> facility_facility [col: facility_id]
- `parent` foreign_key -> emr_facilitylocation [col: parent_id] NULL
- `has_children` boolean default=False
- `has_sub_locations` boolean default=False
- `has_beds` boolean default=False
- `level_cache` integer default=0
- `parent_cache` array<integer> default=list
- `metadata` jsonb default=dict
- `cached_parent_json` jsonb default=dict
- `root_location` foreign_key -> emr_facilitylocation [col: root_location_id] NULL
- `current_encounter` foreign_key -> emr_encounter [col: current_encounter_id] NULL
- `sort_index` integer default=0
- `tags` array<integer> default=list
- `tags_data` jsonb default=dict

JSONB shapes (`history`, `meta`, `location_type`, `metadata`, `cached_parent_json`, `tags_data`): `jsonb/emr_facilitylocation.md`
