# Atelier 01 — Diagramme de classes UML (StarUML)

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but d'un diagramme de classes UML ;
2. Modéliser des classes avec attributs, opérations et visibilités ;
3. Modéliser les relations entre classes : association, agrégation, composition, généralisation, dépendance, réalisation ;
4. Créer un diagramme de classes dans **StarUML** ;
5. Exporter le diagramme en image depuis StarUML.

---

## 1. Qu'est-ce qu'un diagramme de classes ?

Le diagramme de classes décrit la **structure statique** d'un système : les classes, leurs attributs, leurs méthodes, et les relations entre elles. C'est le diagramme UML le plus proche du code objet (Java, Python, PHP, C++).

---

## 2. Syntaxe d'une classe UML dans StarUML

Une classe se présente sous forme de rectangle divisé en trois compartiments :

```
┌─────────────────┐
│     Livre       │
├─────────────────┐
│ - id : Integer  │
│ - titre : String│
│ - auteur : String│
│ - quantite : int│
├─────────────────┐
│ + emprunter()   │
│ + retourner()   │
│ + getTitre() : String│
└─────────────────┘
```

### Compartiments

| Compartiment | Contenu | Exemple |
|--------------|---------|---------|
| Supérieur | Nom de la classe | `Livre` |
| Moyen | Attributs | `- id : Integer` |
| Inférieur | Opérations (méthodes) | `+ emprunter()` |

### Visibilités UML

| Symbole UML | Signification | Équivalent Java/Python/PHP |
|-------------|---------------|----------------------------|
| `+` | Public | `public` |
| `-` | Private | `private` / `_attribut` |
| `#` | Protected | `protected` |
| `~` | Package | (default en Java) |

### Stéréotypes fréquents

| Stéréotype | Signification |
|------------|---------------|
| `<<interface>>` | Classe abstraite pure (contrat) |
| `<<abstract>>` | Classe abstraite |
| `<<enum>>` | Énumération |
| `<<datatype>>` | Type de données simple |

---

## 3. Relations entre classes (StarUML)

| Relation | Symbole StarUML | Signification | Exemple |
|----------|-----------------|---------------|---------|
| **Association** | Ligne simple | Un lien structurel entre deux classes | `Utilisateur` emprunte `Livre` |
| **Agrégation** | Ligne avec losange vide | Relation "tout-partie" faible (la partie peut exister seule) | `Bibliothèque` contient `Livre` |
| **Composition** | Ligne avec losange plein | Relation "tout-partie" forte (la partie ne peut pas exister sans le tout) | `Commande` contient `LigneCommande` |
| **Généralisation** | Flèche avec triangle vide | Héritage (est-un) | `Bibliothecaire` est-un `Utilisateur` |
| **Dépendance** | Ligne pointillée avec flèche ouverte | Une classe utilise temporairement une autre | `Emprunt` dépend de `Date` |
| **Réalisation** | Flèche pointillée avec triangle vide | Une classe implémente une interface | `CarteBancaire` implémente `Paiement` |
| **Multiplicité** | Nombres aux extrémités de ligne | Nombre d'instances liées | `1..*`, `0..1`, `*` |

---

## 4. Exemple : Bibliothèque numérique

### Classes

| Classe | Attributs | Opérations |
|--------|-----------|------------|
| `Utilisateur` | - id : Integer<br>- nom : String<br>- email : String | + seConnecter()<br>+ getNom() : String |
| `Lecteur` | - maxEmprunts : Integer | + emprunterLivre()<br>+ retournerLivre() |
| `Bibliothecaire` | - matricule : String | + ajouterLivre()<br>+ supprimerLivre() |
| `Administrateur` | - niveauAcces : String | + gererUtilisateurs() |
| `Livre` | - isbn : String<br>- titre : String<br>- auteur : String<br>- quantite : Integer | + estDisponible() : Boolean<br>+ reserver() |
| `Categorie` | - libelle : String<br>- description : String | + getLivres() : List<Livre> |
| `Emprunt` | - dateEmprunt : Date<br>- dateRetourPrevue : Date<br>- statut : String | + prolonger()<br>+ estEnRetard() : Boolean |

### Relations

- `Utilisateur` <|-- `Lecteur` (Généralisation)
- `Utilisateur` <|-- `Bibliothecaire` (Généralisation)
- `Utilisateur` <|-- `Administrateur` (Généralisation)
- `Lecteur` *--* `Livre` (Association, emprunt multiple)
- `Bibliothecaire` 1--* `Livre` (Association, gère plusieurs livres)
- `Categorie` 1--* `Livre` (Agrégation, une catégorie contient plusieurs livres)
- `Livre` *--* `Emprunt` (Association, un livre peut avoir plusieurs emprunts dans son historique)

---

## 5. Créer ce diagramme dans StarUML

### Étape 1 : Créer le projet

1. Lancez StarUML.
2. Fichier > Nouveau > Projet.
3. Enregistrez sous `bibliotheque_classes.mdj`.

### Étape 2 : Ajouter un diagramme de classes

1. Clic droit sur le projet > Ajouter > Diagramme.
2. Sélectionnez **Class Diagram**.
3. Nommez-le `Classes - Bibliothèque`.

### Étape 3 : Créer les classes

1. Sélectionnez l'outil **Class** dans la palette.
2. Cliquez dans le diagramme pour placer une classe.
3. Double-cliquez sur la classe pour ouvrir l'éditeur.
4. Dans l'onglet **Attributs**, ajoutez chaque attribut (nom, type, visibilité).
5. Dans l'onglet **Opérations**, ajoutez chaque méthode (nom, type de retour, visibilité, paramètres).
6. Répétez pour toutes les classes.

### Étape 4 : Créer les relations

1. Sélectionnez l'outil approprié (Association, Generalization, Aggregation, etc.).
2. Cliquez sur la classe source, puis sur la classe cible.
3. Pour la multiplicité, double-cliquez sur l'extrémité de la ligne et saisissez `1`, `*`, `0..1`, etc.

### Étape 5 : Organiser le diagramme

1. Faites glisser les classes pour les disposer logiquement.
2. Utilisez l'outil **Note** pour ajouter des commentaires.
3. Alignez les classes (menu Disposer > Aligner).

### Étape 6 : Exporter

1. Fichier > Exporter > Image.
2. Choisissez PNG ou SVG.

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour recréer le diagramme de classes de la bibliothèque dans StarUML.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez un système de gestion de commande e-commerce avec classes et relations.

---