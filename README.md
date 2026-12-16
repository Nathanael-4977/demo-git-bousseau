# demo-git-bousseau
Nathanaël Bousseau

Dépôt de mes TP Git du module CI/CD (Git, GitHub Actions & Docker), ESAIP 4e année.

## Où trouver chaque TP

| TP | Sujet | Dossier ou fichier |
|----|-------|--------------------|
| TP 01 | Installer et configurer Git | [tp-01-configuration/poste.md](tp-01-configuration/poste.md) |
| TP 02 | Comprendre les zones Git | [tp-02-zones-git/](tp-02-zones-git/) (énoncé et journal) |
| TP 03 | Commits et --amend | dans l'historique du dépôt (commits « TP3 » et « Commit 1/2/3 App.java ») |
| TP 04 | Les fusions | rendu à part : dossier `merge-lab` |
| TP 05 | Git distant avec GitHub | [journal.md](journal.md) et [tp-05-github-distant/](tp-05-github-distant/) (énoncé) |

## Le projet inventaire

Les autres fichiers à la racine sont le petit projet « inventaire » utilisé pendant les TP 02 et 03 :

```
pom.xml           descripteur Maven minimal
src/App.java      une classe avec un main
script.sh         fichier test pour .gitattributes (fins de ligne LF)
doc/, logs/       dossiers de test (logs/ garde un .gitkeep)
.gitignore        ignore build/ et les fichiers *.local
.gitattributes    force les fins de ligne LF pour les .sh
```
