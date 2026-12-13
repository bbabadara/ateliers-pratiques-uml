# 🏋️ Projet Second — Application de suivi de fitness (UML)

Ce projet est une application de suivi de fitness, indépendante du projet bibliothèque. Elle met en pratique la modélisation UML avec StarUML.

## Fonctionnalités attendues

| Domaine | Entités | Fonctionnalités |
|---------|---------|-----------------|
| **Utilisateurs** | Utilisateur, Profil, Objectif | Créer un profil, définir des objectifs de forme |
| **Entraînements** | Séance, Exercice, Série | Enregistrer une séance, ajouter des exercices, suivre les séries |
| **Progression** | Progression, Poids, Mensurations | Suivre l'évolution du poids, des mensurations, des performances |
| **Rôles** | Utilisateur, Coach, Admin | Gérer les comptes, attribuer des programmes, consulter les stats |

## Règles métier

- Un utilisateur peut créer plusieurs séances d'entraînement.
- Une séance contient une ou plusieurs séries d'exercices.
- Un coach peut créer des programmes d'entraînement pour plusieurs utilisateurs.
- La progression est enregistrée périodiquement (poids, mensurations).

## Diagrammes UML à réaliser

| Diagramme | Contenu |
|-----------|---------|
| **Cas d'utilisation** | Acteurs (Utilisateur, Coach, Admin), cas d'utilisation (créer séance, suivre progression, gérer programme) |
| **Classes** | Utilisateur, Séance, Exercice, Série, Progression, Objectif, avec attributs et relations |
| **Séquences** | Créer une séance, Enregistrer une progression, Générer un rapport |
| **Activités** | Flux d'une séance d'entraînement, Flux de suivi de progression |
| **États-transitions** | Cycle de vie d'une séance (Planifiée → En cours → Terminée → Archivée), Cycle de vie d'un objectif (Actif → Atteint → Abandonné) |
| **Composants** | Interface utilisateur, Service d'entraînement, Service de progression, Base de données |
| **Déploiement** | Application web, Serveur d'application, Base de données, App mobile (optionnel) |

## Architecture attendue

```
fitness-app/
├── documentation/
│   ├── uml/
│   │   ├── cas-utilisation.mdj
│   │   ├── classes.mdj
│   │   ├── sequences.mdj
│   │   ├── activites.mdj
│   │   ├── etats.mdj
│   │   ├── composants.mdj
│   │   └── deploiement.mdj
│   └── exports/
│       ├── *.png
│       └── *.svg
```

## Exercices associés

Cet exercice peut être réalisé en parallèle des ateliers 00 à 06 du cours UML. Chaque atelier peut être appliqué à ce projet au lieu (ou en complément) du projet bibliothèque.

---

*Ce projet est un exercice d'application indépendant. Il n'est pas lié au projet bibliothèque du cours principal.*