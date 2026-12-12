# Exercice libre — Processus de commande en ligne

## Énoncé

Concevez, sans squelette fourni, un diagramme d'activités UML pour un **processus de commande en ligne** sur un site e-commerce.

## Scénario suggéré

1. Le client ajoute des articles au panier.
2. Le client valide la commande.
3. Le système vérifie que le client est connecté (sinon : redirection vers login).
4. Le système vérifie le stock de chaque article.
5. Si article indisponible : notification au client et fin.
6. Sinon : calcul du total, proposition des modes de livraison.
7. Choix du mode de livraison par le client.
8. Saisie des informations de paiement.
9. Appel au service de paiement.
10. Si paiement refusé : message d'erreur, retour à l'étape 8.
11. Si paiement accepté : création de la commande, envoi d'email de confirmation, mise à jour du stock.
12. Fin.

## Contraintes

- Aucun fichier n'est fourni : créez un nouveau projet StarUML (`.mdj`).
- Utilisez des partitions (swimlanes) pour séparer Client, Système, Service de paiement.
- Incluez au moins une décision, un fork/join (parallélisme optionnel), et un nœud initial et final.
- Exportez le diagramme en image depuis StarUML.

## Livrable attendu

- Un fichier `.mdj` StarUML
- Une image exportée du diagramme (PNG ou SVG)

Bonne chance !