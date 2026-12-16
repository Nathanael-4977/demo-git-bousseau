1. J'avais déjà github d'installé. Donc j'ai du faire un git update. 
Ma version de github est maintenant 2.55.0.windows.5

`PS C:\Users\natho> git --version
git version 2.55.0.windows.5`
___
2. 
`
$ git config --global --list --show-origin
file:C:/Users/natho/.gitconfig  user.email=nathou0577@gmail.com
file:C:/Users/natho/.gitconfig  user.name=nathanael-4977
file:C:/Users/natho/.gitconfig  init.defaultbranch=main
file:C:/Users/natho/.gitconfig  core.editor=vscode`

Le chemin du fichier est C:/Users/natho/.gitconfig
___
3. 
git utilise l'une d'elle en global et l'autre en local. J'ai utilisé deux fois la meme adresse donc ca ne change rien pour moi. Mais ca permet de changer d'adresse mail pour un projet spécifique.

___
4. 
Grace a cette ligne de commande, git converti les fin de lignes en crlf donc pour en format windows au lieu de linux. 
___

Vérifications: 

`
git config user.name
`

nathanael-4977

`
git config user.email
`

nathou0577@gmail.com
