# Exercice guidé — Cycle de vie d'un emprunt

## Énoncé

Recréez dans StarUML le diagramme d'états-transitions du cycle de vie d'un emprunt de livre décrit dans le cours.

## États à créer

| Nom | Type | Description |
|-----|------|-------------|
| Créé | État | Emprunt initialisé |
| En cours | État | Livre en possession du lecteur |
| En retard | État | Date de retour dépassée |
| Retourné | État final | Livre rendu |
| Perdu | État final | Livre déclaré perdu |

## Transitions à créer

| Source | Cible | Événement | Garde | Action |
|--------|-------|-----------|-------|--------|
| Créé | En cours | validerEmprunt | livreDisponible | enregistrerDateEmprunt() |
| En cours | En retard | dateDepassee | dateRetourPrevue < aujourd'hui | notifierRetard() |
| En cours | Retourné | rendreLivre | - | enregistrerDateRetour() |
| En retard | Retourné | rendreLivre | - | calculerPenalite() |
| En retard | Perdu | signalerPerte | - | facturerRemplacement() |
| Retourné | Perdu | signalerPerte | - | facturerRemplacement() |

## État initial

- Créer un État initial pointant vers `Créé`.

## États finals

- `Retourné` et `Perdu` sont des états finals.

## Étapes dans StarUML

1. Fichier > Nouveau > Projet → `emprunt_etat.mdj`
2. Ajouter un diagramme State Machine Diagram
3. Créer l'état initial et les 5 états
4. Créer les 6 transitions avec événements, gardes et actions
5. Marquer `Retourné` et `Perdu` comme états finals
6. Organiser et exporter en image

## Livrable attendu

Fichier `emprunt_etat.mdj` avec le diagramme d'états-transitions complet.

---