If you just want to run some code once during startup you can extend CraftBeerPi with custom Initializers


```
from modules import cbpi

@cbpi.initalizer()
def init(cbpi):
    ## YOUR CODE GOES HERE
    pass
```