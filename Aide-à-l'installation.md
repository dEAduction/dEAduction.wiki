:warning: **Note introductive** La procédure est donnée pour les systèmes tournant sur
Mac/OS ou GNU/Linux, sur lesquels le logiciel est développé. Pour les
utilisateurs de windows, il faudra faire preuve d'un peu de patience !

# Installation de lean en utilisant `elan`
Pour gérer les versions de lean, le gestionnaire de version [elan](https://github.com/Kha/elan) est utilisé.
Pour l'installer, il faut suivre la procédure indiquée sur la page github (alternativement, voir [get started with Lean](https://leanprover-community.github.io/get_started.html#regular-install). Cela
consiste essentiellement à exécuter la commande :

```sh
curl https://raw.githubusercontent.com/Kha/elan/master/elan-init.sh -sSf | sh
```

Il faut ensuite vérifier que la ligne :

```
source $HOME/.elan/env
```

est bien présente dans le fichier `$HOME/.bashrc`.

# Clonage du dépot, installation environnement virtuel
## Clonage ou copie
Vous pouvez simplement [télécharger l'archive zip](https://github.com/dEAduction/dEAduction/archive/dev/stable_latest_version.zip)
et la décompresser. Cependant, pour pouvoir mettre à jour facilement, il est recommandé de cloner le dépôt :
* Installer Git :
  * Sous Mac, dans un Terminal, taper `git --version`pour vérifier si Git est installé (sinon, il proposera l'installation).
  * Sous Linux, tapez `apt-get install git-all`.
* Cloner le dépôt :
Dans un terminal ou une fenêtre Shell, tapez `git clone https://github.com/dEAduction/dEAduction.git`.

* Basculer sur la branche stable :
Toujours dans un terminal, placez-vous dans le répertoire dEAduction, et tapez 
```
git checkout dev/stable_latest_version
```

## Branches
La branche `master` contiendra les versions stables. _(Ne pas utiliser cette branche pour le moment)_ ; à la place, il est recommandé d'utiliser la branche [`dev/stable_latest_version`](https://github.com/dEAduction/dEAduction/tree/dev/stable_latest_version)
Pour les téméraires, la version de développement la plus avancée est [`dev/plug-in-dui`](https://github.com/dEAduction/dEAduction/tree/dev/plug-in-dui).

## Initialisation environnement virtuel
Après avoir cloné le dépot, la procédure recommandée est de créer un
environnement virtuel, et d'y installer les dépendances du projet. **Dans le
dossier du dépot**, le script `envconfig` permet d'automatiser ces opérations :

```sh
source envconfig
```

Ce qui crée l'environnement virtuel (si besoin), installe les différentes dépendances de développement du projet, et fournit quelques fonctions bash utilitaires. Pour info, sous certaines versions de MacOs il y a un problème avec les dernière version de Pyside2 ; dans ce cas, le logiciel peut tourner avec Python3.7, Pyside2 = 5.13.2 et Shiboken2 = 5.13.2.
Il est important de noter, que lors d'une session de développement, il faudra activer
l'environnement virtuel avec `source envconfig` avant de pouvoir
exécuter le programme. Dans des IDE comme PyCharm il est possible de spécifier
un environnement virtuel de configuration, le soin est laissé pour l'instant au
lecteur de faire ses recherches, mais cette page peut-être complétée au besoin.

### Téléchargement fichiers mathlib

Pour pouvoir utiliser lean, il faut importer une version compilée de la
mathlib.

Pour cela, il suffit de lancer le script `install_mathlib.sh` disponible dans
le dossier racine. Celui-ci récupère le numéro de révision de la mathlib
nécessaire dans le fichier `src/deaduction/leanpkg.toml`, télécharge l'archive
correspondante, et l'extrait dans `src/deaduction/share/mathlib`.

## Lancer le logiciel

Une fois le logiciel installé, on peut lancer l'interface de deaduction avec `python3 -m dui`, en ayant pris soin d'activer auparavant l'environnement virtuel. Comme fichier d'exercice, on peut choisir le fichier `src/tests/lean_files/courses/exercises_theorie_des_ensembles.lean` ou `src/tests/lean_files/courses/exercises_theorie_des_ensembles.pkl` qui correspond à la version précompilée.

## Pour compléter

* [Environnement de fonctionnement du serveur lean](https://leanprover-community.github.io/toolchain.html)
