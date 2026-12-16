# TP 05 - Git distant avec GitHub

Le dépôt GitHub : https://github.com/Nathanael-4977/demo-git-bousseau (public).
J'ai relié ce dépôt (inventaire) au lieu de cloner. Je travaille en HTTPS.

## Etape 3

Prédiction (11h26) : entre crochets je pense lire origin/main.
C'est la branche main du dépôt GitHub, que ma branche main suit.

```
PS> git remote -v
origin	https://github.com/Nathanael-4977/demo-git-bousseau.git (fetch)
origin	https://github.com/Nathanael-4977/demo-git-bousseau.git (push)
ssh-origin	git@github.com:Nathanael-4977/demo-git-bousseau.git (fetch)
ssh-origin	git@github.com:Nathanael-4977/demo-git-bousseau.git (push)

PS> git branch -vv
* main 3c10395 [origin/main] Ajout de poste.md, doc/brouillon.md et mise à jour du journal
```

C'était bien origin/main. C'est la copie locale de la branche main de GitHub.

## Etape 4

J'utilise HTTPS, donc j'ai ajouté le remote en SSH :

```
git remote add ssh-origin git@github.com:Nathanael-4977/demo-git-bousseau.git
```

git remote -v affiche bien 4 lignes et 2 remotes (sortie juste au-dessus).

## Etape 5

J'ai mis deux lignes dans le README : le nom du projet et mon nom. Puis commit et push.

```
PS> git commit -m "README : nom du projet et auteur"
[main 3418022] README : nom du projet et auteur
 1 file changed, 2 insertions(+), 13 deletions(-)

PS> git push
To https://github.com/Nathanael-4977/demo-git-bousseau.git
   3c10395..3418022  main -> main
```

Sur GitHub le dernier commit de main est bien 3418022.

## Etape 6

Sur GitHub j'ai modifié le README en ligne. J'ai ajouté une ligne : "Dépôt du TP 05 du module CI/CD."
Le commit fait en ligne s'appelle "Update README.md" (3d4c8c2).
Mon dépôt local est donc en retard d'un commit.

## Etape 7

Prédiction (11h28) : je pense que ça va faire une avance rapide.
Je n'ai rien changé en local depuis le push, donc il y a juste un commit à récupérer.

```
PS> git pull
From https://github.com/Nathanael-4977/demo-git-bousseau
   3418022..3d4c8c2  main       -> origin/main
Updating 3418022..3d4c8c2
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)
```

C'était bien une avance rapide, pas d'écart avec ma prédiction.

## Etape 8

J'ai fait une deuxième modification du README en ligne (commit f276545).

Prédiction (11h28) : après git fetch, le nouveau commit sera sur origin/main.
Il ne sera pas encore sur main, ma branche locale. Il faudra un merge ou un pull pour l'avoir.

```
PS> git fetch
From https://github.com/Nathanael-4977/demo-git-bousseau
   3d4c8c2..f276545  main       -> origin/main

PS> git log --oneline --all --graph --decorate -5
* f276545 (origin/main, origin/HEAD) Update README.md
* 3d4c8c2 (HEAD -> main) Update README.md
* 3418022 README : nom du projet et auteur
* 3c10395 Ajout de poste.md, doc/brouillon.md et mise à jour du journal
* 39097a7 Commit 3 modifié avec --amend
```

J'ai ajouté --decorate pour voir les noms des branches. Ma prédiction était bonne :
le nouveau commit f276545 est sur origin/main mais main est resté sur 3d4c8c2.

Après ça j'ai fait git pull pour remettre main à jour :

```
PS> git pull
Updating 3d4c8c2..f276545
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)

PS> git status
On branch main
Your branch is up to date with 'origin/main'.
```
