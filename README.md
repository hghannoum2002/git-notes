# Git — mes notes de révision

> J'ai fait ce repo pour réviser Git au propre, parce qu'à chaque fois je cherchais les mêmes commandes sur Google.
> C'est écrit comme je l'ai compris, pas comme dans la doc officielle. Si je me suis trompé quelque part, ouvrez une issue 🙏

**Sommaire**
1. Git c'est quoi (et c'est pas GitHub)
2. Installer et configurer
3. Les 3 zones (le truc à comprendre en premier)
4. Premier repo
5. Regarder l'historique
6. Annuler des trucs
7. Les branches
8. Travailler avec GitHub
9. Le .gitignore
10. Mon workflow
11. Les erreurs que j'ai faites
12. Antisèche

---

## 1. Git c'est quoi ?

Git = un logiciel qui garde **l'historique de mon projet**.
Chaque fois que je fais un "commit", c'est comme une photo du projet à un instant T.
Je peux revenir à n'importe quelle photo.

**Git ≠ GitHub** (j'ai mélangé les deux pendant longtemps)

| Git | GitHub |
|-----|--------|
| logiciel installé sur mon PC | site web |
| marche sans internet | héberge mes repos en ligne |
| gère l'historique | sert à partager / collaborer |

👉 GitHub c'est juste un endroit où on *envoie* ce que Git a enregistré. (Il y a aussi GitLab, Bitbucket…)

---

## 2. Installer et configurer

Télécharger : https://git-scm.com → vérifier que ça marche :

```bash
git --version
```

La config à faire **une seule fois** sur le PC :

```bash
git config --global user.name "Mon Nom"
git config --global user.email "mon@email.com"
git config --global init.defaultBranch main
```

Pour voir ce qui est configuré :

```bash
git config --list
```

> note pour moi : mettre le même email que sur GitHub, sinon les commits ne sont pas liés à mon compte.

---

## 3. Les 3 zones

C'est LE truc qui m'a débloqué. Un fichier passe par 3 endroits :

```
 Working directory  --git add-->  Staging area  --git commit-->  Repository
 (mes fichiers)                   (ce que je                     (l'historique,
                                   prépare)                       les "photos")
```

- **Working directory** : le dossier où je bosse normalement
- **Staging area** (ou "index") : la "salle d'attente", je choisis ce qui ira dans le prochain commit
- **Repository** : le dossier caché `.git` où tout l'historique est stocké

Pourquoi le staging ? → pour pouvoir modifier 5 fichiers mais n'en commiter que 2 si je veux.

---

## 4. Premier repo

```bash
mkdir mon-projet
cd mon-projet
git init            # crée le dossier .git
```

Je crée un fichier, puis :

```bash
git status          # qu'est-ce qui a changé ?
git add index.html  # ajoute UN fichier au staging
git add .           # ajoute TOUT
git commit -m "Ajout de la page d'accueil"
```

`git status` → je le tape tout le temps, il ne casse rien et il dit quoi faire.

**Un bon message de commit :**
- ✅ `Ajoute le formulaire de contact`
- ✅ `Corrige le bug du menu sur mobile`
- ❌ `update`
- ❌ `azerty` (oui je l'ai fait)

---

## 5. Regarder l'historique

```bash
git log                 # tout l'historique
git log --oneline       # version courte (ma préférée)
git log --oneline --graph --all   # avec les branches dessinées
```

Voir ce qui a changé :

```bash
git diff                # changements PAS encore dans le staging
git diff --staged       # changements dans le staging
git show <id-commit>    # le détail d'un commit
```

L'id d'un commit c'est le code genre `a3f9c21`. Pas besoin de tout taper, les 7 premiers caractères suffisent.

---

## 6. Annuler des trucs

La partie qui fait peur. Mon tableau perso :

| Je veux… | Commande |
|----------|----------|
| annuler mes modifs sur un fichier (pas encore add) | `git restore fichier.txt` |
| retirer un fichier du staging (garder les modifs) | `git restore --staged fichier.txt` |
| changer le message du dernier commit | `git commit --amend -m "nouveau msg"` |
| annuler un commit **déjà poussé** sur GitHub | `git revert <id>` |
| revenir en arrière en local (garder les fichiers) | `git reset --soft HEAD~1` |
| revenir en arrière et **tout effacer** | `git reset --hard HEAD~1` ⚠️ |

> ⚠️ `reset --hard` = les modifs sont perdues. Je l'utilise seulement si je suis sûr.
> Règle que je me suis fixée : **revert si c'est déjà sur GitHub, reset seulement en local.**

`HEAD` = "là où je suis maintenant". `HEAD~1` = le commit d'avant.

---

## 7. Les branches

Une branche = une version parallèle du projet. Je peux tester un truc sans toucher à `main`.

```
main:     A---B---C-------F   (merge)
                   \     /
feature:            D---E
```

```bash
git branch                  # liste des branches
git branch login            # crée la branche "login"
git switch login            # va sur la branche
git switch -c login         # crée + va dessus (raccourci)
```

Quand c'est fini, je reviens sur main et je fusionne :

```bash
git switch main
git merge login
git branch -d login         # supprime la branche (optionnel)
```

> Avant on utilisait `git checkout` pour tout, ça marche encore mais `switch` / `restore` c'est plus clair.

---

## 7 bis. Les conflits 😬

Ça arrive quand 2 branches modifient **la même ligne**. Git ne sait pas laquelle garder, il me laisse choisir :

```
<<<<<<< HEAD
<h1>Bienvenue</h1>
=======
<h1>Bonjour</h1>
>>>>>>> login
```

Ce que je fais :
1. j'ouvre le fichier
2. je garde ce que je veux et **j'efface les lignes `<<<<<<<`, `=======`, `>>>>>>>`**
3. `git add fichier`
4. `git commit`

C'est tout. Au début ça fait peur mais c'est juste du texte à éditer. (VS Code aide beaucoup avec les boutons "Accept current / incoming")

---

## 8. Travailler avec GitHub

**Cas 1 : j'ai déjà un projet en local → je le mets sur GitHub**

1. Créer un repo vide sur github.com (sans README sinon ça complique)
2. Puis :

```bash
git remote add origin https://github.com/mon-pseudo/mon-projet.git
git push -u origin main
```

Le `-u` c'est juste la première fois, après `git push` suffit.

**Cas 2 : le projet est déjà sur GitHub → je le récupère**

```bash
git clone https://github.com/pseudo/projet.git
```

---

## 8 bis. push / pull / fetch

```
     mon PC                         GitHub
  ┌──────────┐    git push   →   ┌──────────┐
  │  local   │                   │  origin  │
  └──────────┘   ← git pull      └──────────┘
```

- `git push` → j'envoie mes commits
- `git pull` → je récupère ET je fusionne
- `git fetch` → je récupère SANS fusionner (pour regarder avant)
- `git remote -v` → voir à quel repo je suis connecté

> note : toujours `git pull` avant de commencer à bosser si je travaille sur plusieurs PC ou à plusieurs. Sinon le push est refusé.

---

## 9. Le .gitignore

Fichier à la racine qui dit à Git ce qu'il doit **ignorer**.

```gitignore
node_modules/
.env
*.log
.DS_Store
dist/
```

Le plus important : **`.env`** → c'est là qu'on met les mots de passe / clés API. Il ne faut JAMAIS le mettre sur GitHub.

Si j'ai déjà commité un fichier par erreur avant de l'ajouter au .gitignore :

```bash
git rm --cached .env
git commit -m "Retire .env du suivi"
```

(et si c'était une vraie clé → la changer, parce qu'elle reste dans l'historique)

Il y a des modèles tout faits : https://github.com/github/gitignore

---

## 10. Mon workflow de tous les jours

```bash
git pull                      # 1. je récupère la dernière version
git switch -c ma-feature      # 2. nouvelle branche
# ... je code ...
git status                    # 3. je vérifie
git add .
git commit -m "Ajoute X"      # 4. je commit (souvent, petits commits)
git push -u origin ma-feature # 5. j'envoie
# 6. sur GitHub : Pull Request → merge dans main
```

**Pull Request (PR)** = je demande à fusionner ma branche dans main, sur GitHub. Ça permet de relire les changements avant.

---

## 11. Les erreurs que j'ai faites (pour pas les refaire)

- ❌ Travailler direct sur `main` → maintenant je fais une branche à chaque fois
- ❌ Un énorme commit "tout le projet" → mieux vaut des petits commits qui font une seule chose
- ❌ Oublier le `.gitignore` et pousser `node_modules` (des milliers de fichiers…)
- ❌ Pousser mon `.env` avec une clé API dedans
- ❌ `git reset --hard` sans réfléchir → perdu une après-midi de travail
- ❌ Faire `git init` dans mon dossier utilisateur au lieu du dossier du projet 🤦

Astuce de secours : `git reflog` montre TOUT ce que j'ai fait, même après un reset. On peut souvent récupérer un commit "perdu" avec.

---

## 12. Antisèche

| Commande | Ça sert à |
|----------|-----------|
| `git init` | créer un repo |
| `git clone <url>` | copier un repo en ligne |
| `git status` | voir l'état |
| `git add .` | tout mettre en staging |
| `git commit -m "msg"` | enregistrer |
| `git log --oneline` | historique court |
| `git diff` | voir les changements |
| `git switch -c <nom>` | créer + aller sur une branche |
| `git merge <nom>` | fusionner une branche |
| `git push` | envoyer sur GitHub |
| `git pull` | récupérer depuis GitHub |
| `git restore <fichier>` | annuler les modifs |
| `git revert <id>` | annuler un commit proprement |
| `git reflog` | le bouton panique |

---

## Ressources que j'ai utilisées

- https://git-scm.com/book/fr/v2 — le livre officiel, gratuit et en français
- https://learngitbranching.js.org — pour visualiser les branches (super pour comprendre)
- https://ohshitgit.com — quand on a cassé quelque chose

---

*Notes en cours, je les complète au fur et à mesure (prochaine étape : `rebase` et `stash`).*
