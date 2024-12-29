This page describe the possible field names to provide metadata in Lean files, both for the course and for définitions, theorems and exercises.

# Course metadata
If course metadata are provided, they must be put before the first namespace or statement. They can be used to provide information on the course (e.g. title, author, etc.), and provide defaults values for statements metadata (e.g. list of available buttons or statements).
They can include the following (the order is unimportant):
```
/- dEAduction
Title
    < Course title. This is used by the course selector. >
Author
    < author's name >
Institution
    < course or author's institution. >
OpenQuestion
    < Set to "True" if the exercise is an open question: the user will be asked 
      to choose between proving the statement or its negation. Default is False.>
AvailableLogic
    < Set the default list of logic buttons that will be available for proving the exercises.
      Macro like ALL, NONE may be used. For instance,
    and or implicate
      will provide the three corresponding buttons, while
    ALL -negate
      will provide all logic buttons except the "negate" button.
      The current total (default) list is
                    ['forall', 'exists', 'implies''and', 'or', 'negate', 'iff', 'equal', 'map']. >
AvailableProof
    < Default list for Proof buttons. Current list is
                    ['use_proof_methods', 'new_object'] >
AvailableMagic
    < Default list for Magic buttons. Current list is
                    ['assumption'] >
AvailableExercises
    < List of exercises that will be available in the statements list during the proof.
      Exercises are designed by the last part of their names, following the "exercise" part.
      For instance, "intersection_inclus_ensemble" refers to declaration
      "lemma exercise.intersection_inclus_ensemble". Macro can be used, e.g. 
      NONE, UNTIL_NOW. For instance,
    UNTIL_NOW -intersection_inclus_ensemble
      will exclude exercise "intersection_inclus_ensemble" from the list for all exercises, while
    NONE
      indicates that previous exercises will not be used to prove a given exercise. >
Settings
    < setting field name, as in config.tom file > --> "string" / integer / true / false
  e. g. 
    functionality.calculator_available --> false
    others.Lean_request_method --> "normal"
Display
    < name of a Lean constant > --> < format >
  e. g. 
    prime --> (-1, " est premier")
    puissancede2 --> (-1, " est une puissance de 2")
-/
```
Note that fields like OpenQuestion, AvailableLogic, ... may be defined individually in the metadata of each exercise.

# Namespaces, Definitions, Theorems metadata
The only metadata field name is "PrettyName", which provides a name that will be used by d∃∀duction. If no PrettyName is provided then d∃∀duction will use the name of the namespace in LEAN, with capitalisation.

# Exercises metadata
Exercises metadata may use the keywords AvailableLogic, AvalableProof, AvailableMagic, AvailableExercises, AvailableDefintions, AvailableTheorems, AvailableStatements, OpenQuestion, Settings. Description is as for Course metadata. _The value of the field defined in an exercise metadata overwrites the course default value._ The 'Settings' field define config values at exercise initialisation, but user may change values via the Preferences button.

On top, one can use the following keywords:
```
PrettyName
    < Provides a name that will be used by d∃∀duction. If no PrettyName is provided then d∃∀duction will use the name of the namespace in LEAN, with capitalisation. >
Description
   < Text description of the statement. >
NegateStatement
   < "True" or "False" (default value): True indicates that the negation of the statement will be proved.
      This overwrites the OpenQuestion = True setting. >
```