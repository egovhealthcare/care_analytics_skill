# emr_schedule JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — ScheduleBaseSpec, ScheduleCreateSpec, ScheduleReadSpec, ScheduleRetrieveSpec +2

## care_team

- list[EncounterCareTeamMemberSpec], optional — ScheduleCreateSpec, ScheduleUpdateSpec, ScheduleWriteSpec
- list[dict], optional — ScheduleRetrieveSpec

## extensions

- shape unknown — no spec declares this field (check serializers; default is dict)

## definitions

- `Coding`: {system: str?, version: str?, code: str, display: str?}
- `EncounterCareTeamMemberSpec`: {user_id: uuid, role: Coding}
