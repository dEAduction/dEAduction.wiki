A dEAduction session starts with the choice of a Lean file that contains the content of a "course". A course is essentially a structured list of Lean lemmas that are tagged as exercises, definitions and theorems. This Lean file is annotated with comments inside docstrings that starts with `/- dEAduction`. Statements and their annotations will be parsed by dEAduction to retrieve all the pertinent pieces of information.

* The course is structured according to namespaces. Namespaces must be announced by the `namespace`Lean keywords starting a new line. They can be followed by an annotation giving a pretty name  for the namespace, e.g.:

```
namespace set_theory -- Course title
/- dEAduction
Section
    Set Theory
-/
namespace unions_and_intersections -- section 1
-- no docstring: pretty name is not provided in the Lean file, and dEAduction will compute a pretty name from the Lean name
-- essentially by removing underscores

namespace complements -- section 2
/- dEAduction
Section
    Complementaires
-/
```

* Definitions are given in the form of an iff statement, and named using the `definition` namespace, i.e. they must be on a line that starts with `lemma definition.`. They can be given a pretty name as for namespace, e.g.:
```
lemma definition.intersection_deux  (A B : set X) (x : X) :  x ∈ A ∩ B ↔ ( x ∈ A ∧ x ∈ B) := 
iff.rfl
/- dEAduction
PrettyName
    Intersection de deux ensembles
-/
```

* Theorems are named using the `theorem` namespace, and can have a pretty name. Exercises are named using the `exercise` namespace.

* every data in the lean comments that are to be recollected by the parser must start with a line equal to `/- dEAduction`, followed by the name of the field alone on its line, followed by indented data. The next unindented line is either a new field name, or a `-/`indicating the end of data parsing.

* For every exercise, the conceiver of the course may specify a list of available logic buttons, proofs buttons, magic buttons, and statements that will appear in the corresponding windows. For this the following macros are available:
  * `$ALL `means all buttons (fields `Tools->Logic`, `Tools->ProofTechniques`, `Tools->Magic`)

  * `$UNTIL_NOW `means all statements prior to the exercise (fields `Tools->Definitions`, `Tools->Theorems`, `Tools->Exercises`, `Tools->Statements`)

  * The conceiver can build its own macros, e.g. in
```
/- dEAduction
$CLASSICAL_LOGIC
   cases
-/
```
  * List of buttons:
    * Logic:
`['negate', 'implicate', 'and', 'or', 'iff', 'forall', 'exists']`
    * ProofTechniques:
`['contradiction', 'cases', 'contrapose', 'choice']`