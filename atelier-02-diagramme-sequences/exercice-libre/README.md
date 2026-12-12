# Exercice libre — Séquence d'achat en ligne

## Énoncé

Concevez, sans squelette fourni, un diagramme de séquences UML pour un **processus d'achat en ligne** sur un site e-commerce.

## Scénario suggéré

1. Le client ajoute un article à son panier.
2. Le client valide sa commande.
3. Le système vérifie le stock.
4. Le système calcule le total (avec frais de port).
5. Le client saisit ses informations de paiement.
6. Le système contacte le service de paiement externe.
7. Le paiement est confirmé ou refusé.
8. Si confirmé : commande enregistrée, email de confirmation envoyé, stock mis à jour.
9. Si refusé : message d'erreur affiché au client.

## Contraintes

- Aucun fichier n'est fourni : créez un nouveau projet StarUML (`.mdj`).
- Utilisez au moins 5 objets (lignes de vie).
- Incluez au moins un message asynchrone et un message de retour.
- Utilisez au moins un fragment `alt` (succès / échec du paiement).
- Exportez le diagramme en image depuis StarUML.

## Livrable attendu

- Un fichier `.mdj` StarUML
- Une image exportée du diagramme (PNG ou SVG)

Bonne chance !