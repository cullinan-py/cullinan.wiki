## Method injection
You can modify methods (such as @`get_api`, `post_api`, etc.) provided by Cullinan to make it an interface. Inside Cullinan, a new Servlet class will be created and the incoming method information will be injected together with its designated Service class.
Here is an example:
```
from cullinan.controller import get_api, post_api
from cullinan.service import Service, service

class HomeController(object):

    @get_api(url='/', service='HomeService')
    def home_get(self, service):
        service.response.set_body('hello world')
        return service.response

     @post_api(url='/', service='HomeService')
     def home_post(self, service):
        service.response.set_body('hello world')
        return service.response
```

