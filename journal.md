***Partie 1 /*** 
`$ git status
On branch main
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        pom.xml
        src/
nothing added to commit but untracked files present (use "git add" to track)
`

`
$ ls -a .git
./  ../  HEAD  config  description  hooks/  info/  objects/  refs/
`
Il y a donc 9 entrées.

***Partie 2 :***
3 : Le git status renverra comme quoi il n'y a aucun commit pour le moment sur la branche main. Donc il y aura surement la pair untracked/untracked.
Après l'avoir fait, je vois que j'avais raison sur la pair.
4 : La commande git add README.md devrait ajouter à la branche le document README.md. Cependant, étant donné que nous n'avons encore rien push, je ne pense pas qu'il apparaisse dans le git status. Donc la pair devrait etre untracked/untracked/
Après l'avoir fait, on voit que la réalité est que la pair est staged/unmodified.
5: Le git status devrait me donner staged/modified.
README apparait 2 fois. Une fois dans "Changes to be commited" et une fois dans "Changes not staged for commit"
La pair après ce changement est donc staged/modified. 
6: La pair va je pense etre staged/modified encore une fois.
La pair réelle après avoir fais le commit est unmodified/modified.
Il ne reste que la modification du répertoire de travail.
7: Après ça, le README ne devrait plus apparaitre du tout. Elle devrait donc etre unmodified/unmodified.
En effet, README n'apparait plus dans le git status. 

***Partie 3 : *** 
La premiere colonne représente l'état du fichier dans l'index. La deuxieme colonne représente l'état du fichier dans le répertoire de travail.
Le README apparait en MM. Ce qui signifie qu'il est modifié et dans l'index et dans le reperetoire de travail.
Le pom.xml apparait en A et rien pour la deuxieme colonne. Donc il est ajouté dans l'index et il n'y a rien dans le repertoire de travail. 
Pour le src/., il y a 2 point d'interrogations (??). Donc le fichier n'est pas du tout suivi par git.

***Partie 4 : ***
10: git restore --staged pom.xml. Ensuite le fichier se retrouve dans untracked files,dans le répertoire de travail.
Les 7 caractères du commit le plus récent sont : b790108

11: 
Sortie de git log :
b790108 (HEAD -> main) Complète le README
05ca9f1 Ajoute le README
