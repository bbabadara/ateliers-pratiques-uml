# Exercice guidé — Déploiement de la bibliothèque

## Énoncé

Recréez dans StarUML le diagramme de déploiement de la bibliothèque numérique décrit dans le cours.

## Nœuds à créer

| Nom | Stéréotype | Description |
|-----|------------|-------------|
| `Navigateur Utilisateur` | `<<client>>` | Navigateur web du lecteur/bibliothécaire |
| `Serveur Web` | `<<serveur>>` | Héberge le frontend |
| `Serveur d'Application` | `<<serveur>>` | Héberge l'API REST |
| `Serveur de Base de Données` | `<<base de données>>` | Héberge MySQL/PostgreSQL |

## Artefacts à créer

| Artefact | Déployé sur |
|----------|-------------|
| `interface.war` | Serveur Web |
| `api.jar` | Serveur d'Application |
| `init_db.sql` | Serveur de Base de Données |

## Connexions à créer

| Nœud source | Nœud cible | Protocole |
|-------------|------------|-----------|
| Navigateur Utilisateur | Serveur Web | HTTP/HTTPS |
| Serveur Web | Serveur d'Application | HTTP REST (JSON) |
| Serveur d'Application | Serveur de Base de Données | JDBC/SQL |

## Déploiements (artefact → nœud)

- `interface.war` déployé sur `Serveur Web`
- `api.jar` déployé sur `Serveur d'Application`
- `init_db.sql` déployé sur `Serveur de Base de Données`

## Étapes dans StarUML

1. Fichier > Nouveau > Projet → `bibliotheque_deploiement.mdj`
2. Ajouter un diagramme Deployment Diagram
3. Créer les 4 nœuds avec l'outil Node
4. Créer les 3 artefacts avec l'outil Artifact, déployés sur leurs nœuds
5. Créer les 3 connexions avec l'outil Association
6. Ajouter les protocoles sur chaque connexion
7. Organiser et exporter en image

## Livrable attendu

Fichier `bibliotheque_deploiement.mdj` avec le diagramme de déploiement complet.

---