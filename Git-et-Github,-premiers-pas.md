# Tuto Git / GitHub

## Source principale

- <https://openclassrooms.com/fr/courses/5641721-utilisez-git-et-github-pour-vos-projets-de-developpement>

## Github, généralités

- github est une plateforme de dépôt

- github a des concurrents
  - gitlab
  - gitorious
  - sourceforge
  - framagit
  - bitbucket
  - ...

- mais github semble être le plus populaire (acheté par microsoft en 2018, tout comme vsCode)

## Installer Git sur Ubuntu 

source : <https://git-scm.com/download/linux>

- ajout de la source ppa
 
  ```bash
  sudo add-apt-repository ppa:git-core/ppa
  ```

- mise à jour des sources

  ```bash
  sudo apt update
  ```

- installation de Git

  ```bash
  sudo apt install git
  ```

## Configurer Git sur Ubuntu

> la configuration locale de `git` se trouve dans le fichier `~/.gitconfig`, que l'on édite en CLI via la commande `git config`

- mettre à jour le nom d'utilisateur (qui apparaitra dans les logs des commits) et l'email (identique a l'email de son compte GitHub)

  ```bash
  git config --global user.name "_mon_nom"
  git config --global user.email "gb.gentil@gmail.com"
  ```

  > ne pas oublier de mettre les `" "`

- Definir le nom de la branche principale par defaut

  ```bash
  git config --global init.defaultBranch main  
  ```
  
  > etait `master` avant aout 2020, devenu `main`

- activer la coloration des branches

  ```bash
  git config --global color.diff auto
  git config --global color.status auto
  git config --global color.branch auto
  ```

- choix de l'éditeur de texte (vim, nano, ou un autre avec une interface graphique)

  ```bash
  git config --global core.editor nano
  ```

- visualiser la configuration locale

  ```bash
  git config --list
  git config -l
  ```

### Exemple de fichier `~/.gitconfig`

```ini
[user]
	name = GuillaumeG
	email = guillaumeg.dev@gmail.com
[color]
	diff = auto
	status = auto
	branch = auto
[core]
	editor = nano
[init]
	defaultBranch = main
```

## Vocabulaire

Quelques mots de vocabulaire :
  - `init`        : initialiser
  - `stage`       : indexer
  - `commit`      : engager
  - `remote`      : a distance
  - `repository`  : dépôt
  - `branch`      : branche
  - `merge`       : fusionner
  - `checkout`    : consulter
  - `push`        : pousser
  - `pull`        : tirer
  - `stash`       : ranger
  - `request`     : demander
  - `fork`        : créer une copie d'un repository tiers vers un repository sur mon compte Github
  - `clone`       : cloner un repository distant en local
 

## Git : comment ça fonctionne ?

### Dépôt `local` / `remote`

- un dépôt c'est une copie du projet. Il peut-être local ou distant

- chaque personne qui travaille sur un meme projet possèdera un dépôt local (privé) qu'il faudra `commit` et `push` apres chaque modif

- dans chaque dépôt il y a le projet et l'historique des modif (qui, quand, comment, pourquoi,...)


- cloner un dépôt GitHub : cela signifie
  1. ouvrir GitHub

  1. trouver le projet sur lequel on souhaite travailler
      - <https://github.com/OpenClassrooms-Student-Center/ProjetOpenSource>

  1.  lier son git local avec le repo distant GitHub via le lien  http / ssh donné par GitHub
      
      ```bash
      # on a au préalable créer un dossier sur son PC et initialisé git dedans

      git remote add OC https://github.com/OpenClassrooms-Student-Center/ProjetOpenSource.git
      ```

      - `remote` permet de designer le repository distant a Git, il n'a qu'à suivre le lien `http://`
      - `add` pour ajouter
      - `OC` c'est l'alias du projet (facultatif) : on utilisera par la suite cet alias pour appeler son dépôt (on met ce qu'on veut)

  1. cloner le repository pointé à l'étape précédente
      
      ```bash
      git clone https://github.com/OpenClassrooms-Student-Center/ProjetOpenSource.git
      ```

      > une copie du repository distant de GitHub vient d'etre créer dans un nouveau dossier de mon projet :
      > 
      >`~/Codes/Git/OpenClassRoom_Tuto1/ProjetOpenSource`

  1. je peux changer le `Working Directory` du terminal pour agir sur mon nouveau projet
      
      ```bash
      cd ~/Codes/Git/OpenClassRoom_Tuto1/ProjetOpenSource
      ```

### Les `branch`

- un dépôt git possède au minimum une branche : `main` (anciennement `master`)

- une branche c'est un dossier virtuel de travail

- il est conseillé de créer une branche par fonctionnalité pour simplifier la gestion du versionning du projet

- je peux visualiser toutes les "branches" de mon projet

  ```bash
  git branch
  git branch -a
  ```

  - `*` indique la branche dans laquelle je me trouve actuellement, et sur laquelle les modifications vont agir

- je peux créer une branche

  ```bash
  git branch NOUVELLE_BRANCHE
  git checkout -b NOUVELLE_BRANCHE
  ```
  
  - la branche NOUVELLE_BRANCHE est créée localement, je peux l'envoyer sur github (sur le dépôt distant)

  ```bash
  git push -u origin NOUVELLE_BRANCHE
  ```

- je peux naviguer entre les branches

  ```bash
  git checkout NOUVELLE_BRANCHE
  ```

- je peux supprimer une branche

  - avec des modifications en cours

    ```bash
    git branch -D MA_BRANCHE
    ```

  - ou sans

    ```bash
    git branch -d MA_BRANCHE
    ```

### Les `commit`

- un commit est tout simplement un enregistrement de votre travail à un instant T sur la branche courante.

- apres un commit mon travail est sauvegardé en local et les modifications apportées sont renseignées dans l'historique

- la commande pour faire un commit doit contenir une description (succinte) de ce commit. C'est obligatoire
  
  ```bash
  git commit -m "_ma_description_de_ce_nouveau_bout_de_code"
  ```

### Les `merge`

- on dit que l'on ``merge` ou que l'on fusionne deux branches, exemple 
  1. je crée ma une nouvelle fonctionnalité sur la branche `dev`. 
  1. le code est maintenant finalisé et ne présente pas de bug, je souhaite donc intégrer cette fonctionnalité au code source principale présent sur la branche `main`
  1. je vais donc `merger` la branche `dev` sur la branche `main` => git va comparer tous les fichiers de ces deux branche, utiliser comme fichier de base la branche `main` et l'augmenter de toutes les différences trouvées sur la branche `dev`.
  1. il se peut que des conflits apparaissent, qu'il faut alors résoudre : cela consiste à choisir manuellement (à la place de git) quel bout de code je souhaite avoir sur mon fichier final.

### Exemple de procédure de `merge` : fusionner la branche `feat/`sur la branche `dev`

- source : <https://www.atlassian.com/fr/git/tutorials/using-branches/git-merge>

- se placer sur la branche `dev`

```bash
git checkout dev
```

- vérifier que l’on est sur la branche `dev`

```bash
git branch

# retour
* dev
  feat/
```

- // TODO : `fetch` à approfondir

```bash
git fetch
```

- mettre à jour la branche `dev` pour éviter les conflits ! (au cas ou un membre de l'équipe l'aurait faite évoluer et que le code de notre repo local ne soit pas à jour)

```bash
git pull
```

- fusionner la fonctionnalité (`feature`) sur `dev`

```bash
git merge feat/
```

-  met à jour le `remote` repo (envoyer le code sur github)

```bash
git push 
```

- supprime la branche qui vient d’être `merge` (en local)

```bash
git branch -d feat/ 
```

- supprime la branche qui vient d’être `merge` (en remote)

```bash
git push origin --delete nom/de-ma-branche-merge  
```

### Supprimer un `merge` malheureux sur la branche `main` (à condition que ce soit la dernière action effectuée) 

- se placer sur le branche `main`

```bash
git checkout main  
```

- supprimer le dernier commit sur la branche courante (en local)

```bash
git reset --hard HEAD^  
```

- mettre à jour le repo distant (sur github) 

```bash
git push --force origin main  
```

### Les `pull request` : 

- // TODO

### Cycle de vie des versions

- git gère les versions de vos travaux locaux à travers 3 zones locales majeures
  
  - le répertoire de travail local `working directory` : un dossier sur notre PC
  
  - l’index, ou *`stage`* : un espace virtuel intermédiaire sur lequel on enregistre une modification du code source de notre projet
  
  - le dépôt local `repository` : c'est un espace virtuel (interne à l'historique `.git` du projet) qui reçoit les `commit`. Un `commit` est une **confirmation** de l'enregistrement

  - la liste des modifications en cours peut-être visualisée : `git status`
    - tout ce qui est avant un `commit` => modifications qui ont été `add` ou non

  - la liste des `commit` : `git reflog` ou `git log` (moins complet)

## Exemple d'utilisation : 

### Initialiser mon premier projet

- ouvrir le terminal `ctrl + alt + T`

- creer un nouveau repertoire pour mon dépôt

  ```bash
  mkdir ~/MON_PROJET/
  ```

- se placer dans le bon `working directory`

  ```bash
  cd ~/MON_PROJET/
  ```

- initialiser Git (la commande doit être exécuté dans le dossier du projet !)

  ```bash
  git init
  ```

- creer mon premier fichier

  ```bash
  touch MON_FICHIER.PHP
  ```

> Git est maintenant initialisé dans mon dossier de projet, il surveillera en temps réel les modifications.

- ajouter `MON_FICHIER.PHP` a l'`index` (ou *`stage`*). L'`index` doit etre vue comme une boite virtuel contenant les fichiers que je veux `commit`.

  ```bash
  git add MON_FICHIER.PHP 
  git add .  # . c'est tout le contenu du dossier courant
  ```

- `commiter` le contenu de l'`index`

  ```bash
  git commit -m "_Un_texte_descriptif_obligatoire_si_il_est_ommis_Git_proposera_de_l'ajouter"
  ```

- creer une nouvelle branche

  ```bash
  git branch NEW_BRANCH
  ```

- se positionner dans la nouvelle branche

  ```bash
  git checkout NEW_BRANCH
  ```

### Récupérer un projet distant hébergé sur Github

- via SSH

  ```bash
  // TODO:
  ```

### Forker un repo sur GitHub

- Un fork est une copie d’un dépôt. Forker un dépôt permet d’expérimenter librement des modifications sans toucher au projet original.

  - sur GitHub aller sur la page du projet a forker
  - dans le coin en haut et à droite de la page, cliquez sur Fork
  - un nouveau repo vient d'etre cree sur mon compte perso
  - il ne reste plus qu'à le rapatriller sur son dépôt local (son PC) et commencer a travailler

### Envoyer un dépôt local vers le dépôt distant Github

- connecter un dépôt local (Git) au dépôt distant

  ```bash
  git remote add origin https://github.com/GoodByeGrumpy/OpenClassRoom_Git.git
  ```

- envoyer les commit d'une branche choisie (ici `main`) sur le dépôt distant

  ```bash
  git push origin main
  ```

- pour se connecter a GitHub via Git (ligne de commande) il faut activer un token sur GitHub
  wiki: 
  - <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token>
  - <https://github.com/settings/tokens/new>
  - pour activer la connexion via la ligne de commande il faut selectionner "repo"
  - > voir aussi la connection SSH


## Manipulations courantes

- afficher le journal des modifications (auteur, date, hash complet, message du `commit`)

  ```bash
  git log
  ```

  - afficher le HEAD complet (c'est l'historique qui contient les modifications de messages, les merges, les resets,...)

    ```bash
    git reflog
    ```

- pour savoir qui (et quand) a effectué chaque modification dans un fichier précis :

  ```bash
  git blame MON_FICHIER.txt
  ```

- afficher l'etat des modifications de la branche
    
    ```bash
    git status
    ```

- visualiser les différences suites à une modification d'un fichier

  ```bash
  git diff MON_FICHIER.php
  ```

- Ajouter un fichier au dernier commit
    
    ```bash
    git add MON_FICHIER.html
    git add .
    ```
- Faire un `commit`

  ```bash
  git commit -m "description du commit"
  ```

  - modifier la description du dernier commit : 
      
      ```bash
      git commit --amend -m "nouveau message de commit"
      ```

- Envoyer les `commit` locaux vers le dépôt distant (sur Github)

  ```bash
  git push
  ```

- récupérer les dernières modification d'un projet distant (vers son dépôt local)
    
    ```bash
    git pull
    ```

- afficher la liste des branches actives de mon dépôt local (il y a une `*` devant la branche active)
    
    ```bash
    git branch
    ```

  - pour voir la totalité des branches du dépôt remote
    ```bash
    git branch -a
    ```

- créer une branche 
    
    ```bash
    git branch MA_NOUVELLE_BRANCHE
    ```

  - créer une branche et se placer dessus
      
      ```bash
      git checkout -b MA_NOUVELLE_BRANCHE
      ```

- supprimer une branche 
  - vide ou sans modification en standby
    
    ```bash
    git branch -d BRANCHE_A_SUPPR
    ```

  - contenant des modifications non `commit` (supprime tout le contenu en même temps que la branche)
      
      ```bash
      git branch -D BRANCHE_A_SUPPR
      ```

- changer le nom d'une branche (se placer sur la branche concerné)
    
    ```bash
    git branch -M NOUVEAU_NOM
    ```

- fusionner deux branches
  - exemple : je fusionne `dev` sur `prod`
    - se placer sur la branche qui va recevoir la fusion
    
      ```bash
      git checkout prod
      ```

    - lancer le `merge` (= fusion)

      ```bash
      git merge dev
      ```

### Le `git reset`

`git reset` posssède trois mode d'action `soft`, `mixed` et `hard`. 

- `--hard`: permet de supprimer définitivement un commit (modifications incluses), il faut alors être bien certain de ce que l'on supprime car on ne pourra pas revenir en arrière.
  - `git reset COMMIT-SHA --hard` : permet de revenir au commit indiqué en supprimant toutes les actions ultérieurs à ce commit (visible dans l'arbre du HEAD), les modifications en cours seront aussi supprimées
  
- `--mixed`, permet de revenir juste après votre dernier commit ou le commit spécifié, sans supprimer vos modifications en cours. Permet aussi, dans le cas de fichiers indexés mais pas encore commités, de désindexer les fichiers.
  - `git reset HEAD~` effectue par défaut un `git reset --mixed HEAD~`

- `--soft`, permet de se placer sur un commit spécifique afin de voir le code à un instant donné, ou de créer une branche partant d'un ancien commit. Cette commande ne supprime aucun fichier, aucun commit, et ne crée pas de HEAD détaché.

> Lorsque l'on travail sur un projet commun, il est important de conserver tout l'historique des changements et donc de ne pas utiliser `git reset --hard`
>
> À la place, on utilsera un `git revert` (qui ne modifiera pas le HEAD ni le dernier commit mais viendra remettre la modification précédante en tête de l'historique: <https://user.oc-static.com/upload/2021/10/06/16334778030431_image19.jpg>)

- supprimer le dernier `commit` de la branche active (vérifier le git log pour être sur que c'est bien la dernière modification que l'on souhaite supprimer !)
  - Attention ! ça supprime le `commit` de l'historique AVEC ses modifications !

  ```bash
  git reset --hard HEAD^
  ```

- déplacer un `commit` vers la branche active

  ```bash
  # les # correspondent aux 8 premiers chiffre de mon commit (voir git log)
  git reset --hard ########  
  ```

### Le `git stash`

- déplacer l'`index`/*`stage`* d'une branche vers une autre
  - problème : j'ai `add` une modification sur la branche `main` au lieu de la branche `dev`
  - je suis sur la branche `main`. Je fait un `stash` pour mettre de côté l'index
    
    ```bash
    git stash
    ```

  - je me place ensuite sur la branche `dev` et je rappatrie le `stash`
    
    ```bash
    git stash apply
    ```
  
    - la modification est maintenant dans l'index de la branche `dev`

- dans le cas où l'on a plusieurs éléments dans le `stash`
  - `git stash list` : pour recuperer le numero
  - `git stash apply stash@{0}` : où 0 est le numéroe du stash à récupérer

## Suivre de bonnes règles de versionning en mode projet

- cette notice a été éditée lors de mon premier projet web en équipe : Find Me A Ref (dans le cadre de ma formation chez Oclock)
  - toutes les règles n'ont pas été scrupuleusement respectées mais dans l'ensemble, nous n'avons eu aucun problème de `merge` ou de perte de code au cours des quatres semaines qu'ont durées le projet.
  - le plus important selon moi est de bien respecter les règles suivantes :
    - chaque fonctionnalité, chaque correctif, chaque ajout de doc, chaque amélioration,... DOIT IMPÉRATIVEMENT être codé dans une branche spécifique (qui sera ensuite fusionnée à la branche `dev`) ET DEVRA être créée à partir de la dernière version de cette même branche `dev`
    - (penser à supprimer une branche lorsqu'elle a été `merge` pour simplifier la vision du travail en cours)
    - avoir une branche `dev` et une branche `main` bien distinst puis des branches annexes `feat/...`. La branche `dev` est la branche principale qui recevra toutes les fonctionnalités (qui seront ensuite débuggée / améliorées au besoin après des tests) et la branche `main` sera la branche utilisée en production (donc absolument clean de tout bug !)

- Source : <https://www.codeheroes.fr/2020/06/29/git-comment-nommer-ses-branches-et-ses-commits/>
- aller plus loin : <https://www.atlassian.com/git/tutorials/comparing-workflows>

### Notice utilisée lors du projet Find Me A Ref

- On ne code pas sur les branches principales

  - `main` : c’est la version définitive (sans bug si possible), le code qui sera utilisé pour la mise en prod. Une seule personne doit la gérer pour éviter les confusions

  - `dev` : c’est le code complet de l’App, c’est cette branche qui est chargée de centraliser tous les ajouts (`features`, `bugfix`, `chore`,...), de les tester (après le `merge`) et lorsque le code est correct, il est envoyé sur `main`

- On code sur les branches secondaires (seront mergées sur la branche DEV une fois qu’elles sont fonctionnelles)

  - feature : les features (= fonctionnalités). Chaque feature sera codé individuellement sur une branche (les fonctionnalités seront déduites des User Stories visible sur le Trello)
    - `feat/nom-de-fonctionnalité-en-kebab-case`
    - `feat/filter-match-by-date`
    - `feat/add-referee-authentication`
    - `feat/login-form`
  - bugfix : les bugs. Chaque bug (détecté sur la branche DEV, ou la branche MAIN) sera débuggé (=codé) individuellement sur une branche
    - `bugfix/nom-detail-du-correctif`
    - `bugfix/add-constraint-on-email-login-form`
  - chore : le nettoyage et la doc. C’est sur un branche de ce type que l’on s’occupera de faire du nettoyage (=factoriser le code, simplifier le code, améliorer le code d’une fonctionnalité,...) ou bien d’ajouter de la documentation qui n’aurait pas été finalisée lors de la création de la fonctionnalité
    - `chore/nom-de-l-action-effectuée`

- Quelques règles de bonne conduite

  - en anglais !
  - pas de majuscule, que des minuscules
  - pas de caractères spéciaux dans le nom d’une branche. Se limiter à : [0-9][a-z],
  - 50 caractères maxi par nom de branche (<https://www.charactercountonline.com/>)
  - minimiser le nombre de lignes de code par fonctionnalité. Rester simple pour éviter les conflits au moment de merger. Si le code devient très complexe avec de nombreux fichiers ajoutés/modifiés pour une fonctionnalité unique : réfléchir à diviser l’action en plusieurs fonctionnalités.

- Les noms de commits

  - en anglais !
  - faire un maximum de commits !
  - pas de majuscules, que des minuscules
  - pas de caractères spéciaux dans le nom d’une branche. Se limiter à : [0-9][a-z][():], pas de point final.
  - 50 caractères maxi par nom de commit : le nom des commits doit être bref, concis (<https://www.charactercountonline.com/>)
  - les verbes doivent être à l’impératif (add, update, change, remove,...)
    - `<type>(<scope>): <subject>`
    - `code(controller): add post's controller`
    - `docs(route): add swagger documentation`
    - `fix(controller): use the correct HTTP code`
    - `refactor(repository): remove deprecated method`
    - `refactor(service): add service to manage longitude and latitude` 
