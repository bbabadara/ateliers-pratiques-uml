# Atelier 05 — Diagramme de composants UML (StarUML)

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but d'un diagramme de composants UML ;
2. Identifier les **composants**, les **interfaces fournies et requises**, et les **ports** ;
3. Modéliser les dépendances entre composants logiciels ;
4. Créer un diagramme de composants dans **StarUML** ;
5. Exporter le diagramme en image.

---

## 1. Qu'est-ce qu'un diagramme de composants ?

Le diagramme de composants décrit l'**organisation des composants logiciels** d'un système et leurs dépendances. Un composant est un élément modulaire, remplaçable, qui encapsule du contenu et expose des interfaces.

Contrairement au diagramme de classes (qui modélise le code), le diagramme de composants modélise l'**architecture logicielle à un niveau supérieur** (modules, bibliothèques, services, microservices).

---

## 2. Éléments UML

| Élément | Symbole StarUML | Signification |
|---------|-----------------|---------------|
| **Composant** | 📦 rectangle avec stéréotype `<<component>>` | Unité modulaire de code (bibliothèque, service, module, microservice) |
| **Interface fournie** | 🔗 cercle plein | Services que le composant expose aux autres |
| **Interface requise** | 🔗 cercle vide (demi-cercle) | Services dont le composant a besoin pour fonctionner |
| **Port** | 🟦 petit carré sur le bord du composant | Point d'interaction spécifique entre le composant et l'extérieur |
| **Dépendance** | 🔗 flèche pointillée avec flèche ouverte | Un composant dépend d'un autre |
| **Réalisation** | 🔗 flèche pointillée avec triangle vide | Un composant implémente une interface |
| **Nœud (déploiement)** | 🖥️ cube 3D | Serveur ou machine sur laquelle un composant est déployé |

---

## 3. Exemple : Architecture de la bibliothèque numérique

### Composants

| Composant | Rôle | Interfaces fournies | Interfaces requises |
|-----------|------|---------------------|---------------------|
| `InterfaceUtilisateur` | Interface web/mobile | `IGestionLivres`, `IGestionEmprunts` | `IAuthentification`, `IServiceLivre` |
| `ServiceLivre` | Logique métier des livres | `IServiceLivre` | `IRepositoryLivre` |
| `ServiceEmprunt` | Logique métier des emprunts | `IServiceEmprunt` | `IRepositoryEmprunt`, `IServiceLivre` |
| `RepositoryLivre` | Accès base de données livres | `IRepositoryLivre` | `IBaseDonnees` |
| `RepositoryEmprunt` | Accès base de données emprunts | `IRepositoryEmprunt` | `IBaseDonnees` |
| `ServiceAuth` | Authentification | `IAuthentification` | `IBaseDonnees` |
| `BaseDonnees` | Stockage persistant | `IBaseDonnees` | - |

### Dépendances

- `InterfaceUtilisateur` dépend de `ServiceLivre`, `ServiceEmprunt`, `ServiceAuth`
- `ServiceLivre` dépend de `RepositoryLivre`
- `ServiceEmprunt` dépend de `RepositoryEmprunt`, `ServiceLivre`
- `RepositoryLivre` dépend de `BaseDonnees`
- `RepositoryEmprunt` dépend de `BaseDonnees`
- `ServiceAuth` dépend de `BaseDonnees`

---

## 4. Créer ce diagramme dans StarUML

### Étape 1 : Créer le projet

1. Lancez StarUML.
2. Fichier > Nouveau > Projet.
3. Enregistrez sous `bibliotheque_composants.mdj`.

### Étape 2 : Ajouter un diagramme de composants

1. Clic droit sur le projet > Ajouter > Diagramme.
2. Sélectionnez **Component Diagram**.
3. Nommez-le `Composants - Bibliothèque`.

### Étape 3 : Créer les composants

1. Sélectionnez l'outil **Component** dans la palette.
2. Cliquez dans le diagramme pour placer un composant.
3. Double-cliquez pour renommer (`InterfaceUtilisateur`, `ServiceLivre`, etc.).
4. Ajoutez le stéréotype `<<component>>` si nécessaire.

### Étape 4 : Créer les interfaces

1. Sélectionnez l'outil **Provided Interface** (cercle plein) pour une interface fournie.
2. Cliquez sur le bord du composant pour l'attacher.
3. Sélectionnez l'outil **Required Interface** (cercle vide) pour une interface requise.
4. Cliquez sur le bord du composant pour l'attacher.
5. Double-cliquez pour nommer chaque interface (`IServiceLivre`, `IRepositoryLivre`, etc.).

### Étape 5 : Créer les ports (optionnel)

1. Sélectionnez l'outil **Port** (petit carré).
2. Cliquez sur le bord d'un composant pour créer un port.
3. Attachez des interfaces fournies ou requises au port.

### Étape 6 : Créer les dépendances

1. Sélectionnez l'outil **Dependency** (flèche pointillée).
2. Cliquez sur le composant source, puis sur le composant cible.
3. Ou connectez une interface requise à une interface fournie pour montrer la réalisation.

### Étape 7 : Exporter

1. Fichier > Exporter > Image.
2. Choisissez PNG ou SVG.

---

## 5. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour recréer le diagramme de composants de la bibliothèque dans StarUML.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez l'architecture composants d'un système de réservation de voyage (vols, hôtels, paiement).

---