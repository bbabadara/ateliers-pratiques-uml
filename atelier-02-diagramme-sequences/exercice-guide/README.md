# Exercice guidé — Séquence d'emprunt de livre

## Énoncé

Recréez dans StarUML le diagramme de séquences pour l'emprunt d'un livre par un lecteur.

## Objets à créer (lignes de vie)

| Nom de l'instance | Classe |
|-------------------|--------|
| `lecteur` | `Lecteur` |
| `ui` | `InterfaceUtilisateur` |
| `service` | `ServiceEmprunt` |
| `livre` | `Livre` |
| `repo` | `LivreRepository` |

## Messages à créer (dans l'ordre)

| # | Expéditeur | Destinataire | Type | Nom du message |
|---|------------|--------------|------|----------------|
| 1 | `lecteur` | `ui` | Synchrone | `demanderEmprunt(isbn)` |
| 2 | `ui` | `service` | Synchrone | `verifierEmprunt(lecteur, isbn)` |
| 3 | `service` | `repo` | Synchrone | `chercherLivreParIsbn(isbn)` |
| 4 | `repo` | `service` | Retour | `retournerLivre(livre)` |
| 5 | `service` | `livre` | Synchrone | `verifierDisponibilite()` |
| 6 | `livre` | `service` | Retour | `estDisponible(bool)` |
| 7 | `service` | `ui` | Synchrone | `confirmerEmprunt()` |
| 8 | `ui` | `lecteur` | Synchrone | `afficherConfirmation()` |

## Fragments combinés à ajouter

### Fragment `alt` (condition : livre disponible ET lecteur a moins de 3 emprunts)

Dans ce fragment :
- Messages 5, 6, 7, 8 (chemin succès)

### Fragment `alt` (else : livre indisponible ou trop d'emprunts)

Dans ce fragment :
- `service` → `ui` : `refuserEmprunt(motif)`
- `ui` → `lecteur` : `afficherErreur(motif)`

## Étapes dans StarUML

1. Fichier > Nouveau > Projet → `emprunt_sequence.mdj`
2. Ajouter un diagramme Sequence Diagram
3. Créer les 5 lignes de vie avec leurs classes
4. Créer les messages dans l'ordre chronologique
5. Ajouter les activations sur les lignes de vie destinataires
6. Ajouter les fragments `alt` avec leurs conditions
7. Organiser et exporter en image

## Livrable attendu

Fichier `emprunt_sequence.mdj` avec le diagramme de séquences complet.

---