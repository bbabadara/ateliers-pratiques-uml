# Quiz — Atelier 02 : MLD — Modèle Logique de Données

## Questions

**Q1.** Une entité du MCD devient dans le MLD :
- [ ] Une association
- [ ] Une table
- [ ] Une clé étrangère
- [ ] Un index

**Q2.** Dans une association 1,N, où se place la clé étrangère ?
- [ ] Dans la table du côté "1"
- [ ] Dans la table du côté "N"
- [ ] Dans les deux tables
- [ ] Dans une table de liaison

**Q3.** Une association N,N nécessite :
- [ ] Une simple clé étrangère
- [ ] Une table de liaison contenant les deux clés primaires
- [ ] Aucun changement particulier
- [ ] Une clé primaire composite uniquement

**Q4.** Qu'est-ce qu'une clé primaire ?
- [ ] Un attribut qui peut être nul
- [ ] Un attribut ou groupe d'attributs qui identifie de façon unique chaque ligne
- [ ] Un attribut qui fait référence à une autre table
- [ ] Un attribut indexé optionnel

**Q5.** Quelle forme normale exige qu'il n'y ait pas de dépendance transitive ?
- [ ] 1NF
- [ ] 2NF
- [ ] 3NF
- [ ] 4NF

---

## Corrigé

| Question | Réponse | Explication |
|----------|---------|-------------|
| Q1 | **b)** Une table | Chaque entité devient une table dans le MLD |
| Q2 | **b)** Dans la table du côté "N" | La clé de l'entité "1" est reportée comme clé étrangère dans la table du côté "N" |
| Q3 | **b)** Une table de liaison | Une association N,N nécessite une table intermédiaire avec les deux clés primaires |
| Q4 | **b)** Un attribut ou groupe d'attributs qui identifie de façon unique chaque ligne | Définition de la clé primaire |
| Q5 | **c)** 3NF | La 3NF élimine les dépendances transitives (attribut non-clé dépendant d'un autre attribut non-clé) |

**Score :** 5/5 = Maîtrise du MLD