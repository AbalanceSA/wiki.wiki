# Guide Git

Git est l'outil que nous utilisons pour versionner le code source du projet — c'est-à-dire suivre toutes les modifications du code, revenir en arrière si besoin, et travailler à plusieurs sans se marcher dessus.

Ce guide est découpé en deux parties :
- **Pour les non-développeurs** : comprendre le vocabulaire et les concepts de base
- **Pour les développeurs** : les commandes et conventions internes

---

## Pour les non-développeurs

### Qu'est-ce que Git ?

Git est un **gestionnaire de versions**. Il garde une trace de chaque modification apportée aux fichiers du projet (code, textes, configurations...).

Imaginez-le comme un **système de sauvegardes automatiques et intelligent** : à chaque étape importante, on enregistre une "photo" du projet, avec un commentaire expliquant ce qui a été fait.

### Le vocabulaire essentiel

| Terme | Définition simple |
|-------|-------------------|
| **Repository (repo)** | Le dossier du projet, suivi par Git. C'est l'endroit où vivent tous les fichiers versionnés. |
| **Commit** | Une "photo" du projet à un moment donné. Chaque commit contient un message décrivant ce qui a changé. |
| **Branche** | Une ligne de développement indépendante. Par exemple : une branche pour le travail en cours, une autre pour les corrections de bugs. |
| **Merge / Fusion** | L'action de rassembler deux branches (par exemple, intégrer un travail terminé dans la branche principale). |
| **Pull Request (PR)** | Une demande de fusion. Elle permet de proposer des modifications et de les faire relire avant de les intégrer. |

### À quoi ça sert pour vous ?

Même si vous ne codez pas, vous utiliserez probablement Git si vous :
- Travaillez sur des fichiers texte (scénarios, documentations, configurations)
- Avez besoin de consulter le code ou les fichiers du projet
- Participez aux revues de code

### Bon à savoir
- Le code sur Git est **toujours écrit en anglais** (noms de fichiers, messages de commit, etc.)
- Les "commits" ne sont pas visibles en temps réel : il faut utiliser des commandes ou un logiciel pour les voir
- Si vous voyez un mot bizarre (comme `git pull`, `git push`), demandez à un développeur — ou consultez la partie ci-dessous

---

## Pour les développeurs

### Configuration initiale

```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre.email@abalance.ch"
```

### Workflow interne

Nous utilisons un workflow basé sur les Pull Requests (PR).

#### 1. Récupérer le projet

```bash
git clone <url-du-repo>
cd <nom-du-projet>
```

#### 2. Créer une branche pour votre travail

```bash
git checkout -b ON-XXX-nom-descriptif
```
> `ON-XXX` correspond au numéro de ticket Jira. Exemple : `ON-42-ajout-systeme-combat`

#### 3. Faire les modifications et créer un commit

```bash
git add .
git commit -m "ON-XXX: description claire de la modification"
```

> **Convention de message de commit** :
> - Langue : **anglais**
> - Format : `ON-XXX: description courte (moins de 50 caractères)`
> - Exemple : `ON-42: add combat system for multi-agent encounters`

#### 4. Pousser la branche et créer une Pull Request

```bash
git push origin ON-XXX-nom-descriptif
```
Puis ouvrir une PR sur GitHub avec :
- Un titre clair lié au ticket Jira
- Une description de ce qui a été fait et pourquoi
- Le lien vers le ticket Jira

#### 5. Attendre la revue avant de fusionner

Aucun merge direct sur `main` ou `master`. Tout passe par une PR et une revue.

### Branches principales

| Branche | Usage |
|---------|-------|
| `main` (ou `master`) | Code stable, déployable en production. Ne jamais push directement. |
| `develop` (optionnel) | Intégration des fonctionnalités en cours de validation. |
| `ON-XXX-*` | Branches de travail pour chaque ticket Jira. |

### Règles d'or
- **Un ticket Jira = une branche** (si possible)
- **Tout commit doit référencer un ticket Jira**
- **Pas de commit sur `main` directement**
- **Relire avant de merger** — minimum une approbation

---

_Questions ou problèmes avec Git ? Demandez à l'équipe._
