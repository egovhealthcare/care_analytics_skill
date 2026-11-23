# emr_tagconfig JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — TagConfigBaseSpec, TagConfigReadSpec, TagConfigRetrieveSpec, TagConfigUpdateSpec +1

## cached_parent_json

- shape unknown — no spec declares this field (check serializers; default is dict)

## expiry_metadata

- TagConfigExpiryMetadata | MISSING, optional — TagConfigBaseSpec, TagConfigReadSpec, TagConfigRetrieveSpec, TagConfigUpdateSpec +1

## metadata

- TagConfigMetadata?, optional — TagConfigBaseSpec, TagConfigReadSpec, TagConfigRetrieveSpec, TagConfigUpdateSpec +1

## definitions

- `ExpiryOffset`: {days: int | MISSING, hours: int | MISSING, minutes: int | MISSING, seconds: int | MISSING}
- `TagConfigExpiryMetadata`: {modification_allowed: bool | MISSING, expiry_offset: ExpiryOffset | MISSING, autoset_expiry: bool | MISSING}
- `TagConfigMetadata`: {color: str?, icon: str?}
- unresolved refs: MISSING
