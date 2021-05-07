The pojang framework is divided into the following sections

- decorators
- registering decorators

Each decorator can be decorated so that it runs either `before` or `after` the wrapping function is decorated. 


## Getting Started 

Getting started is simple: All one needs to do is import Pojang after installing. 
Note: Right now, the application is still under development. Once version 0.1 is released, it will be available via pip. 

```python
from pojang import Pojang

pj = Pojang(__name__)

@pj.stopwatch
def long_list(n):
    return list(range(n))

for i in range(20):
    long_list(1000000)

pj.analyze()

```