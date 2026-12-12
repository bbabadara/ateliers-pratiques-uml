# 🏛️ Projet final — Bibliothèque numérique (UML complet avec StarUML)

Ce projet final consiste à modéliser complètement l'application de **gestion de bibliothèque numérique** avec **tous les diagrammes UML** appriss au cours des 7 ateliers, rassemblés dans un **seul projet StarUML (`.mdj`)**.

## Objectif

Produire une conception UML complète et cohérente, du besoin métier (cas d'utilisation) à l'infrastructure physique (déploiement), en passant par la structure (classes), le comportement (séquences, activités, états) et l'architecture (composants).

## Diagrammes à inclure

| # | Diagramme | Fichier suggéré | Contenu |
|---|-----------|-----------------|---------|
| 1 | Cas d'utilisation | `00_CasUtilisation.mdj` ou dans le même projet | Acteurs, cas d'utilisation, relations include/extend |
| 2 | Classes | `01_Classes.mdj` | Utilisateur, Lecteur, Bibliothécaire, Livre, Categorie, Emprunt, relations |
| 3 | Séquences | `02_Sequences.mdj` | Emprunt de livre, retour de livre, authentification |
| 4 | Activités | `03_Activites.mdj` | Processus d'emprunt, processus de retour, processus d'inscription |
| 5 | États-transitions | `04_Etats.mdj` | Cycle de vie d'un emprunt, cycle de vie d'un utilisateur |
| 6 | Composants | `05_Composants.mdj` | Interface, services, repositories, base de données |
| 7 | Déploiement | `06_Deploiement.mdj` | Serveurs, artefacts, connexions, protocoles |

Vous pouvez créer **un seul fichier `.mdj`** contenant tous les diagrammes, ou **un fichier par diagramme**. L'important est la cohérence entre les diagrammes (mêmes noms de classes, mêmes acteurs, etc.).

## Cohérence attendue

Les éléments doivent être cohérents d'un diagramme à l'autre :

- Les **acteurs** du diagramme de cas d'utilisation doivent correspondre aux **classes Utilisateur** du diagramme de classes.
- Les **classes** du diagramme de classes doivent se retrouver dans les **composants** du diagramme de composants.
- Les **composants** doivent être déployés sur des **nœuds** dans le diagramme de déploiement.
- Les **messages** des diagrammes de séquences doivent correspondant aux **opérations** des classes.

## Livrable attendu

- Un ou plusieurs fichiers StarUML (`.mdj`) contenant tous les diagrammes
- Chaque diagramme exporté en image (PNG ou SVG)
- Un fichier `README.md` dans le projet décrivant les choix de conception

## Étapes suggérées

1. Créez un projet StarUML `bibliotheque_complete.mdj`.
2. Ajoutez les 7 diagrammes un par un.
3. Modélisez chaque diagramme en suivant les cours des ateliers 00 à 06.
4. Vérifiez la cohérence entre les diagrammes.
5. Exportez chaque diagramme en image.
6. Rédigez un court document de présentation (README.md) expliquant votre architecture.

## Outils StarUML utilisés

- Project (.mdj)
- Use Case Diagram
- Class Diagram
- Sequence Diagram
- Activity Diagram
- State Machine Diagram
- Component Diagram
- Deployment Diagram
- Export Image (PNG/SVG)

---