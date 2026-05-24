# Jira — Bonnes Pratiques

Jira est notre outil de suivi de projet. Il nous permet de planifier les sprints, suivre l'avancement du travail et garantir que rien ne tombe dans l'oubli.

---

## Liens utiles

- <a href="https://abalance.atlassian.net/jira/software/projects/ON/boards/42" target="_blank" rel="noopener noreferrer">Board du projet Onlia ↗</a>

---

## Le vocabulaire Jira

| Terme | Definition |
|-------|------------|
| **Projet** | Un espace de travail dedie. Notre projet s'appelle **Onlia**. |
| **Ticket / Issue** | Une tache, une fonctionnalite, un bug ou une idee. C'est l'unite de base du travail. |
| **Backlog** | La liste de tous les tickets a realiser, tries par priorite. |
| **Sprint** | Une periode de travail (1 a 2 semaines) durant laquelle on s'engage a realiser certains tickets. |
| **Board** | Le tableau visuel qui montre l'avancement des tickets (colonnes : A faire / En cours / Termine). |
| **Epic** | Un grand objectif ou une fonctionnalite majeure, découpé en plusieurs tickets plus petits. |

---

## Regles de creation d'un ticket

### Un bon ticket est :
- **Atomique** : il ne traite qu'une seule chose
- **Actionnable** : celui qui le prend en charge sait quoi faire
- **Lie a une valeur** : on comprend pourquoi il est important

### Structure d'un ticket

1. **Résumé (titre)** : clair, concis, actionnable
   - M ❌ "Bug menu"
   - ✅ "Le menu principal ne se ferme pas quand on appuie sur Echap"

2. **Description** : Expliquez le contexte, le probleme ou l'objectif. Pour les bugs, indiquez :
   - Ce qu'on attendait
   - Ce qui s'est passé
   - Les étapes pour reproduire

3. **Type de ticket** :
   - **Story** : une fonctionnalite ou un besoin utilisateur
   - **Task** : une tache technique ou administrative
   - **Bug** : un probleme a corriger

4. **Priorite** :
   - **Highest** : bloquant, urgente
   - **High** : importante, impact significatif
   - **Medium** : standard
   - **Low** : peut attendre

5. **Estimation (Story Points)** : la complexite du ticket, estimée par l'équipe. A ne pas confondre avec du temps.

---

## Utilisation du board

### Le workflow de base

```
A faire  >  En cours  >  En relecture  >  Terminé
```

**Regles de mouvement** :
- Quand on commence un ticket, on le passe dans **En cours**
- Quand le travail est terminé mais qu'il faut le verifier (code review, test), on le passe dans **En relecture**
- Quand c'est valide et integre, on le passe dans **Termine**

---

## La gestion du backlog

- Le Product Owner (ou la personne en charge) maintient le backlog à jour
- Les tickets sont triés par priorité (le plus important en haut)
- Avant chaque sprint planning, le haut du backlog doit etre prêt à être pris en charge (bien decrit, estimé si besoin)

---

## Bonnes pratiques

1. **Créer un ticket des que l'idée ou le besoin émerge** — mieux vaut un ticket inutile qu'une idee oubliée
2. **Assigner un ticket** quand on commence a travailler dessus
3. **Mettre a jour le statut** en temps reel
4. **Relier les commits Git** aux tickets Jira en utilisant le code du ticket dans le message de commit
5. **Utiliser les commentaires** pour poser des questions ou donner du contexte directement sur le ticket

---

_Questions sur Jira ? Consultez la documentation officielle ou demandez a l'equipe._
