Through this chapter, you will know how Cullinan interacts with the database.<br/>
Before operating the data, you first need to configure the database in .env. The specific content to be configured can be viewed in the configuration file in Application.<br/>
#### Note：
When using database-related functions, first we need to import the Conn class in cullinan.dao, which will be used to help you implement most of the content in the ORM.<br/>
Secondly, you need to import some basic data types in cullinan.dao to correspond to the data types in the database.<br/>
## Build the mapping class
Because of the characteristics of orm, we need to create a class to map the database table. If you want to show that this is a mapping class, then you need to let him inherit the Conn.Base class.<br/>
Next you can go to build the basic information of the table.<br/>
table`__tablename__ = "cullinantable"`<br/>
Set the field Field name = Column (field type, other attributes) Column represents that this variable is a field of the table<br/>
`id = Column(Integer, primary_key=True)`
```
from cullinan.dao import Conn
from cullinan.dao import Column, String, Integer


class CullinanTable(Conn.Base):
    __tablename__ = "cullinantable"
    __table_args__ = {"useexisting": True}

    id = Column(Integer, primary_key=True)
    username = Column(String(50))

    def __repr__(self):
        return """cullinantable(id=%d, username=%s)""" % (self.id, self.username)
```
Through the above code, we created a mapping class CullinanTable, he mapped the cullinantable table in the database, the table has two fields for id and username.
After constructing the mapping class, use the `Conn.save()` method to make it correspond to the table in the database. If the database contains a cullinantable table, the mapping is directly established. If the database does not contain a cullinantable table, the table will be generated in the database first, and then the mapping will be established.


## connect
```
session = Conn.conn()
```
By using the conn() method, you can connect to the database and create a session with the database.<br/>
Next, you can perform basic database operations through the session dialog.