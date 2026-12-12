# Atelier 00 — Diagramme de cas d'utilisation (StarUML)

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but d'un diagramme de cas d'utilisation UML ;
2. Identifier les **acteurs** et les **cas d'utilisation** d'un système ;
3. Modéliser les relations entre acteurs et cas d'utilisation ;
4. Créer un diagramme de cas d'utilisation dans **StarUML** ;
5. Exporter le diagramme en image depuis StarUML.

---

## 1. Qu'est-ce qu'un diagramme de cas d'utilisation ?

Le diagramme de cas d'utilisation décrit **ce que le système fait**, du point de vue d'un utilisateur externe. Il ne montre pas comment le système fonctionne à l'intérieur, mais quelles fonctionnalités sont offertes à quels utilisateurs.

### Éléments UML

| Élément | Symbole StarUML | Signification |
|---------|-----------------|---------------|
| **Acteur** | 👤 bonhomme | Rôle joué par un utilisateur ou un système externe qui interagit avec le système |
| **Cas d'utilisation** | 🟡 ellipse | Une fonctionnalité du système apportant de la valeur à un acteur |
| **Système** | 📦 rectangle avec « system » | Délimite la frontière du système |
| **Association** | 🔗 ligne simple | Un acteur participe à un cas d'utilisation |
| **Include** | 🔗 ligne avec stéréotype `<<include>>` | Un cas d'utilisation inclut obligatoirement un autre |
| **Extend** | 🔗 ligne avec stéréotype `<<extend>>` | Un cas d'utilisation peut étendre un autre conditionnellement |
| **Généralisation** | 🔗 flèche triangulaire vide | Un acteur ou cas d'utilisation spécialise un autre |

---

## 2. Méthode de construction

1. **Identifier les acteurs** : qui utilise le système ? (humain, autre système, matériel)
2. **Identifier les cas d'utilisation** : quelles actions chaque acteur peut-il effectuer ?
3. **Associer acteurs et cas d'utilisation** : quel acteur déclenche quel cas d'utilisation ?
4. **Ajouter des relations avancées** : `<<include>>`, `<<extend>>`, généralisation si nécessaire.

---

## 3. Exemple : Bibliothèque numérique

### Acteurs

| Acteur | Description |
|--------|-------------|
| Lecteur | Consulté et emprunte des livres |
| Bibliothécaire | Gère les livres et les emprunts |
| Administrateur | Gère les utilisateurs et les rôles |
| Système d'authentification | Vérifie les identifiants (système externe) |

### Cas d'utilisation

| Cas d'utilisation | Description | Acteur(s) |
|-------------------|-------------|-----------|
| Consulter le catalogue | Rechercher et afficher les livres disponibles | Lecteur, Bibliothécaire |
| Emprunter un livre | Effectuer un emprunt de livre | Lecteur |
| Retourner un livre | Rendre un livre emprunté | Lecteur |
| Gérer les livres | Ajouter, modifier, supprimer un livre | Bibliothécaire |
| Gérer les emprunts | Suivre les emprunts en cours et les retours | Bibliothécaire |
| Gérer les utilisateurs | Créer, modifier, supprimer un compte | Administrateur |
| Se connecter | S'authentifier dans l'application | Tous les acteurs humains |
| S'authentifier (système externe) | Vérifier les identifiants via LDAP/Active Directory | Système d'authentification |

### Relations

- **Include** : `Emprunter un livre` `<<include>>` `Vérifier disponibilité` (le système vérifie toujours si le livre est disponible avant d'emprunter)
- **Extend** : `Réserver un livre` `<<extend>>` `Consulter le catalogue` (optionnel, si le livre est indisponible)
- **Généralisation** : `Bibliothécaire` et `Lecteur` spécialisent `Utilisateur authentifié`

---

## 4. Créer ce diagramme dans StarUML

### Étape 1 : Créer le projet

1. Lancez StarUML.
2. Fichier > Nouveau > Projet.
3. Enregistrez le projet sous `bibliotheque.mdj`.

### Étape 2 : Ajouter un diagramme de cas d'utilisation

1. Dans l'Explorateur (à gauche), clic droit sur le projet `bibliotheque`.
2. Choisir **Ajouter > Diagramme**.
3. Sélectionner **Use Case Diagram**.
4. Nommer le diagramme `Cas d'utilisation - Bibliothèque`.

### Étape 3 : Créer les acteurs

1. Dans la barre d'outils (ou palette), sélectionnez l'outil **Actor** (bonhomme).
2. Cliquez dans le diagramme pour placer un acteur.
3. Double-cliquez sur l'acteur pour renommer (ex: `Lecteur`, `Bibliothécaire`, `Administrateur`).
4. Répétez pour tous les acteurs.

### Étape 4 : Créer les cas d'utilisation

1. Sélectionnez l'outil **Use Case** (ellipse).
2. Cliquez dans le diagramme pour placer un cas d'utilisation.
3. Double-cliquez pour renommer (ex: `Emprunter un livre`, `Gérer les livres`).
4. Répétez pour tous les cas d'utilisation.

### Étape 5 : Créer les associations

1. Sélectionnez l'outil **Association** (ligne).
2. Cliquez sur un acteur, puis sur un cas d'utilisation pour créer le lien.
3. Répétez pour toutes les associations acteur ↔ cas d'utilisation.

### Étape 6 : Ajouter Include et Extend

1. Sélectionnez l'outil **Include** ou **Extend** dans la palette.
2. Cliquez sur le cas d'utilisation source, puis sur le cas d'utilisation cible.
3. Le stéréotype `<<include>>` ou `<<extend>>` s'affiche automatiquement sur la ligne.

### Étape 7 : Ajouter le Système (optionnel)

1. Sélectionnez l'outil **Boundary** (rectangle).
2. Dessinez un grand rectangle autour des cas d'utilisation.
3. Double-cliquez et tapez `system : Bibliothèque Numérique`.
4. Faites glisser les acteurs à l'extérieur et les cas d'utilisation à l'intérieur.

### Étape 8 : Exporter le diagramme

1. Fichier > Exporter > Image.
2. Choisissez PNG ou SVG.
3. Enregistrez le fichier.

---

## 5. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour recréer le diagramme de cas d'utilisation de la bibliothèque dans StarUML.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez un système de réservation de salles de réunion avec cas d'utilisation et acteurs de votre choix.

---