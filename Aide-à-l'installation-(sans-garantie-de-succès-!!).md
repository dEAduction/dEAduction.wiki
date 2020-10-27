

* Commencer par installer Lean, en suivant les instructions ici :
https://leanprover-community.github.io/
Pour comprendre la suite, il peut être utile de lire aussi cette page plus technique concernant la façon dont sont gérés les chemins de fichiers et la mise à jour des dépendances :
https://leanprover-community.github.io/toolchain.html

* Cloner la version la plus stable de d∃∀duction, qui correspond en général à la branche `dev/plug_in_dui` :
https://github.com/dEAduction/dEAduction/tree/dev/plug-in-dui
Le mieux est d'utiliser git pour pouvoir mettre à jour régulièrement.

* Installer les packages Python nécessaires, cf https://github.com/dEAduction/dEAduction/blob/dev/plug-in-dui/requirements.txt
(Pour info, sous certaines versions de MacOs il y a un problème avec les derni!ère version de Pyside2 ; dans ce cas, le logiciel tourne aussi avec Python3.7, Pyside2 = 5.13.2 et Shiboken2 = 5.13.2).

* Ensuite, il reste à faire en sorte que Lean trouve les bons fichiers.
????

* Lancer le programme 
```
src/deaduction/dui/__main__.py
```
Puis choisir un fichier Lean au format adapté à d∃∀duction (cf https://github.com/dEAduction/dEAduction/wiki/d%E2%88%83%E2%88%80duction-format-for-Lean-files), par exemple
```
src/tests/lean_files/courses/exercises_theorie_des_ensembles.lean
```
On peut aussi choisir le fichier `.pkl`du même nom, qui est une version dans laquelle les énoncés ont tous été pré-compilés (ce qui permet par exemple l'affichage correct des info-bulles)