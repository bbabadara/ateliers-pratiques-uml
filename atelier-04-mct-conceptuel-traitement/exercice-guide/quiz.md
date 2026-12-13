# Quiz — Atelier 04 : MCT — Modèle Conceptuel de Traitement

## Questions

**Q1.** Quel est le rôle d'un processus dans un MCT ?
- [ ] Stocker des données de façon persistante
- [ ] Transformer des données d'entrée en données de sortie
- [ ] Représenter un utilisateur extérieur
- [ ] Afficher une interface graphique

**Q2.** Quel symbole représente un flux de données ?
- [ ] Un cercle
- [ ] Un rectangle
- [ ] Une flèche avec un nom
- [ ] Un losange

**Q3.** Peut-on relier directement un fichier à un autre fichier sans processus intermédiaire ?
- [ ] Oui, toujours
- [ ] Non, les données doivent passer par un processus
- [ ] Uniquement si les fichiers sont du même type
- [ ] Uniquement si les fichiers sont petits

**Q4.** Que représente une entité externe dans un MCT ?
- [ ] Une table de base de données
- [ ] Un acteur ou système extérieur qui interagit avec le système
- [ ] Un processus interne
- [ ] Un flux de données

**Q5.** Dans une décomposition de processus, un processus de niveau 0 devient :
- [ ] Un processus de niveau 1 avec des sous-processus
- [ ] Une entité externe
- [ ] Un fichier
- [ ] Un attribut

---

## Corrigé

| Question | Réponse | Explication |
|----------|---------|-------------|
| Q1 | **b)** Transformer des données d'entrée en données de sortie | Un processus est une fonction qui traite des données |
| Q2 | **c)** Une flèche avec un nom | Les flux de données sont représentés par des flèches nommées |
| Q3 | **b)** Non, les données doivent passer par un processus | Règle fondamentale du MCT : pas de lien direct fichier↔fichier ou entité↔entité |
| Q4 | **b)** Un acteur ou système extérieur qui interagit avec le système | L'entité externe est en dehors de la frontière du système |
| Q5 | **a)** Un processus de niveau 1 avec des sous-processus | La décomposition permet d'affiner un processus de haut niveau |

**Score :** 5/5 = Maîtrise du MCT