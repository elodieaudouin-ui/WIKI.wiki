# INSTALLATION ...
Objectif : Expliquer les prérequis et étapes pour installer le projet.

Contenu typique :

- Prérequis logiciels (ex : Python, Node.js)
- Étapes d’installation pas à pas
- Commandes à exécuter

# Installation

## Prérequis
- Python 3.10+
- Git

## Étapes
1. Cloner le dépôt : `git clone https://github.com/USER/REPO.git`
2. Installer les dépendances : `pip install -r requirements.txt`
3. Lancer le projet : `python main.py`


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
