# Exercice guidé — Composants de la bibliothèque

## Énoncé

Recréez dans StarUML le diagramme de composants de la bibliothèque numérique décrit dans le cours.

## Composants à créer

| Composant | Stéréotype | Interfaces fournies | Interfaces requises |
|-----------|------------|---------------------|---------------------|
| `InterfaceUtilisateur` | `<<component>>` | `IGestionLivres`, `IGestionEmprunts` | `IAuthentification`, `IServiceLivre` |
| `ServiceLivre` | `<<component>>` | `IServiceLivre` | `IRepositoryLivre` |
| `ServiceEmprunt` | `<<component>>` | `IServiceEmprunt` | `IRepositoryEmprunt`, `IServiceLivre` |
| `RepositoryLivre` | `<<component>>` | `IRepositoryLivre` | `IBaseDonnees` |
| `RepositoryEmprunt` | `<<component>>` | `IRepositoryEmprunt` | `IBaseDonnees` |
| `ServiceAuth` | `<<component>>` | `IAuthentification` | `IBaseDonnees` |
| `BaseDonnees` | `<<component>>` | `IBaseDonnees` | - |

## Dépendances à créer

| Composant source | Composant cible | Type |
|------------------|-----------------|------|
| InterfaceUtilisateur | ServiceLivre | Dépendance |
| InterfaceUtilisateur | ServiceEmprunt | Dépendance |
| InterfaceUtilisateur | ServiceAuth | Dépendance |
| ServiceLivre | RepositoryLivre | Dépendance |
| ServiceEmprunt | RepositoryEmprunt | Dépendance |
| ServiceEmprunt | ServiceLivre | Dépendance |
| RepositoryLivre | BaseDonnees | Dépendance |
| RepositoryEmprunt | BaseDonnees | Dépendance |
| ServiceAuth | BaseDonnees | Dépendance |

## Étapes dans StarUML

1. Fichier > Nouveau > Projet → `bibliotheque_composants.mdj`
2. Ajouter un diagramme Component Diagram
3. Créer les 7 composants avec l'outil Component
4. Attacher les interfaces fournies (cercle plein) et requises (cercle vide)
5. Créer les dépendances avec l'outil Dependency
6. Organiser et exporter en image

## Livrable attendu

Fichier `bibliotheque_composants.mdj` avec le diagramme de composants complet.

---