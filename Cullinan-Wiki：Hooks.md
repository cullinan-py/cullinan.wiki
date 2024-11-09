In this chapter, you will learn how Cullinan uses hooks


Starting from version 0.56, you can use the set_hook method within various Hook classes in cullinan.hooks to customize certain common logic in the framework. The currently available hook classes include:
### 1. MissingHeaderHandlerHook：
MissingHeaderHandlerHook is used to modify the general logic for handling headers in request requests.
Here is the sample code:
```python
from cullinan.hooks import MissingHeaderHandlerHook

def missing_header_handler(request, header_name):
        print('modify it!')

MissingHeaderHandlerHook.set_hook(missing_header_handler)
```