# Exercice libre — Système de réservation de voyage

## Énoncé

Concevez, sans squelette fourni, un diagramme de composants UML pour un **système de réservation de voyage** (vols, hôtels, locations de voitures, paiement).

## Composants suggérés

- `InterfaceClient` (site web / application mobile)
- `ServiceVol`
- `ServiceHotel`
- `ServiceLocationVoiture`
- `ServicePaiement` (interface avec passerelle bancaire externe)
- `ServiceNotification` (emails, SMS)
- `RepositoryReservation`
- `BaseDonnees`
- `PasserellePaiementExterne` (système tiers)

## Contraintes

- Aucun fichier n'est fourni : créez un nouveau projet StarUML (`.mdj`).
- Utilisez au moins 6 composants.
- Chaque composant doit avoir au moins une interface fournie ou requise.
- Incluez des dépendances entre composants.
- Utilisez des ports sur au moins 2 composants.
- Exportez le diagramme en image depuis StarUML.

## Livrable attendu

- Un fichier `.mdj` StarUML
- Une image exportée du diagramme (PNG ou SVG)

Bonne chance !