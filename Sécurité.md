# Sécurité — Wiki Public

> **Attention** : Ce wiki est hébergé dans un repository **public** sur GitHub. N'importe qui sur Internet peut consulter ces pages.
> 
> Les outils liés (Jira, Google Drive, GitHub) restent **privés** et nécessitent des autorisations d'accès.

---

## Ce qui est public

Ce wiki contient :
- Notre méthodologie de travail (Scrum, rituels)
- Nos conventions et bonnes pratiques (Git, Jira)
- Des liens vers nos outils internes (Jira, Drive)
- La structure de notre documentation

## Ce qui reste privé

Même si le wiki est public, les données sensibles restent protégées :
- Les **projets Jira** nécessitent une authentification Atlassian
- Le **Google Drive** nécessite une invitation et un compte Google autorisé
- Les **repos GitHub** de l'organisation sont privés (accès membre uniquement)
- Les **mots de passe, tokens, clés API** ne doivent jamais figurer ici

---

## Règles d'or pour ce wiki

### ❌ Ne jamais committer
- Des mots de passe ou secrets (clés API, tokens, certificats)
- Des informations personnelles (numéros, adresses privées)
- Des données clients ou utilisateurs
- Des documents confidentiels sous licence NDA
- Des identifiants de connexion (même "exemples")

### ✅ Autorisé
- Des liens vers des outils privés (les permissions gèrent l'accès)
- Des pseudonymes ou prénoms (éviter les noms complets si possible)
- Des conventions de code et processus internes
- Des guides et documentations génériques

### ⚠️ À faire attention
- Les captures d'écran qui pourraient contenir des emails, identifiants ou données internes
- Les liens vers des documents Drive : vérifier que les permissions de partage sont restreintes
- Les noms de projets clients ou partenaires (si confidentiels)

---

## Que faire si une information sensible a été publiée ?

1. **Ne pas paniquer** — Git garde l'historique, supprimer le fichier ne suffit pas
2. **Révoquer immédiatement** le secret ou le mot de passe concerné (changer le token, le mot de passe)
3. **Notifier l'équipe** pour évaluer l'impact
4. **Utiliser `git filter-repo`** ou contacter GitHub Support pour effacer l'historique si nécessaire
5. **Documenter l'incident** pour éviter que cela se reproduise

---

## Questions ?

Si vous avez un doute sur ce qui peut être publié ici, demandez avant de committer.
