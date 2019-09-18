### 组织你的代码
Cullinan不要求使用任何特殊的代码结构，不过，遵循以下的一些最佳实践还是挺有帮助的。

## 查找主要应用程序类
通常建议将应用的main类放到其他类所在包的顶层(root package)，这样其实是隐式地定义了一个基础的py文件搜索路径，以搜索某些特定的注解方法（比如`@get_api`,`@post_api`等） 。例如，如果你正在编写一个Cullinan Web应用，Cullinan将搜索**application.run()**所在包下的所有实体。

下面是一个典型的结构:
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
**application.py**将声明main方法。
```
from cullinan import application


def main():
    application.run()


if __name__ == '__main__':
    main()

```