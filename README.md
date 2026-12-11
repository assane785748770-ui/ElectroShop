# Workflow Git & GitHub de notre projet ElectroShop

Ce document présente la procédure que nous avons suivie pour travailler en équipe sur notre site ElectroShop **one page** avec Git et GitHub : protection de la branche `main`, création de `develop`, création de nos branches personnelles et fusion de notre travail.

## Sommaire

1. [Vue d'ensemble](#vue-densemble)
2. [Étape 1 : Protéger la branche main](#étape-1--protéger-la-branche-main)
3. [Étape 2 : Créer develop à partir de main](#étape-2--créer-develop-à-partir-de-main)
4. [Étape 3 : Créer nos branches à partir de develop](#étape-3--créer-nos-branches-à-partir-de-develop)
5. [Étape 4 : Merger une branche vers develop](#étape-4--merger-une-branche-vers-develop)
6. [Étape 5 : Mettre à jour nos branches](#étape-5--mettre-à-jour-nos-branches)
7. [Récapitulatif des commandes](#récapitulatif-des-commandes)
8. [Auteurs](#auteurs)

---

## Vue d'ensemble

| Branche | Rôle |
|---|---|
| `main` | Branche principale, protégée. |
| `develop` | Branche d'intégration : on y rassemble le travail de chacun. |
| `Fallou` | Branche de travail de Mahamadou Fallou NDIAYE. |
| `Assane` | Branche de travail d'Assane GUEYE. |

```mermaid
gitGraph
    commit id: "Initial"
    branch develop
    checkout develop
    commit id: "Squelette du site"
    checkout main
    merge develop id: "Squelette sur main"
    checkout develop
    branch fallou
    checkout develop
    branch assane
    checkout assane
    commit id: "Ajout section header"
    checkout develop
    merge assane id: "PR header"
    checkout fallou
    merge develop id: "git pull origin develop"
```

---

## Étape 1 : Protéger la branche main

La branche `main` doit rester stable : personne ne doit pouvoir y pousser du code directement. Nous l'avons donc verrouillée sur GitHub.

**Procédure :**

1. Aller sur le dépôt GitHub
2. Cliquer sur **Settings**
3. Aller dans **Branches**
4. Ajouter une **règle de protection** pour la branche `main`

Nous avons activé toutes les règles de protection nécessaires pour verrouiller la branche `main`, notamment :

- ✅ Exiger une **Pull Request** avant tout merge
- ✅ Exiger une **approbation** de la Pull Request
- ✅ Interdire le **force push**
- ✅ Interdire la **suppression** de la branche

```mermaid
flowchart LR
    A[Dépôt GitHub] --> B[Settings]
    B --> C[Branches]
    C --> D[Règle de protection sur main]
    D --> E[🔒 main verrouillée]
```

<!-- Ajouter ici la capture d'écran : ![Protection de main](IMAGES/protection-main.png) -->

---

## Étape 2 : Créer develop à partir de main

Pour créer la branche `develop` à partir de `main`, nous n'avons pas utilisé `git switch`, mais plutôt la commande plus récente `git switch -c` :

```bash
git switch main
git switch -c develop
git push -u origin develop
```

> 💡 `git switch -c` crée une nouvelle branche et se place directement dessus.

À partir de `develop`, nous avons d'abord réalisé le **squelette du site**, puis nous l'avons mergé sur `main` (par une Pull Request, puisque `main` est protégée).

```mermaid
flowchart LR
    M[main] -->|git switch -c develop| D[develop]
    D -->|Squelette du site| S[Pull Request]
    S -->|merge| M
```

---

## Étape 3 : Créer nos branches à partir de develop

Après le squelette du site, nous avons créé, à partir de `develop`, une branche pour chacun de nous avec `git switch -c` :

```bash
git switch develop

# Branche de Mahamadou Fallou NDIAYE
git branch fallou

# Branche d'Assane GUEYE
git branch assane
```

Chacun travaille ensuite sur sa propre branche, sans toucher au travail de l'autre.

```mermaid
flowchart TD
    D[develop] --> F[fallou]
    D --> A[assane]
```

---

## Étape 4 : Merger une branche vers develop

Comme notre site est un **one page**, nous nous sommes réparti les sections par des commentaires sur le body et le style (interne).

Une fois la section terminée, on enregistre et envoie le travail sur sa propre branche.
Comme illustration la partie header fait par Assane:

```bash
git add .
git commit -m "Ajout de la section header"
git push -u origin assane
```

Ensuite, il a ouvert une **Pull Request** de sa branche `assane` vers `develop` sur GitHub, et nous l'avons **mergée** sur `develop`.

```mermaid
flowchart LR
    A[assane] -->|git add / commit / push| P[Pull Request]
    P -->|merge| D[develop]
```

<!-- Ajouter ici la capture d'écran : ![Pull Request header](IMAGES/pull-request-header.png) -->

---

## Étape 5 : Mettre à jour nos branches

Après le merge, nous avons tous les deux mis à jour nos branches pour récupérer le nouveau code présent sur `develop` :

```bash
git pull origin develop
```

Ainsi, chacun dispose du header dans sa branche et peut continuer à travailler.

```mermaid
flowchart TD
    D[develop à jour] -->|git pull origin develop| F[fallou]
    D -->|git pull origin develop| A[assane]
```

---

## Récapitulatif des commandes

| Action | Commande |
|---|---|
| Créer `develop` à partir de `main` | `git switch -c develop` |
| Envoyer `develop` sur GitHub | `git push -u origin develop` |
| Créer sa branche à partir de `develop` | `git switch -c nom-branche` |
| Ajouter les fichiers modifiés dans le git | `git add .` |
| Enregistrer les modifications dans le git | `git commit -m "message"` |
| Envoyer sa branche sur GitHub | `git push -u origin nom-branche` |
| Récupérer le code de `develop` | `git pull origin develop` |

---

## Auteurs

- **Mahamadou Fallou NDIAYE**
- **Assane GUEYE**