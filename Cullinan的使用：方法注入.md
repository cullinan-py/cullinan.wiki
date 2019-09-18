## 方法注解
你可以通过Cullinan提供的方法注解修饰方法（如@`get_api`,`post_api`等）使得其成为一个接口。Cullinan内部将新建一个Servlet类并将传入方法信息与其指定的Service类一同注入。
下面是一个实例：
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

