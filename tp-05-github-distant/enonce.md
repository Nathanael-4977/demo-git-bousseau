# TP 05 — Git distant avec GitHub

> Module CI/CD — Git, GitHub Actions & Docker · Durée estimée : 1h · Niveau : intermédiaire

## Objectifs d'apprentissage

À l'issue de ce TP, vous êtes capable de :

- créer un dépôt GitHub, le cloner en SSH ou en HTTPS, et dire ce que chaque protocole exige ;
- enchaîner `commit`, `push`, `pull`, et lire ce que `git remote -v` et `git branch -vv`
  affichent ;
- republier un historique modifié sans écraser le travail d'un autre (`--force-with-lease`) ;
- ouvrir une Issue et la fermer depuis un message de commit.

## Contexte

Votre travail ne vaut que s'il est ailleurs que sur votre disque. À partir d'ici, le dépôt local
n'est qu'une copie parmi d'autres, et les commandes qui traversent le réseau ont leurs propres
pièges : rejet de publication, divergence, écrasement.

## Prérequis

- TP 04 terminé.
- Un compte GitHub. Pour SSH : une clé générée (`ssh-keygen -t ed25519`) et ajoutée au compte.

## Instructions

Faites le socle d'abord. L'approfondissement est pour qui a fini ; une étape garde son numéro
d'une section à l'autre.

Le socle demande trois notes dans `journal.md`, aux étapes 3, 7 et 8. Dans chacune, vous écrivez
trois lignes au plus : pour un pari, la prédiction et l'écart en une phrase ; pour un diagnostic, la
cause en une phrase. Ce que vous collez ne compte pas. Des puces suffisent : la rédaction n'est pas
jugée. `journal.md` ne garde que vos paris et vos diagnostics, ce que votre commit ne montre pas :
c'est là-dessus que je vous interroge.

### Socle

**Le dépôt distant**

1. Créez sur GitHub un dépôt **public** `demo-git-<votre-nom>`, sans README. Rien de secret n'y
   entre, et c'est son URL que j'ouvre pour relire votre travail. Si vous tenez à un dépôt privé,
   invitez-moi comme collaborateur : sur un compte personnel, GitHub ne propose pas d'accès en
   lecture seule.
2. Clonez-le, ou reliez votre dépôt du TP 04 :

   ```bash
   git remote add origin git@github.com:<compte>/demo-git-<nom>.git
   git push -u origin main
   ```

3. `git branch -vv` affiche, entre crochets, ce que `-u` a enregistré. **Prédiction** : quel nom
   y lirez-vous, et que désigne-t-il ? Écrivez-le, puis lancez `git remote -v` et `git branch -vv`,
   et collez les deux sorties dans `journal.md` : la seconde tranche.
4. Essayez l'autre protocole : ajoutez un second remote dans celui que vous n'avez pas utilisé
   (`git remote add https-origin …` si vous avez cloné en SSH, `ssh-origin` sinon). Relancez
   `git remote -v` et vérifiez qu'il affiche quatre lignes, deux remotes.

**Le trajet aller-retour**

5. Créez un `README.md` (deux lignes : le nom du projet, votre nom), commitez, poussez. Vérifiez
   sur GitHub que le commit y est.
6. Depuis l'interface GitHub, modifiez ce `README.md` et commitez **en ligne**. Votre dépôt local
   est maintenant en retard.
7. **Prédiction** : **avant** de lancer `git pull`, écrivez dans `journal.md`, avec l'heure, ce que
   vous prévoyez : avance rapide, commit de fusion, ou conflit ? Puis lancez-le et collez sa sortie.
   Si elle dément votre prédiction, notez l'écart en une phrase.
8. Faites une seconde modification en ligne sur GitHub. **Prédiction** : après un `git fetch`
   seul, sur quelle référence sera le nouveau commit, et sur laquelle ne sera-t-il pas encore ?
   Écrivez-le, lancez `git fetch`, puis collez `git log --oneline --all --graph` : il tranche.

### Approfondissement

**Republier sans écraser un collègue**

Pour voir `--force-with-lease` refuser, il faut deux développeurs. Vous allez jouer les deux, avec
deux copies du même dépôt : **A**, votre dépôt de travail, et **B**, un second clone.

