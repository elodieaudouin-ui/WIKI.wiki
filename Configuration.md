# **CONFIGURATION**

* ETAPE 1
* ETAPE 2
* ETAPE 3


## Diagramme de flux exemple
```mermaid
graph TD
    A[Début] --> B{Utilisateur connecté?}
    B -->|Oui| C[Afficher dashboard]
    B -->|Non| D[Page de connexion]
    D --> E[Saisir identifiants]
    E --> F{Identifiants valides?}
    F -->|Oui| C
    F -->|Non| G[Afficher erreur]
    G --> D

