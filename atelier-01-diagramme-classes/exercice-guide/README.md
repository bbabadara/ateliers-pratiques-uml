# Exercice guidé — Classes de la bibliothèque

## Énoncé

Recréez dans StarUML le diagramme de classes de la bibliothèque numérique décrit dans le cours.

## Classes à créer

| Classe | Attributs (visibilité : type) | Opérations (visibilité) |
|--------|-------------------------------|--------------------------|
| `Utilisateur` | - id : Integer<br>- nom : String<br>- email : String<br>- motDePasse : String | + seConnecter() : Boolean<br>+ getNom() : String<br>+ getEmail() : String |
| `Lecteur` | - maxEmprunts : Integer = 3 | + emprunterLivre(livre : Livre) : Boolean<br>+ retournerLivre(livre : Livre) : Boolean |
| `Bibliothecaire` | - matricule : String | + ajouterLivre(livre : Livre)<br>+ modifierLivre(livre : Livre)<br>+ supprimerLivre(isbn : String) |
| `Administrateur` | - niveauAcces : String | + gererUtilisateurs()<br>+ consulterStatistiques() |
| `Livre` | - isbn : String<br>- titre : String<br>- auteur : String<br>- datePublication : Date<br>- quantite : Integer<br>- disponible : Boolean | + estDisponible() : Boolean<br>+ reserver()<br>+ getTitre() : String |
| `Categorie` | - libelle : String<br>- description : String | + getLivres() : List<Livre> |
| `Emprunt` | - id : Integer<br>- dateEmprunt : Date<br>- dateRetourPrevue : Date<br>- dateRetourEffective : Date<br>- statut : String | + prolonger(jours : Integer)<br>+ estEnRetard() : Boolean |

## Relations à créer

| Relation | Type | Multiplicité source | Multiplicité cible |
|----------|------|---------------------|-------------------|
| Utilisateur → Lecteur | Généralisation | - | - |
| Utilisateur → Bibliothécaire | Généralisation | - | - |
| Utilisateur → Administrateur | Généralisation | - | - |
| Lecteur → Livre | Association | 1 | 0..* |
| Lecteur → Emprunt | Association | 1 | 0..* |
| Livre → Emprunt | Association | 1 | 0..* |
| Categorie → Livre | Agrégation | 1 | 0..* |
| Bibliothecaire → Livre | Association | 1 | 0..* |

## Étapes dans StarUML

1. Fichier > Nouveau > Projet → `bibliotheque_classes.mdj`
2. Ajouter un diagramme Class Diagram
3. Créer les 7 classes avec attributs et opérations (utiliser les onglets Attributs et Opérations dans l'inspecteur)
4. Créer les relations avec les outils Association, Generalization, Aggregation
5. Définir les multiplicités sur chaque extrémité de ligne
6. Organiser et exporter en image

## Livrable attendu

Fichier `bibliotheque_classes.mdj` avec le diagramme de classes complet.

---