9. Clonez votre dépôt une seconde fois, dans un autre dossier :
   `git clone <url-du-dépôt> demo-git-B`. Désormais, chaque consigne dit sur quel poste la taper.
10. **A** : modifiez `README.md`, commitez (appelons ce commit X), poussez. **B** : `git pull`.
11. **A** : le message de X est mauvais ; corrigez-le avec `git commit --amend`, puis tentez
    `git push`. Copiez dans `journal.md` le message de rejet **verbatim**.
12. Pendant que A hésite, **B** crée `IDEES.md`, le commite (ce commit s'appelle B1) et le pousse.
13. **A** : avant de la lancer, écrivez dans `journal.md`, avec l'heure, ce que va faire
    `git push --force-with-lease` : publier X' et effacer B1, ou refuser ? Lancez-la, puis copiez
    la réponse de Git verbatim.

    Une fois la réponse copiée, voici l'état des références au moment où vous avez lancé la
    commande :

    ```text
    GitHub    main        : ... -- X -- B1     B1 vient d'être poussé par B

    poste A   main        : ... -- X'          X amendé, jamais publié
              origin/main : ... -- X           ce que A a vu à son dernier échange
    ```

    `origin/main` n'est pas GitHub : c'est le souvenir que A garde de GitHub, mis à jour seulement
    par `push`, `fetch` et `pull`. Le « bail » de `--force-with-lease`, c'est ce souvenir : Git
    compare `origin/main` à ce qu'il trouve sur GitHub, et refuse s'ils diffèrent.

14. **A** : `git fetch`, puis `git log --oneline --graph --all`. Sans la lancer, notez en une ligne
    ce que deviendrait B1 si vous relanciez maintenant `git push --force-with-lease`.
15. **A** : `git rebase origin/main`, puis `git push`. Collez dans `journal.md` ce que Git dit de
    votre commit amendé, et la réponse du `push`. Votre correction de message n'a pas survécu :
    notez à quelle étape il fallait la faire.

**Issues et traçabilité**

16. Ouvrez une Issue sur votre dépôt : un titre clair, deux lignes de description, un label (celui
    qui convient parmi ceux que GitHub crée d'office, `documentation` par exemple) et un milestone
    que vous créez, « TP 05 ».
17. Faites un commit dont le message contient `Closes #1`, poussez. Vérifiez que l'Issue s'est
    fermée seule et qu'elle affiche le commit.
18. Ouvrez ce commit sur GitHub : son message affiche `#1` en lien. Collez dans `journal.md`
    l'URL du commit et celle de l'Issue.

<details>
<summary>Indice — le push de l'étape 2 est refusé avec « Permission denied (publickey) »</summary>

La clé n'est pas connue de GitHub, ou l'agent SSH ne la charge pas. `ssh -T git@github.com`
affiche à qui GitHub vous reconnaît : commencez par là plutôt que par recréer une clé.
</details>

## Livrables

- L'URL du dépôt GitHub, déposée sur l'espace que je vous indique :
  - socle : le commit du `README.md` (étape 5) et celui fait en ligne (étape 6) ;
  - approfondissement : au moins cinq commits, le commit B1 de l'étape 12 intact, et une Issue
    fermée par un commit, avec son label et son milestone.
- `journal.md`, commité à la racine du dépôt :
  - socle : votre prédiction et les deux sorties de l'étape 3 ; votre prédiction datée et la
    sortie de `git pull` (étape 7) ; votre prédiction et le graphe de l'étape 8 ;
  - approfondissement : les deux messages verbatim des étapes 11 et 13, votre prédiction datée de
    l'étape 13, le sort de B1 (étape 14), les sorties et l'étape de l'`amend` (étape 15), les deux
    URL de l'étape 18.

**Terminé quand**, pour le socle : après un `git pull`, `git status` indique
`Your branch is up to date with 'origin/main'`, et votre poste affiche la même empreinte de tête
que GitHub.

Pour l'approfondissement : la même chose sur A comme sur B.

## Pour aller plus loin (optionnel)

- Invitez un collègue comme collaborateur et demandez-lui de cloner : que voit-il de votre
  historique ? Voit-il le commit X' ?
- `git push --dry-run` : lisez ce qu'il annonce avant de publier pour de bon.
