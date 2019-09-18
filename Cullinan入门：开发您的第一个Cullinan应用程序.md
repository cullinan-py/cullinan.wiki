本节介绍如何开发一个简单的“Hello World！”Web应用程序，该应用程序重点介绍Cullinan的一些主要功能。

在开始前，请打开终端并运行以下命令以确保您已安装了Python的有效版本：
```
$ python --version
>>>python 3.6.8
```
此示例需要在其自己的文件夹中创建。后续假定您已经创建了合适的文件夹，并且它是您当前的目录。

## 创建.env
我们需要先创建一个配置文件**.env**文件。本**.env**是用来构建项目的配置文件。打开您最喜欢的文本编辑器并添加以下内容：
```
//项目名称
PROJECT_NAME='projectname'
//端口号
SERVER_PORT=80
```
## 编写代码
为了完成我们的应用程序，我们需要创建一个Python文件。
```
from cullinan import application
from cullinan.controller import get_api
from cullinan.service import Service, service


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

尽管这里没有太多的代码，但还是有很多重要的部分，如：

### `@getapi`注解
我们的home方法的第一个注解是@get_api。通过Python反射自动构建类，它还原了Spring的构造型注释(stereotype annotation)，为阅读代码的人提供了线索，对于Cullinan来说，这个类扮演着特定的角色。在这种情况下，我们的类是一个Web @Controller，所以Cullinan在处理传入的Web请求时会考虑这个类。

### Service类
我们通过Service类来构建Cullinan的Service层，其内部含有一个Response类用于Controller的解析处理。

### “main”方法
我们的应用程序的最后一部分是该main方法。这只是一个遵循Python约定的应用程序入口点的标准方法。通过调用委托给Cullinan的**application.run()**。引导我们的应用程序启动Web服务器。

## 运行示例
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
如果您打开一个Web浏览器localhost，您应该看到以下输出：
```
hello world
```


## 接下来应该读什么
希望本节能为您提供一些Cullinan基础知识，并让您准备编写自己的应用程序。
下一个是第三部分“使用 Cullinan”