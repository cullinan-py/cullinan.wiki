This section describes how to develop a simple "Hello World!" Web application that focuses on some of the main functions of Cullinan.

Before starting, please open a terminal and run the following command to ensure that you have installed a valid version of Python:
```
$ python --version
>>>python 3.6.8
```
This example needs to be created in its own folder. The following assumes that you have created the appropriate folder and it is your current directory.

## create**.env**file
We need to create a configuration file **.env** file first. This **.env** is the configuration file used to build the project. Open your favorite text editor and add the following:
```
//project name
PROJECT_NAME='projectname'
//port
SERVER_PORT=80
```
## Write code
In order to complete our application, we need to create a Python file.
```
from cullinan import application
from cullinan.controller import get_api
from cullinan.service import Service, service


@controller()
class TestController(object):
    @get_api(url=r'/', service='TestService')
    def get_test(self, service):
        service.test()
        return service.response


@service
class TestService(Service):
    def test(self):
        self.response.set_body("hello world")
        return self.response


def main():
    application.run()


if __name__ == '__main__':
    main()
```

Although there is not much code here, there are still many important parts, such as:

### `@getapi`Decorator
The first decorator of the 'home' method is @get_api. Handler Class are automatically constructed through Python reflection, which drawing lessons from the design in java spring. 

### Service
The Service layer of Cullinan is constructed through the Service class, which contains a Response class for the parsing and processing of the Controller.

### “main” function
The last part of the application is the main method. This is just a standard way to follow the Python conventions of application entry points. By calling the **application.run()** delegated to Cullinan. Guide our application to start the web server.

## Run example
```
|||||||||||||||||||||||||||||||||||||||||||||||||
|||                                           |||
|||     _____      _ _ _                      |||
|||    / ____|    | | (_)                     |||
|||   | |    _   _| | |_ _ __   __ _ _ __     |||
|||   | |   | | | | | | | '_ \ / _` | '_ \    |||
|||   | |___| |_| | | | | | | | (_| | | | |   |||
|||    \_____\__,_|_|_|_|_| |_|\__,_|_| |_|   |||
|||                                           |||
|||||||||||||||||||||||||||||||||||||||||||||||||
	|||
	|||	loading env...
	|||		└---scanning controller...
	|||			...
	|||		└---loading controller finish
	|||	
	|||	loading env finish
	|||	
	|||	server is starting 
	|||	port is 80 
```
If you open a web browser localhost, you should see the following output:
```
hello world
```


## Next
Through this article, I hope to provide you with some basic knowledge of Cullinan and prepare you to write your own applications.
Next is the third part "Using Cullinan"