## 运行应用程序
运行Cullinan应用首先需要安装Cullinan包，具体操作在先前的[Culinan入门：安装Cullinan](https://repo.fnep-tech.com/Diamond/Cullinan/wiki/Culinan%E5%85%A5%E9%97%A8%EF%BC%9A%E5%AE%89%E8%A3%85Cullinan)有详细介绍。通过`python 入口(application)文件名.py`即可运行。
### 从IDE中运行
你可以从IDE中运行Cullinan应用，就像一个简单的Python应用，但首先需要导入项目并配置环境。例如PyCharm用户可以选择`file`菜单的`Open`。
### 通过命令行运行
通过`python 入口(application)文件名.py`即可运行。但注意由于Cullinan的扫描机制，命令行启动需要在根目录下运行以保证应用能够正确读取到`.env`配置文件。