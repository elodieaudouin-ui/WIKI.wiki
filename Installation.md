# INSTALLATION ...
Objectif : Expliquer les prérequis et étapes pour installer le projet.

Contenu typique :

- Prérequis logiciels (ex : Python, Node.js)
- Étapes d’installation pas à pas
- Commandes à exécuter


## Exemple de diagramme de classes
```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +login()
        +logout()
    }
    class Task {
        +int id
        +string title
        +boolean completed
        +complete()
    }
    User "1" --> "*" Task : owns
```
