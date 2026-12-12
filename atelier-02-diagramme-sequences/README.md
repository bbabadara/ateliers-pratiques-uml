# Atelier 02 — Diagramme de séquences UML (StarUML)

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but d'un diagramme de séquences UML ;
2. Identifier les **lignes de vie**, les **messages** et les **interactions temporelles** ;
3. Modéliser des appels synchrone et asynchrone ;
4. Utiliser les fragments combinés (`alt`, `opt`, `loop`) ;
5. Créer un diagramme de séquences dans **StarUML** ;
6. Exporter le diagramme en image.

---

## 1. Qu'est-ce qu'un diagramme de séquences ?

Le diagramme de séquences décrit **comment les objets interagissent dans le temps** pour accomplir une fonctionnalité précise. Il montre l'ordre chronologique des messages échangés entre objets.

Contrairement au diagramme de classes (structure statique), le diagramme de séquences est **dynamique** : il modélise le comportement sur une période donnée.

---

## 2. Éléments UML

| Élément | Symbole StarUML | Signification |
|---------|-----------------|---------------|
| **Acteur** | 👤 bonhomme | Utilisateur externe qui initie l'interaction |
| **Objet / Ligne de vie** | 📦 rectangle avec ligne verticale pointillée | Instance d'une classe participant à l'interaction |
| **Activation** | 🟦 rectangle étroit sur la ligne de vie | Période durant laquelle un objet exécute une opération |
| **Message synchrone** | 🔗 flèche pleine avec tête pleine | Appel bloquant (l'expéditeur attend une réponse) |
| **Message asynchrone** | 🔗 flèche ligne avec tête ouverte | Appel non bloquant (pas d'attente de réponse) |
| **Message de retour** | 🔗 flèche pointillée avec tête ouverte | Retour d'un appel synchrone |
| **Création d'objet** | 🔗 flèche avec stéréotype `<<create>>` | Instanciation d'un nouvel objet |
| **Destruction d'objet** | 🔗 flèche avec croix `<<destroy>>` | Suppression d'un objet |
| **Fragment alt** | 🟦 rectangle avec opérande `alt` | Alternative conditionnelle (si / sinon) |
| **Fragment opt** | 🟦 rectangle avec opérande `opt` | Optionnel (si condition vraie) |
| **Fragment loop** | 🟦 rectangle avec opérande `loop` | Boucle répétitive |
| **Fragment ref** | 🟦 rectangle avec opérande `ref` | Référence à un autre diagramme de séquences |

---

## 3. Exemple : Emprunt d'un livre

### Scénario

Un lecteur veut emprunter un livre. Le système vérifie si le livre est disponible, si le lecteur n'a pas déjà 3 emprunts, puis enregistre l'emprunt.

### Objets participants

| Objet | Classe |
|-------|--------|
| `lecteur` | `Lecteur` |
| `interface` | `InterfaceBibliotheque` |
| `serviceEmprunt` | `EmpruntService` |
| `livre` | `Livre` |
| `repository` | `LivreRepository` |

### Séquence des messages

1. `lecteur` → `interface` : `demanderEmprunt(isbn)`
2. `interface` → `serviceEmprunt` : `verifierEmpruntPossible(lecteur, isbn)`
3. `serviceEmprunt` → `repository` : `trouverLivre(isbn)` [message synchrone]
4. `repository` → `serviceEmprunt` : `retournerLivre(livre)` [retour]
5. `alt` (livre disponible ET lecteur < 3 emprunts) :
   - `serviceEmprunt` → `livre` : `emprunter()`
   - `serviceEmprunt` → `interface` : `empruntConfirme()`
   - `interface` → `lecteur` : `afficherConfirmation()`
6. `else` (livre indisponible ou trop d'emprunts) :
   - `serviceEmprunt` → `interface` : `empruntRefuse(motif)`
   - `interface` → `lecteur` : `afficherErreur(motif)`

---

## 4. Créer ce diagramme dans StarUML

### Étape 1 : Créer le projet

1. Lancez StarUML.
2. Fichier > Nouveau > Projet.
3. Enregistrez sous `bibliotheque_sequences.mdj`.

### Étape 2 : Ajouter un diagramme de séquences

1. Clic droit sur le projet > Ajouter > Diagramme.
2. Sélectionnez **Sequence Diagram**.
3. Nommez-le `Emprunt Livre`.

### Étape 3 : Créer les lignes de vie

1. Sélectionnez l'outil **Lifeline** dans la palette.
2. Cliquez dans le diagramme pour créer chaque ligne de vie.
3. Double-cliquez sur chaque ligne de vie pour la renommer (`lecteur : Lecteur`, `service : EmpruntService`, etc.).
4. Pour associer une ligne de vie à une classe existante, utilisez l'inspecteur et choisissez la classe dans le projet.

### Étape 4 : Créer les messages

1. Sélectionnez l'outil **Message** (flèche pleine).
2. Cliquez sur la ligne de vie de l'expéditeur, puis sur celle du destinataire.
3. Double-cliquez sur le message pour renommer (ex: `demanderEmprunt(isbn)`).
4. Pour un message asynchrone, utilisez l'outil **Asynchronous Message** (flèche ouverte).
5. Pour un message de retour, utilisez l'outil **Reply Message** (flèche pointillée).

### Étape 5 : Ajouter des activations

1. Double-cliquez sur un message entrant.
4. Dans l'inspecteur, cochez **Activation** pour créer un rectangle d'activation sur la ligne de vie du destinataire.
2. L'activation se termine automatiquement avec le message de sortie, ou vous pouvez l'ajuster manuellement.

### Étape 6 : Ajouter des fragments (alt, opt, loop)

1. Sélectionnez l'outil **Combined Fragment** dans la palette.
2. Dessinez le fragment autour des messages concernés.
3. Double-cliquez sur le fragment pour définir l'opérateur (`alt`, `opt`, `loop`, etc.) et la condition (guard).
4. Pour `alt`, créez plusieurs opérandes à l'intérieur du fragment.

### Étape 7 : Exporter

1. Fichier > Exporter > Image.
2. Choisissez PNG ou SVG.

---

## 5. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour recréer le scénario d'emprunt de livre dans StarUML.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez une séquence d'achat en ligne (panier, paiement, confirmation).

---