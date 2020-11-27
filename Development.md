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

_ What follows is outdated _

## The ProofStatePO class

This class encodes mathematical objects and properties of the goal (context and target). The main features are the following. Let 
* `pfpo1` be an instance of the class, representing a function f: X -> Y;
* `pfpo2`be an instance representing the property H : a ∈ A ∩ (B ∪ C).
 Then:

* `pfpo1.lean_data["name"]`, `pfpo1.format_as_latex()`, `pfpo1.format_as_utf8()` are all equal to the string "f",
* `pfpo1.math_type.format_as_latex()` is the string "X \to Y", `pfpo1.math_type.format_as_utf8()` is the string "X → Y";

* `pfpo2.lean_data["name"]`, `pfpo1.format_as_latex()`, `pfpo1.format_as_utf8()` all equal the string "H" (which is essentially useless to dEAduction),
* `pfpo2.math_type.format_as_latex()` is the string "a \in A \cap (B \cup C)", `pfpo1.math_type.format_as_utf8()` is the string "a ∈ A ∩ (B ∪ C)".

Note that ProofStatePO inherits from the class PropObj; for instance `pfpo1.math_type`and `pfpo2.math_type` are instances of PropObj (more precisely of the child class `AnonymousPO`).


# Lean
## Lean vocabulary
At a given time of a proof, we are interested in a _goal_, which consists of
* a _local context_, which is a list of mathematical objects and mathematical properties (called _hypotheses_),
* a _target_, which is a property that we want to deduce from the local context.
(Unfortunately, the term "goal" is often used in place of "target").

On top of this current goal, there are other goals that must be solved to complete the whole proof. The list of all goals is called the _proof state_. Each time a the current goal is attained, it is replaced by the last goal of the proof state. When the proof state is empty, the proof is complete.

## Instructions sent to Lean by dEAduction

* when the user select a definition, there are two possibilites. Either the goal (or nothing) has been selected, and then dEAduction sends the instruction
```
defi <whole_name_of_definition>
```
where `<whole_name_of_definition>` is the name including the namespaces prefix (e.g. set_theory.unions_and_intersections.intersection_two`).
Or a property of the context has been selected, and then dEAduction sends
```
defi <whole_name_of_definition> at <hypothesis_name>
```
If several properties at selected at once then dEAduction sends as many instructions.

_TODO:_ the tactic `defi`should handle the case of two properties of the context with a single call, and also, if this fails, try to apply the definition to the conjunction of both properties (cf use with the definition of intersection).

* when the user selects a theorem: NOT IMPLEMENTED YET.

(to be completed)