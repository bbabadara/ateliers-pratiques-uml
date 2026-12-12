# Exercice libre — Cycle de vie d'une commande e-commerce

## Énoncé

Concevez, sans squelette fourni, un diagramme d'états-transitions UML pour le **cycle de vie d'une commande** sur un site e-commerce.

## États suggérés

- `Créée` : commande passée par le client
- `En attente de paiement` : paiement en cours
- `Payée` : paiement confirmé
- `En préparation` : commande en cours de préparation dans l'entrepôt
- `Expédiée` : commande remise au transporteur
- `Livrée` : commande reçue par le client
- `Annulée` : commande annulée (avant expédition)
- `Remboursée` : commande annulée et remboursée (après paiement)

## Transitions suggérées

| De | Vers | Événement |
|----|------|-----------|
| Créée | En attente de paiement | validerPaiement |
| En attente de paiement | Payée | paiementReçu |
| En attente de paiement | Annulée | paiementEchoue |
| Payée | En préparation | preparerCommande |
| En préparation | Expédiée | expédier |
| Expédiée | Livrée | confirmerLivraison |
| Payée | Annulée | demanderAnnulation |
| En préparation | Annulée | demanderAnnulation |

## Contraintes

- Aucun fichier n'est fourni : créez un nouveau projet StarUML (`.mdj`).
- Utilisez des gardes pour certaines transitions (ex: `stockDisponible`).
- Ajoutez des actions sur au moins 3 transitions.
- Identifiez clairement l'état initial et les états finals.
- Exportez le diagramme en image depuis StarUML.

## Livrable attendu

- Un fichier `.mdj` StarUML
- Une image exportée du diagramme (PNG ou SVG)

Bonne chance !