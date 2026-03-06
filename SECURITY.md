# SECURITY.md

## Security principles
1. least privilege
2. secure defaults
3. defense in depth
4. auditable changes
5. no secrets in source control

## Approval required
Agents must stop and request approval before:
- destructive schema or storage changes
- permission model changes
- encryption model changes
- external exposure of new endpoints
- secret-management changes
- infrastructure changes with broad blast radius
- disabling or weakening controls
