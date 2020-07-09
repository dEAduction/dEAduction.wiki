# Python
## Logging
The standard `logging` module is used in order to log various information through the software. First, the logging configuration must be set up using the `configure()` function found in [`deaduction.pylib.logger`](https://github.com/dEAduction/dEAduction/tree/master/src/deaduction/pylib/logger) module :
```python3
import deaduction.pylib.logger as logger
# ... #
if __name__ == "__main__":
    logger.configure()
     # ...
```

This has to be done only once for the program execution.

Next, the `logging` module can be used as usual :

```python
log  =  logging.getLogger("my logger")
log.debug("Debug")
log.info("Info")
log.warning("Warning")
log.error("Error")
log.critical("UNBELIEVABLE breaking error")
```


# Lean
## Format of dEAduction annotations in Lean files

A course in dEAduction is a list of exercises, together with some customisation of the actions windows (choice of the "logic buttons", list of definitions and theorems that will be accessible from the menu, choice of the definitions and theorems that will appears in the corresponding windows). A given course corresponds to a specific Lean file that contains Lean lemmas and dEAduction decorators in the comment part of the Lean file.

Example. Let's consider the following [test file](https://github.com/dEAduction/dEAduction-lean/blob/master/src/snippets/exercises/exercises_test.lean).

1. The parser also encounters lemmas whose names begin by "exercise.", and add them to the exercises list. For instance the first lemma is as follows:
```
lemma exercise.union_distributive_inter (X : Type) (A B C : set X) : A ∩ (B ∪ C)  = (A ∩ B) ∪ (A ∩ C) := 
/- dEAduction tags
Title  
    Intersection d'unions
Description 
    L'intersection est distributive par rapport à l'union
    et ça continue sur la ligne suivante
Tools->Logic
    STANDARD_LOGIC +Contradiction -Choix
    +Toto
Tools->Statements
    union, intersection
    Zorn
ExpectedVariables 
    X=3, A=1, B=1
-/
begin
    sorry
end    
```
The parser gets the title of the exercise, a description, the list of buttons that will be available in the windows (which is a sublist of the menu list), and indication concerning the number of variables of each type that will be useful to decide how to name the variables which will be created during the proof. The `\` character indicates that the field continue on the next line.
The buttons list may use macros, i.e.
```
@Buttons LOGIC = STANDARD_LOGIC +Contradiction -Choix \
+Toto
```
defines the buttons list for the logic window. The base list is given by the macro `STANDARD_LOGIC` which is defined beforehand in the file (to which the `Contradiction`button is added, and the `Choix`button is removed):
```
/-
@Macro STANDARD_LOGIC = ∀, ∃, →, ↔, ET, OU, NON, \
Absurde, Contraposée, Par_cas, Choix
-/
```

3. After parsing the exercises_test.lean file, the programm will parse definitions_test.lean, and extract the list for the definitions menu.
_(Alternatively, this could probably be obtained by a Lean tactic)_