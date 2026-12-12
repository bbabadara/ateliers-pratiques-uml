# Exercice guidé — Cas d'utilisation de la bibliothèque

## Énoncé

Recréez dans StarUML le diagramme de cas d'utilisation de la bibliothèque numérique décrit dans le cours.

## Acteurs à créer

| Nom | Type | Description |
|-----|------|-------------|
| Lecteur | Actor | Personne qui emprunte et consulte des livres |
| Bibliothécaire | Actor | Personne qui gère les livres et les emprunts |
| Administrateur | Actor | Personne qui gère les utilisateurs et les rôles |
| Système d'authentification | Actor | Système externe qui vérifie les identifiants |

## Cas d'utilisation à créer

| Nom | Description |
|-----|-------------|
| Se connecter | S'authentifier dans l'application |
| Consulter le catalogue | Rechercher et afficher les livres |
| Emprunter un livre | Effectuer un emprunt |
| Retourner un livre | Rendre un livre emprunté |
| Gérer les livres | Ajouter, modifier, supprimer un livre |
| Gérer les emprunts | Suivre les emprunts et les retours |
| Gérer les utilisateurs | Créer, modifier, supprimer un compte |

## Associations à créer

Créez une association (ligne simple) entre chaque acteur et les cas d'utilisation qu'il peut exécuter :

- **Lecteur** → Se connecter, Consulter le catalogue, Emprunter un livre, Retourner un livre
- **Bibliothécaire** → Se connecter, Consulter le catalogue, Gérer les livres, Gérer les emprunts
- **Administrateur** → Se connecter, Gérer les utilisateurs
- **Système d'authentification** → Se connecter (relation avec le système)

## Relations avancées à ajouter

1. **Include** : `Emprunter un livre` `<<include>>` `Vérifier disponibilité`  
   (Créez d'abord le cas d'utilisation `Vérifier disponibilité`, puis la relation Include)
2. **Extend** : `Réserver un livre` `<<extend>>` `Consulter le catalogue`  
   (Créez d'abord le cas d'utilisation `Réserver un livre`)
3. **Généralisation** : `Lecteur` et `Bibliothécaire` spécialisent un acteur abstrait `Utilisateur`

## Livrable attendu

Un fichier StarUML `bibliotheque.mdj` contenant :
- Un diagramme de cas d'utilisation nommé `Cas d'utilisation - Bibliothèque`
- Les 4 acteurs
- Les 7 cas d'utilisation (+ `Vérifier disponibilité` et `Réserver un livre`)
- Toutes les associations, Include, Extend et Généralisation

## Étapes dans StarUML

1. Fichier > Nouveau > Projet → enregistrer `bibliotheque.mdj`
2. Clic droit sur le projet > Ajouter > Diagramme > Use Case Diagram
3. Utiliser les outils Actor, Use Case, Association, Include, Extend, Generalization
4. Double-clic sur chaque élément pour le renommer
5. Fichier > Exporter > Image pour exporter le diagramme en PNG

---