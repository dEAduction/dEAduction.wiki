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

Next, the `logging` module can be used as usual ([official tutorial](https://docs.python.org/3/howto/logging.html), [a shorter tutorial](https://www.machinelearningplus.com/python/python-logging-guide/)):

```python
log  =  logging.getLogger("my logger")
log.debug("Debug")
log.info("Info")
log.warning("Warning")
log.error("Error")
log.critical("UNBELIEVABLE breaking error")
```


# Lean
## Lean vocabulary
At a given time of a proof, we are interested in a _goal_, which consists of
* a _local context_, which is a list of mathematical objects and mathematical properties (called _hypotheses_),
* a _target_, which is a property that we want to deduce from the local context.
(Unfortunately, the term "goal" is often used in place of "target").

On top of this current goal, there are other goals that must be solved to complete the whole proof. The list of all goals is called the _proof state_. Each time a the current goal is attained, it is replaced by the last goal of the proof state. When the proof state is empty, the proof is complete.

## Format of dEAduction annotations in Lean files

dEAduction must be provided a Lean file that contains a list of exercises (a "course").

* The document must be structured into namespaces that will determined the sections displayed by dEAduction's menus.
The section name displayed in the menu is determined as follows. For each declaration of a namespace in the Lean file, the programme will look for the next docstring as in the following example:
```
namespace set_theory -- Course title
/- dEAduction
Section
    Set Theory
-/
----------------------------------------------
namespace unions_and_intersections -- section 1
/- dEAduction
Section
    Unions and intersections
-/
```
If no such dosctring is present then the name will be determined from the Lean namespace by changing "_" into " ".

* The lemmas whose name starts with "definition" will be added to the definitions menu. 

* The lemmas whose name starts with "theorem" will be added to the theorems menu.

* The lemmas whose name starts with "exercise" will be added to the exercises menu.

When proving an exercise, the statements of the definitions and theorems that are active in the Lean file may be applied by the user. This also holds for the statements of the previous exercises. The list is provided by Lean; here is an example of the list of all available definitions:
```
exercises_test.lean:97:4: information trace output
set_theory.complements.definition.complement_1
set_theory.complements.definition.complement
set_theory.unions_and_intersections.definition.intersection_quelconque
set_theory.unions_and_intersections.definition.union
set_theory.unions_and_intersections.definition.union_quelconque
set_theory.unions_and_intersections.definition.intersection_deux
set_theory.definition.egalite_ensembles
set_theory.complements.definition.complement_2
set_theory.definition.inclusion
```

* For each exercise the Lean file may contain informations according to the following format:

```
lemma exercise.union_distributive_inter (X : Type) (A B C : set X) : A ∩ (B ∪ C)  = (A ∩ B) ∪ (A ∩ C) := 
/- dEAduction
Title  
    Intersection d'unions
Description 
    L'intersection est distributive par rapport à l'union
    et ça continue sur la ligne suivante
Tools->Logic
    $STANDARD_LOGIC +Contradiction -Choix
    +Toto
Tools->Definitions
    union, intersection_deux
Tools->Theorems
    double_inclusion
ExpectedVariables 
    X=3, A=1, B=1
-/
```
The "Tools" information are used to decide what is displayed in the tools windows (more are available in the menus, and can be added to the window by the user). The "ExpectedVariables" info is used to determine how to name the new variables that will be created in the course of the proof. in the above example, "$STANDARD_LOGIC" is a macro which is previsouly defined in the file, by setting
```
/- dEAduction
$STANDARD_LOGIC 
    ∀, ∃, →, ↔, ET, OU, NON, 
    Absurde, Contraposée, Par_cas, Choix
-/
```


