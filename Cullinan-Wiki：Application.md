# Cullinan feature
This chapter will introduce Cullinan in depth and detail. By reading this section, you can understand the core features that need to be used and customized. If you are not prepared, you can read Cullinan's introduction and Cullinan's use chapters to have a good basic understanding of Cullinan.

## Application
Cullinan's Application class provides a shortcut to start the Cullinan application from the main() method. In most cases, you only need to delegate the task to the application.run static method:

```
def main(){
    application.run();
}
```
When the application starts, you should see something similar to the following:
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
    ||| loading env...
    |||     └---scanning controller...
    |||         ...
    |||     └---loading controller finish
    ||| 
    ||| loading env finish
    ||| 
    ||| server is starting 
    ||| port is 80 
```
By default, INFO-level log information will be displayed, including some related startup details, such as the proxy port of the startup application.

## env
The Cullinan application can be configured by configuring the `.env` file in the project root directory. You can configure the Cullinan application with the following parameters:

| Field name | Desc | Value |
| -------- | -------- | -------- |
| SERVER_PORT     | Application proxy port     | Such as 80, 8011 and other legal port numbers. Default 4080     |
| DB_TYPE     | ORM database type     | For example, `‘mysql’`,`‘sqlite’`. Default `‘mysql’`. etc. Note: If the application does not use ORM, you do not need to fill in this item     |
| DB_HOST     | ORM database address     | For example, `‘localhost’` etc. Note: If the application does not use ORM, you do not need to fill in this item     |
| DB_PASSWORD     | ORM database user password     | For example, `‘admin123’` etc. Note: If the application does not use ORM, you do not need to fill in this item     |
| DB_USERNAME     | ORM database user name     | For example, `‘admin’`, etc. Note: If the application does not use ORM, you do not need to fill in this field     |
| DB_NAME     | ORM database name     | For example, `‘webdatabase’` etc. Note: If the application does not use ORM, you do not need to fill in this     |
| DB_PORT     | ORM database port     | For example, `3306`, etc. Note: If the application does not use ORM, you do not need to fill in this item     |
| DB_CODING     | Encoding used in ORM database     | For example, `'utf8'`, etc. Note: If the application does not use ORM, you do not need to fill in this item     |

