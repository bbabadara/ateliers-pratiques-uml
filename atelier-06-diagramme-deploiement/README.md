# Atelier 06 — Diagramme de déploiement UML (StarUML)

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but d'un diagramme de déploiement UML ;
2. Identifier les **nœuds**, les **artefacts** et les **connexions** ;
3. Modéliser l'infrastructure physique d'un système ;
4. Créer un diagramme de déploiement dans **StarUML** ;
5. Exporter le diagramme en image.

---

## 1. Qu'est-ce qu'un diagramme de déploiement ?

Le diagramme de déploiement décrit **l'architecture physique** d'un système : les serveurs, machines, bases de données, et comment les composants logiciels (artefacts) sont déployés sur ces nœuds.

Il montre où s'exécute chaque partie du système et comment les nœuds communiquent entre eux.

---

## 2. Éléments UML

| Élément | Symbole StarUML | Signification |
|---------|-----------------|---------------|
| **Nœud** | 🖥️ cube 3D | Ressource de calcul (serveur, ordinateur, conteneur, appareil mobile) |
| **Artefact** | 📄 rectangle avec stéréotype `<<artifact>>` | Fichier déployé (JAR, WAR, DLL, exécutable, script) |
| **Connexion (association)** | 🔗 ligne | Lien de communication entre deux nœuds |
| **Protocole** | texte au-dessus de la ligne | Protocole utilisé (HTTP, TCP, JDBC, SSH, etc.) |
| **Déploiement** | 🔗 flèche de dépendance | Un artefact est déployé sur un nœud |
| **Conteneur** | 📦 rectangle avec stéréotype `<<container>>` | Environnement d'exécution (Docker, Kubernetes pod, JVM) |

---

## 3. Exemple : Déploiement de la bibliothèque numérique

### Nœuds physiques

| Nœud | Type | Rôle |
|------|------|------|
| `Serveur Web` | Serveur | Héberge l'interface utilisateur (Frontend) |
| `Serveur d'Application` | Serveur | Héberge l'API REST et la logique métier |
| `Serveur de Base de Données` | Serveur | Héberge MySQL/PostgreSQL |
| `Navigateur Utilisateur` | Appareil client | Affiche l'interface web |

### Artefacts déployés

| Artefact | Nœud cible | Description |
|----------|------------|-------------|
| `interface.war` | Serveur Web | Application web frontend |
| `api.jar` | Serveur d'Application | API REST Spring Boot/Flask/Django |
| `bd_script.sql` | Serveur de Base de Données | Script d'initialisation de la base |

### Connexions

| De | Vers | Protocole |
|----|------|-----------|
| Navigateur Utilisateur | Serveur Web | HTTP/HTTPS |
| Serveur Web | Serveur d'Application | HTTP/REST (JSON) |
| Serveur d'Application | Serveur de Base de Données | JDBC / SQL |

---

## 4. Créer ce diagramme dans StarUML

### Étape 1 : Créer le projet

1. Lancez StarUML.
2. Fichier > Nouveau > Projet.
3. Enregistrez sous `bibliotheque_deploiement.mdj`.

### Étape 2 : Ajouter un diagramme de déploiement

1. Clic droit sur le projet > Ajouter > Diagramme.
2. Sélectionnez **Deployment Diagram**.
3. Nommez-le `Déploiement - Bibliothèque`.

### Étape 3 : Créer les nœuds

1. Sélectionnez l'outil **Node** dans la palette.
2. Cliquez dans le diagramme pour placer un nœud.
3. Double-cliquez pour renommer (`Serveur Web`, `Serveur d'Application`, etc.).
4. Vous pouvez ajouter le stéréotype `<<serveur>>`, `<<client>>`, `<<base de données>>` si souhaité.

### Étape 4 : Créer les artefacts

1. Sélectionnez l'outil **Artifact** dans la palette.
2. Cliquez sur un nœud pour y déployer l'artefact.
3. Double-cliquez pour renommer (`interface.war`, `api.jar`, etc.).
4. L'artefact apparaît à l'intérieur ou lié au nœud.

### Étape 5 : Créer les connexions

1. Sélectionnez l'outil **Association** (ligne).
2. Cliquez sur un nœud, puis sur un autre nœud.
3. Double-cliquez sur la ligne pour ajouter le protocole (ex: `HTTP`, `JDBC`).

### Étape 6 : Créer des déploiements (dépendances artefact → nœud)

1. Sélectionnez l'outil **Dependency**.
2. Cliquez sur l'artefact, puis sur le nœud cible.

### Étape 7 : Exporter

1. Fichier > Exporter > Image.
2. Choisissez PNG ou SVG.

---

## 5. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour recréer le diagramme de déploiement de la bibliothèque dans StarUML.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez le déploiement d'une application web complète (frontend, backend, base de données, cache, load balancer).

---