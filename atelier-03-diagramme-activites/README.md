# Atelier 03 — Diagramme d'activités UML (StarUML)

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but d'un diagramme d'activités UML ;
2. Modéliser un flux de travail (workflow) ou un algorithme ;
3. Utiliser les nœuds d'action, les décisions, les nœuds de début et de fin ;
4. Utiliser les partitions (swimlanes) pour séparer les responsabilités par acteur ;
5. Créer un diagramme d'activités dans **StarUML** ;
6. Exporter le diagramme en image.

---

## 1. Qu'est-ce qu'un diagramme d'activités ?

Le diagramme d'activités est un diagramme de comportement qui modélise **le déroulement d'un processus**, d'une opération métier ou d'un algorithme. Il montre la séquence d'activités, les décisions, les bifurcations et les synchronisations.

C'est l'équivalent UML d'un organigramme (flowchart), mais avec des sémantiques orientées objet.

---

## 2. Éléments UML

| Élément | Symbole StarUML | Signification |
|---------|-----------------|---------------|
| **Nœud initial** | 🟢 cercle rempli | Début du processus |
| **Nœud final** | 🔴 cercle avec cercle autour | Fin du processus |
| **Nœud final de flux** | ⭕ cercle avec point central | Fin d'un flux particulier (le processus peut continuer ailleurs) |
| **Action** | 🟦 rectangle arrondi | Une étape du processus |
| **Décision** | 🔶 losange | Point de branchement conditionnel (oui/non) |
| **Fusion** | 🔶 losange | Réunion de plusieurs flux alternatifs |
| **Fork** | 🟦 barre épaisse | Division d'un flux en plusieurs flux parallèles |
| **Join** | 🟦 barre épaisse | Synchronisation de plusieurs flux parallèles |
| **Partition (swimlane)** | 📋 rectangle avec étiquette | Groupe d'actions réalisé par un même acteur ou composant |
| **Objet** | 📄 rectangle avec stéréotype `<<objet>>` | Donnée manipulée par une action |
| **Boucle** | ⭕ symbole autour d'une action | Répétition d'une action |

---

## 3. Exemple : Processus d'emprunt de livre

### Parties prenantes (partitions)

| Partition | Rôle |
|-----------|------|
| Lecteur | Initie l'emprunt |
| Bibliothécaire | Valide ou traite l'emprunt |
| Système | Vérifie disponibilité et enregistre |

### Flux d'activités

1. **Début** : Le lecteur souhaite emprunter un livre
2. **Action** : Le lecteur sélectionne un livre
3. **Décision** : Le livre est-il disponible ?
   - **Non** → Action : Afficher message "Indisponible" → Fin
   - **Oui** → Continuer
4. **Action** : Le système vérifie si le lecteur a moins de 3 emprunts en cours
5. **Décision** : Limite d'emprunts atteinte ?
   - **Oui** → Action : Afficher message "Limite atteinte" → Fin
   - **Non** → Continuer
6. **Fork** : Deux actions parallèles :
   - Action : Mettre à jour le statut du livre (indisponible)
   - Action : Créer l'enregistrement d'emprunt
7. **Join** : Synchronisation des deux flux parallèles
8. **Action** : Confirmer l'emprunt au lecteur
9. **Fin**

---

## 4. Créer ce diagramme dans StarUML

### Étape 1 : Créer le projet

1. Lancez StarUML.
2. Fichier > Nouveau > Projet.
3. Enregistrez sous `bibliotheque_activites.mdj`.

### Étape 2 : Ajouter un diagramme d'activités

1. Clic droit sur le projet > Ajouter > Diagramme.
2. Sélectionnez **Activity Diagram**.
3. Nommez-le `Processus Emprunt`.

### Étape 3 : Créer les partitions (swimlanes)

1. Sélectionnez l'outil **Partition** dans la palette.
2. Dessinez des rectangles horizontaux ou verticaux.
3. Double-cliquez pour nommer chaque partition (`Lecteur`, `Bibliothécaire`, `Système`).
4. Faites glisser les actions dans la partition appropriée.

### Étape 4 : Créer les nœuds

1. Sélectionnez l'outil **Initial Node** pour le début.
2. Sélectionnez l'outil **Activity** (rectangle arrondi) pour chaque action.
3. Sélectionnez l'outil **Decision** pour les points de branchement.
4. Sélectionnez l'outil **Final Node** pour la fin.
5. Sélectionnez l'outil **Fork Node** et **Join Node** pour les flux parallèles.

### Étape 5 : Relier les nœuds

1. Sélectionnez l'outil **Control Flow** (flèche).
2. Cliquez sur le nœud source, puis sur le nœud cible.
3. Pour les décisions, ajoutez des gardes sur les flux sortants (`[oui]`, `[non]`).
4. Double-cliquez sur une flèche pour ajouter une condition de garde.

### Étape 6 : Ajouter des objets (optionnel)

1. Sélectionnez l'outil **Object Node**.
2. Placez les objets entre les actions pour montrer les données transmises.

### Étape 7 : Exporter

1. Fichier > Exporter > Image.
2. Choisissez PNG ou SVG.

---

## 5. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour recréer le processus d'emprunt de livre dans StarUML.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez un processus de commande en ligne (panier, paiement, expédition).

---