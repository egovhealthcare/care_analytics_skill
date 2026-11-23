# emr_referralavailability JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — ReferralAvailabilityCreateSpec, ReferralAvailabilityReadSpec, ReferralAvailabilityRetrieveSpec, ReferralAvailabilitySpec +1

## external_entity

- dict, optional — ReferralAvailabilityCreateSpec
- dict, required — ReferralAvailabilityReadSpec, ReferralAvailabilityRetrieveSpec

## care_team

- list[EncounterCareTeamMemberSpec], optional — ReferralAvailabilityCreateSpec
- list[dict], required — ReferralAvailabilityReadSpec, ReferralAvailabilityRetrieveSpec
- list[EncounterCareTeamMemberSpec] | MISSING, optional — ReferralAvailabilityUpdateSpec

## definitions

- unresolved refs: EncounterCareTeamMemberSpec, MISSING
