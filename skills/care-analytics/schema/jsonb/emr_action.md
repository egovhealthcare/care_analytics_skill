# emr_action JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — ActionConfigurationReadSpec, ActionConfigurationRetrieveSpec, ActionConfigurationUpdateSpec, ActionConfigurationWriteSpec +1

## actions

- list[dict], required — ActionConfigurationReadSpec, ActionConfigurationRetrieveSpec, ActionConfigurationWriteSpec, BaseActionConfigurationSpec
- list[dict] | MISSING, optional — ActionConfigurationUpdateSpec

## definitions

- unresolved refs: MISSING
