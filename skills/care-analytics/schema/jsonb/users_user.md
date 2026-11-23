# users_user JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## mfa_settings

- shape unknown — no spec declares this field (check serializers; default is dict)

## preferences

- dict, required — CurrentUserRetrieveSpec

## cached_role_orgs

- shape unknown — no spec declares this field (check serializers; default is ??)

## qualifications

- shape unknown — no spec declares this field (check serializers; default is list[?])

## communication

- list[UserCommunicationSpec], optional — CurrentUserRetrieveSpec, UserCreateSpec, UserRetrieveSpec, UserSpec +1

## definitions

- `UserCommunicationSpec`: {language: UserLanguageSpec, preferred: bool, proficiency: CEFRLevel?}
- `UserLanguageSpec`: {code: str, system: 'urn:iso:std:iso:639:-3'}
- `CEFRLevel`: 'A1' | 'A2' | 'B1' | 'B2' | 'C1' | 'C2'
