### Build your code
Cullinan does not require any special code structure, but it is helpful to follow some of the best practices below.

## About main function
It is usually recommended to put the entry file of the application on the top level of the package where other classes are located (root package). This actually implicitly defines a basic py file search path to search for certain specific modifiers (such as `@get_api` , `@post_api` etc.). For example, if you are writing a Cullinan web application, Cullinan will search for all entities in the package where **application.run()** is located.

Here is a typical structure:
```
com
 +- example
     +- myproject
         +- application.py
         |
         +- domain
         |   +- customer.py
         |   +- customerRepository.py
         |
         +- service
         |   +- customerService.py
         |
         +- web
             +- customerController.py
```
**application.py** will declare the main method.
```
from cullinan import application


def main():
    application.run()


if __name__ == '__main__':
    main()

```