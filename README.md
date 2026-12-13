# Cours UML — Modélisation objet avec StarUML

Apprenez la **modélisation UML** (Unified Modeling Language) pas à pas, en utilisant **StarUML** comme outil de conception. Ce cours est conçu pour être suivi indépendamment ou en complément des cours PHP, Java et Python de ce même dépôt.

## Prérequis

- **StarUML** installé (version 3.x ou supérieure, gratuite pour une utilisation éducative)
- Notions de base en programmation orientée objet (classes, objets, héritage)
- Un navigateur web (pour lire ce cours)

## Philosophie du cours

1. **UML d'abord, code ensuite** : on modélise avant d'implémenter.
2. **StarUML comme outil principal** : tous les exercices sont conçus pour être réalisés dans StarUML.
3. **Fil rouge commun** : une application de gestion de bibliothèque numérique (utilisateurs, livres, catégories, emprunts), identique à celle des cours PHP, Java et Python.
4. **Chaque atelier = un type de diagramme UML** avec cours, exercice guidé et exercice libre.

## Comment utiliser ce cours

1. Installez StarUML depuis [staruml.io](https://staruml.io/download).
2. Ouvrez le **portail** : `index.html` dans votre navigateur.
3. Suivez les ateliers **dans l'ordre** (00 → 06).
4. Chaque atelier contient :
   - **`README.md`** : le cours détaillé avec des exemples de diagrammes UML et des captures d'écran de StarUML.
   - **`exercice-guide/`** : un énoncé pas à pas avec des éléments à créer dans StarUML.
   - **`exercice-libre/`** : un énoncé autonome, sans guide, pour modéliser en solo.
5. Enregistrez vos fichiers StarUML au format `.mdj` (natif de StarUML).

## Sommaire des ateliers

| # | Atelier | Diagramme UML | Outil |
|---|---------|---------------|-------|
| 00 | Diagramme de cas d'utilisation | Acteurs, cas d'utilisation, relations | StarUML |
| 01 | Diagramme de classes | Classes, attributs, méthodes, visibilité, relations | StarUML |
| 02 | Diagramme de séquences | Lignes de vie, messages, interactions temporelles | StarUML |
| 03 | Diagramme d'activités | Flux de travail, décisions, partitions (swimlanes) | StarUML |
| 04 | Diagramme d'états-transitions | États, événements, gardes, transitions | StarUML |
| 05 | Diagramme de composants | Interfaces, ports, composants, dépendances | StarUML |
| 06 | Diagramme de déploiement | Nœuds, artefacts, infrastructure, connexions | StarUML |
| Projet | Conception UML complète | Tous les diagrammes sur le projet Bibliothèque | StarUML |

## Projet final

Le dossier `projet-final/` contient la modélisation UML complète de l'application Bibliothèque numérique, avec tous les diagrammes rassemblés dans un seul projet StarUML (`.mdj`).

## Astuces StarUML

| Action | Comment faire dans StarUML |
|--------|---------------------------|
| Créer un nouveau projet | Fichier > Nouveau > Projet, enregistrer en `.mdj` |
| Ajouter un diagramme | Clic droit sur le projet > Ajouter > Diagramme |
| Créer une classe | Outil Classe (barre d'outils) > clic dans le diagramme |
| Ajouter un attribut | Double-clic sur la classe > onglet Attributs |
| Ajouter une méthode | Double-clic sur la classe > onglet Opérations |
| Créer une association | Outil Association > clic sur classe A puis classe B |
| Créer un héritage | Outil Généralisation > clic sur enfant puis parent |
| Exporter en image | Fichier > Exporter > Image (PNG, SVG, etc.) |
| Exporter en PDF | Fichier > Exporter > PDF |

---

## 🔗 Parcours et liens vers les autres cours

Ce cours fait partie d'un ensemble de 6 supports pédagogiques disponibles dans le dossier parent `cours-php/`.

| Cours | Dossier | Thème principal | Niveau |
|-------|---------|-----------------|--------|
| **PHP POO → Laravel** | `cours-php/` | POO, architecture type Laravel, API REST, projet bibliothèque | Débutant → Avancé |
| **PHP Fondamentaux** | `cours-php-fondamentaux/` | Syntaxe, console CLI, procédural, sessions, PDO, fichiers, sécurité, SPA, MVC maison | Débutant → Intermédiaire |
| **Java** | `cours-java/` | POO, architecture en couches, Spring Boot, MVC, JPA, API REST, Security | Intermédiaire → Avancé |
| **Python** | `cours-python/` | POO, architecture en couches console, Flask, SQLAlchemy, API REST, Django | Intermédiaire → Avancé |
| **MERISE** | `cours-merise/` | MCD, MLD, MPD, MCT, MLT, MOT | Conception |

### 🗺️ Parcours suggéré depuis ce cours

1. **Java** — pour implémenter les classes et séquences UML en code concret
2. **Python** — pour implémenter les diagrammes UML avec Flask ou Django
3. **MERISE** — pour compléter la conception avec le modèle de données

### 🏗️ Projet interconnecté

Un **projet transversal Médiathèque complète** assemble tous les cours :
- API REST Java (Spring Boot)
- Interface web PHP procédural (consomme l'API Java)
- Scripts Python d'automatisation
- Conception UML et MERISE

Voir : `../projet-intercours/README.md`