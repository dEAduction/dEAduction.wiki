# Main project modules

* `dui` is in charge of the user interface, based on PySide2 (PyQt).

* `server` and `lean` are respectively the high-level and low-level interfaces with the Lean server.

* `mathobj` defines the class MathObject which stores mathematical objects, translate data from Lean into MathObject instances, and compute displayable versions of them.

* `action` translates the user's action on the user interface into Lean code.

* `coursedata` reads a Lean file and extracts a list of definitions, theorems and exercises from it.

* `pre_processing` convert a Lean file into a `.pkl` file that contains a version of each statement in terms of MathObjects, so that deaduction can print statements without calling to the Lean server.
