Decko is the batteries-included extension of `deckorator`, providing state-management and built-in utilities for creating manageable decorator chains. Decko also makes event-driven programming easy via built-in decorator functions, allowing users to easily add hooks to class members so that users can add actions when member variables are updated.

## Getting Started 

To get started, first install decko via `pip`.

```shell
pip install -U decko
```

Afterwards, open up a python script and paste in the following code

```python
from src.decko import Decko

if __name__ == "__main__":

    # Create decko instance
    dk = Decko(__name__)

    # Attach a profiling function
    @dk.profile
    def create_list(n):
        return list(range(n))


    for i in range(20):
        create_list(100000)

    # print profiled result
    dk.print_profile()
```