## GUIDE DE DEMARRAGE

# Usage

## Exemples
- Ajouter un utilisateur : `python main.py add-user --name Alice`
- Lister les tâches : `python main.py list-tasks`

## Exemple diagramme de séquence

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Database

    Client->>API: POST /users
    API->>Database: INSERT user
    Database-->>API: User created
    API-->>Client: 201 Created
```
