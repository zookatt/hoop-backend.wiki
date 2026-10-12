# Base de datos y diagramas

HOOP usa MySQL 8 y JPA/Hibernate.

Base de datos local:

```text
hoop
```

## Tablas principales

- `user_role`
- `users`
- `user_credentials`
- `user_characteristics`
- `incident`

## Relaciones principales

```text
UserRole 1 ---- N User

User 1 ---- 1 UserCredentials

User 1 ---- 1 UserCharacteristics

User 1 ---- N Incident
        creates

User 1 ---- N Incident
        assigned
```

## Incident

Campos principales:

```text
id
created_by
assigned_to
title
description
room_number
department
priority
status
created_at
updated_at
```

`created_by` es obligatorio.

`assigned_to` puede ser `null` porque una incidencia puede estar creada pero todavia no asignada.

## Diagramas

### Diagrama de clases

<img width="1612" height="1044" alt="HOOP - Class Diagram" src="https://github.com/user-attachments/assets/0061011a-309c-4795-9176-f4626b07098e" />

### Diagrama de base de datos

<img width="621" height="732" alt="HOOP - Database Diagram" src="https://github.com/user-attachments/assets/9fc3b034-b3cb-4f37-9ff1-5f8e3b47c927" />

El detalle completo del modelo esta en `docs/database_model.md`.