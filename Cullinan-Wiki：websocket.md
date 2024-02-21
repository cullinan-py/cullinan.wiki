Through this chapter, you will understand how Cullinan creates a websocket interface.
#### Note: 
Before creating an interface, you first need to perform basic configurations such as server port configuration in .env. The specific content that needs to be configured can be viewed in the configuration file in Application.

## Build the websocket class
All the implementations of the TestWebsocket class will eventually be copied to a new websocketHandler of tornado, so the specific implementation method can be written by referring to tornado official documents

```python
from cullinan import application
from cullinan.service import Service, service
from cullinan.websocket import websocket


@websocket(url='/{id}')
class TestWebsocket:

    def open(self, params):
        print("Params:", params)
        resp = self.service['TestService'].test()
        self.write_message(resp)

    def on_message(self, message):
        print("copy：", message)
        self.write_message("123")

    def on_close(self):
        print("WebSocket is close")

    def check_origin(self, origin):
        return True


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