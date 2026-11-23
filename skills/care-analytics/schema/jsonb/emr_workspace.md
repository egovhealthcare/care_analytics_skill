# emr_workspace JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — WorkspaceBaseSpec, WorkspaceCreateSpec, WorkspaceMinimalReadSpec, WorkspaceReadSpec +1

## template

- dict, required — WorkspaceBaseSpec, WorkspaceCreateSpec, WorkspaceMinimalReadSpec, WorkspaceReadSpec +1
