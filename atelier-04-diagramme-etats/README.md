# Atelier 04 — Diagramme d'états-transitions UML (StarUML)

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but d'un diagramme d'états-transitions UML (State Machine) ;
2. Identifier les **états**, les **transitions**, les **événements** et les **gardes** ;
3. Modéliser le cycle de vie d'un objet ;
4. Utiliser des états composés (hiérarchiques) si nécessaire ;
5. Créer un diagramme d'états-transitions dans **StarUML** ;
6. Exporter le diagramme en image.

---

## 1. Qu'est-ce qu'un diagramme d'états-transitions ?

Le diagramme d'états-transitions modélise **le cycle de vie d'un objet** : les différents états dans lesquels l'objet peut se trouver, et les événements qui provoquent le passage d'un état à un autre.

Il est particulièrement utile pour modéliser des objets ayant un cycle de vie complexe (commande, emprunt, réservation, utilisateur connecté/déconnecté, etc.).

---

## 2. Éléments UML

| Élément | Symbole StarUML | Signification |
|---------|-----------------|---------------|
| **État** | 🟦 rectangle arrondi | Situation durant laquelle l'objet attend un événement |
| **État initial** | 🟢 petit cercle rempli | État de départ de l'objet |
| **État final** | 🔴 cercle avec cercle autour | État terminal de l'objet |
| **Transition** | 🔗 flèche | Passage d'un état à un autre |
| **Événement (déclencheur)** | texte au-dessus de la flèche | Événement qui déclenche la transition |
| **Garde** | texte entre crochets `[ ]` | Condition qui doit être vraie pour que la transition ait lieu |
| **Action** | texte après `/` | Action exécutée lors de la transition |
| **État composite** | 🟦 rectangle contenant d'autres états | État qui contient des sous-états |
| **Historique superficiel** | 🔄 cercle avec H | Retour à l'état sous-actif précédent |
| **Historique profond** | 🔄 cercle avec H* | Restauration complète de la configuration précédente |

### Syntaxe d'une transition

```
[garde] / action
```

Ou plus simplement :

```
événement [garde] / action
```

Exemple : `validerPaiement [montant > 0] / envoyerConfirmation`

---

## 3. Exemple : Cycle de vie d'un emprunt de livre

### États d'un emprunt

| État | Description |
|------|-------------|
| `Créé` | L'emprunt vient d'être initialisé |
| `En cours` | Le livre est emprunté et en possession du lecteur |
| `En retard` | La date de retour prévue est dépassée |
| `Retourné` | Le livre a été rendu |
| `Perdu` | Le livre est déclaré perdu |

### Transitions

| De | Vers | Événement | Garde | Action |
|----|------|-----------|-------|--------|
| `Créé` | `En cours` | `validerEmprunt` | `livreDisponible` | `enregistrerDateEmprunt()` |
| `En cours` | `En retard` | `dateDepassee` | `dateRetourPrevue < aujourd'hui` | `notifierRetard()` |
| `En cours` | `Retourné` | `rendreLivre` | - | `enregistrerDateRetour()` |
| `En retard` | `Retourné` | `rendreLivre` | - | `calculerPenalite()` |
| `En retard` | `Perdu` | `signalerPerte` | - | `facturerRemplacement()` |
| `Retourné` | `Perdu` | `signalerPerte` | - | `facturerRemplacement()` |

### Représentation visuelle

```
[*] --> Créé
Créé --> En cours : validerEmprunt [livreDisponible] / enregistrerDateEmprunt()
En cours --> En retard : dateDepassee [dateRetourPrevue < maintenant] / notifierRetard()
En cours --> Retourné : rendreLivre / enregistrerDateRetour()
En retard --> Retourné : rendreLivre / calculerPenalite()
En retard --> Perdu : signalerPerte / facturerRemplacement()
Retourné --> Perdu : signalerPerte / facturerRemplacement()
```

---

## 4. Créer ce diagramme dans StarUML

### Étape 1 : Créer le projet

1. Lancez StarUML.
2. Fichier > Nouveau > Projet.
3. Enregistrez sous `bibliotheque_etats.mdj`.

### Étape 2 : Ajouter un diagramme d'états-transitions

1. Clic droit sur le projet > Ajouter > Diagramme.
2. Sélectionnez **State Machine Diagram**.
3. Nommez-le `Cycle de vie Emprunt`.

### Étape 3 : Créer les états

1. Sélectionnez l'outil **State** dans la palette.
2. Cliquez dans le diagramme pour placer un état.
3. Double-cliquez pour renommer (`Créé`, `En cours`, `En retard`, `Retourné`, `Perdu`).
4. Pour un état initial, utilisez l'outil **Initial State** (petit cercle).
5. Pour un état final, utilisez l'outil **Final State** (cercle avec cercle).

### Étape 4 : Créer les transitions

1. Sélectionnez l'outil **Transition** dans la palette.
2. Cliquez sur l'état source, puis sur l'état cible.
3. Double-cliquez sur la transition pour éditer :
   - **Trigger** (événement) : ex: `validerEmprunt`
   - **Guard** (garde) : ex: `[livreDisponible]`
   - **Effect** (action) : ex: `enregistrerDateEmprunt()`

### Étape 5 : Créer des états composés (optionnel)

1. Créez un grand état avec l'outil **Composite State**.
2. Glissez des états à l'intérieur pour créer une hiérarchie.
3. Utile pour modéliser des états complexes avec sous-états (ex: `En cours` contenant `Normal` et `Prolongé`).

### Étape 6 : Exporter

1. Fichier > Exporter > Image.
2. Choisissez PNG ou SVG.

---

## 5. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour recréer le cycle de vie d'un emprunt dans StarUML.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez le cycle de vie d'une commande e-commerce (créée, payée, expédiée, livrée, annulée, remboursée).

---