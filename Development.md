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