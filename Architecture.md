# Main project modules

* `dui` is in charge of the user interface, based on PySide2 (PyQt).

* `server` and `lean` are respectively the high-level and low-level interfaces with the Lean server.

* `mathobj` defines the class MathObject which stores mathematical objects, translate data from Lean into MathObject instances, and compute displayable versions of them.

* `action` translates the user's action on the user interface into Lean code.

* `coursedata` reads a Lean file and extracts a list of definitions, theorems and exercises from it.