Welcome to Decko wiki!

Decko is a decorator-based library designed for the following purposes

1. Make the creation of decorators simple and reduce boilerplate
2. Change the behavior of existing classes and function with minimal modifications
3. Manage the state
4. Provide a rich set of pre-made and tested decorators.


## Updates / News 

Self-contained decorators that can be used without creating a `Decko` instance is under development.

## Install

Install and update using [pip](https://pypi.org/project/pip/):

```shell
pip install -U decko
```

## Uninstall 

Uninstall using pip:

```shell
pip uninstall decko
```

## API Overview

Decko's API is divided into two main parts.

### 1. `decorators.py`: 

This provides a rich set of pre-built decorators that can be used immediately in your projects. 
The main decorator is called `deckorator`, a utility decorator for creating decorators. To demonstrate its power, 
the code below is a simple `timer()` decorator that measures the runtime of a function without using `deckorator`.

```python
import time

def timer(func):
    def inner(*args, **kwargs):
        start_time = time.time()
        output = func(*args, **kwargs)
        elapsed = time.time() - start_time
        print(f"Time elapsed: {elapsed}")
        return output

    return inner


if __name__ == "__main__":

    @timer
    def create_list(n):
        return list(range(n))

    create_list(1000000)
```  

Now, we will create the decorator using `deckorator`.

```python
from decko import deckorator
import time


@deckorator
def timer(wrapped_function,
          *args,
          **kwargs):
    start_time = time.time()
    output = wrapped_function(*args, **kwargs)
    elapsed = time.time() - start_time
    print(f"Time elapsed: {elapsed}")
    return output


if __name__ == "__main__":

    @timer
    def create_list(n):
        return list(range(n))

    create_list(1000000)
```

Note that the nested function is now gone. This helps reduce boilerplate when writing custom decorators. 
**But that's not all!**

`deckorator` makes it easy to create decorators that decorate functions and classes, and also accept arguments. 
Users can provide templates so that errors are thrown if the decorator is defined using more than or fewer arguments 
than what was specified. For example ...

```Python
from decko import deckorator
import time
import typing as t


@deckorator(t.Callable)
def timer(wrapped_function,
          # this is required by the "timer" decorator
          callback, # If not specified, we will set print as the default
          *args,
          **kwargs):
    start_time = time.time()
    output = wrapped_function(*args, **kwargs)
    elapsed = time.time() - start_time
    callback(f"Time elapsed: {elapsed}")
    return output

if __name__ == "__main__":

    @timer(print)
    def create_list(n):
        return list(range(n))

    create_list(1000000)
```

If we try to provide a non-callable object such as an int to the timer decorator, we will get an error, because `deckorator` 
performs type checking when creating the decorator by default. 

```python

if __name__ == "__main__":
    # Remember, our decorator only accepts callable objects ... 
    @timer(10)
    def create_list(n):
        return list(range(n))

    create_list(1000000)

------------------------------------ Console -------------------------------------

Traceback (most recent call last):
  File "..., line 21, in <module>
    @timer(10)
  File "...", line 228, in returned_obj
    raise TypeError(f"Passed invalid type: {type(decorator_arg)}. "
TypeError: Passed invalid type: <class 'int'>. Expected type: 'typing.Callable'
----------------------------------------------------------------------------------
```

### 2. Decko 

This class provides state management for decorators and allows users to track the statistics for decorators created using `decko` for extending and debugging purposes.

**Status**: This wiki will be updated periodically as new features are added.

**Updated on**: May 30/05/21