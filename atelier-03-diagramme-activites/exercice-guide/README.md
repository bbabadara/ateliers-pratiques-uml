# Exercice guidé — Processus d'emprunt de livre

## Énoncé

Recréez dans StarUML le diagramme d'activités du processus d'emprunt de livre décrit dans le cours.

## Partitions (swimlanes) à créer

| Nom | Contenu |
|-----|---------|
| Lecteur | Actions du lecteur |
| Système | Actions automatiques du système |
| Bibliothécaire | Actions du bibliothécaire (si applicable) |

## Nœuds et actions à créer (dans l'ordre)

| # | Élément | Type | Partition | Nom / Garde |
|---|---------|------|-----------|-------------|
| 1 | Début | Initial Node | Lecteur | - |
| 2 | Sélectionner livre | Activity | Lecteur | "Sélectionner un livre" |
| 3 | Disponible ? | Decision | Système | - |
| 4 | Livre indisponible | Activity | Système | "Afficher indisponible" |
| 5 | Fin (indisponible) | Final Node | Système | - |
| 6 | Vérifier limite | Activity | Système | "Vérifier nb emprunts < 3" |
| 7 | Limite atteinte ? | Decision | Système | - |
| 8 | Limite atteinte | Activity | Système | "Afficher limite atteinte" |
| 9 | Fin (limite) | Final Node | Système | - |
| 10 | Mise à jour livre | Activity | Système | "Marquer livre indisponible" |
| 11 | Créer emprunt | Activity | Système | "Créer enregistrement emprunt" |
| 12 | Fork | Fork Node | Système | - |
| 13 | Join | Join Node | Système | - |
| 14 | Confirmer | Activity | Lecteur | "Afficher confirmation" |
| 15 | Fin | Final Node | Lecteur | - |

## Flux de contrôle (flèches)

- Début → Sélectionner livre
- Sélectionner livre → Disponible ?
- Disponible ? --[non]→ Livre indisponible → Fin (indisponible)
- Disponible ? --[oui]→ Vérifier limite
- Vérifier limite → Limite atteinte ?
- Limite atteinte ? --[oui]→ Limite atteinte → Fin (limite)
- Limite atteinte ? --[non]→ Fork
- Fork → Mise à jour livre
- Fork → Créer emprunt
- Mise à jour livre → Join
- Créer emprunt → Join
- Join → Confirmer
- Confirmer → Fin

## Étapes dans StarUML

1. Fichier > Nouveau > Projet → `emprunt_activite.mdj`
2. Ajouter un diagramme Activity Diagram
3. Créer les 3 partitions (Lecteur, Système, Bibliothécaire)
4. Créer tous les nœuds et actions
5. Relier avec des Control Flow
6. Ajouter les gardes `[oui]` et `[non]` sur les décisions
7. Ajouter Fork et Join pour le parallélisme
8. Organiser et exporter en image

## Livrable attendu

Fichier `emprunt_activite.mdj` avec le diagramme d'activités complet.

---