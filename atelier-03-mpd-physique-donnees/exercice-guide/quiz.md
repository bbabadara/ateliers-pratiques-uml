# Quiz — Atelier 03 : MPD — Modèle Physique de Données

## Questions

**Q1.** Quel type SQL utiliser pour stocker un prix avec deux décimales exactes ?
- [ ] FLOAT
- [ ] INTEGER
- [ ] DECIMAL(10,2)
- [ ] VARCHAR

**Q2.** Quelle contrainte empêche qu'une colonne contienne des valeurs nulles ?
- [ ] UNIQUE
- [ ] PRIMARY KEY
- [ ] NOT NULL
- [ ] CHECK

**Q3.** À quoi sert un index sur une colonne ?
- [ ] À chiffrer les données
- [ ] À accélérer les recherches et les jointures sur cette colonne
- [ ] À supprimer les doublons automatiquement
- [ ] À sauvegarder la table

**Q4.** Quelle est la différence principale entre MLD et MPD ?
- [ ] Le MLD est indépendant de la technologie, le MPD est spécifique à un SGBD
- [ ] Le MLD contient du SQL, le MPD non
- [ ] Le MPD est plus abstrait que le MLD
- [ ] Il n'y a pas de différence

**Q5.** Quelle contrainte garantit l'intégrité référentielle entre deux tables ?
- [ ] PRIMARY KEY
- [ ] FOREIGN KEY
- [ ] UNIQUE
- [ ] DEFAULT

---

## Corrigé

| Question | Réponse | Explication |
|----------|---------|-------------|
| Q1 | **c)** DECIMAL(10,2) | DECIMAL permet un stockage exact des nombres décimaux, contrairement à FLOAT qui est approximatif |
| Q2 | **c)** NOT NULL | Interdit les valeurs NULL dans la colonne |
| Q3 | **b)** À accélérer les recherches et les jointures sur cette colonne | Un index est une structure de données qui optimise les accès |
| Q4 | **a)** Le MLD est indépendant de la technologie, le MPD est spécifique à un SGBD | Le MPD choisit les types SQL et contraintes d'un SGBD précis |
| Q5 | **b)** FOREIGN KEY | La clé étrangère lie une table à une autre et impose l'intégrité référentielle |

**Score :** 5/5 = Maîtrise du MPD