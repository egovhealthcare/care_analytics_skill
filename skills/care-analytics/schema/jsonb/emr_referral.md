# emr_referral JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — ReferralCreateSpec, ReferralReadSpec, ReferralRetrieveSpec, ReferralSpec +1

## assignees

- list[dict], required — ReferralReadSpec, ReferralRetrieveSpec
- list[EncounterCareTeamMemberSpec] | MISSING, optional — ReferralUpdateSpec

## definitions

- unresolved refs: EncounterCareTeamMemberSpec, MISSING
