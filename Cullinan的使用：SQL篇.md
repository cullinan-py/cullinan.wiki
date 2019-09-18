通过本章节，你将知道Cullinan如何与数据库互动。<br/>
在操作数据之前，首先需要在.env中进行数据库的相关配置。具体需要配置的内容在Application中的配置文件中可查看。<br/>
#### 注：
在使用数据库相关功能时，首先我们需要导入cullinan.dao中的Conn类，他将用于帮助你实现ORM中的大部分内容。<br/>
其次需要导入cullinan.dao中的一些基本数据类型，用来对应数据库中的数据类型。<br/>
## 构建映射类
因为orm的特性，我们需要创建一个类来映射数据库表，如果你想说明这是一个映射类，那么你需要让他继承Conn.Base类。<br/>
接下来你可以去构建表的基本信息。<br/>
表名`__tablename__ = "cullinantable"`<br/>
设置字段  字段名 = Column(字段类型, 其他属性)  Column代表这个变量是表的一个字段<br/>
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
通过上面这段代码，我们创建了一个映射类CullinanTable，他映射了数据库中的cullinantable表，该表有两个字段分别为id和username。
构建完映射类后，通过`Conn.save()`方法使其与数据库中的表相对应。如果数据库中包含cullinantable表的话，则直接建立映射，如果数据库中不包含cullinantable表，则会先在数据库中生成表，然后再建立映射。



## 数据库连接
```
session = Conn.conn()
```
通过使用conn()方法，你就可以连接到数据库，并且创建一个与数据库的对话（session）。<br/>
接下来你可以通过session对话来进行数据库的基本操作。
### 添加数据
在上面我们通过映射类创建了一个表cullinantable，你可以通过session来为该表添加数据。
我们需要先导入CullinanTable类，然后创建一个该映射类的对象，并赋予对象属性一定值。然后通过session.add()方法添加。
```
from cullinan.dao import Conn
from cullinan.data import CullinanTable

session = Conn.conn()
user1 = CullinanTable(id=1, username='user')
session.add(user1)
session.commit()
```
如果想添加多个对象，需要创建一个对象list，例如`[user1, user2, user3, user4]`然后通过session.addall()方法添加。并且在最后使用commit()执行。
```
session = Conn.conn()
user1 = CullinanTable(id=1, username='user1')
user2 = CullinanTable(id=2, username='user2')
user3 = CullinanTblae(id=3, usernmae='user3')
user4 = CullinanTable(id=4, username='user4')
list = [user1, user2, user3, user4]
session.addall(list)
session.commit()
```

### 查询数据
通过上面的方法添加完数据后，就可以通过查询方法来查看数据库中的数据。<br/>
通常情况下，使用`session.Query()`来查询表的数据。在使用该方法前，首先需要导入所查询表的映射类。然后使用`Query()`方法来查询，使用`filter()`来进行筛选<br/>
`Query()`相当于SQL语言中的`select`<br/>
`fileter()`相当于SQL语言中的`where`<br/>
```
from cullinan.data import CullinanTable
from cullinan.dao import Conn

session = Conn.conn
# select * from cullinantable;
for item in session.Query(CullinanTable).all():
    print(item)
    
# select username from cullinantable where id == 1;
for item in session.Query(CullinanTable.username).filter(CullinanTable.id == 1):
    print(item)
```

### 修改数据
在查询之后，也许我们需要对已有数据进行修改。首先我们需要先通过`Query()`找到需要修改的数据，然后只需要对他进行赋值，即可替换掉原来的值。假如我们要把CullinanTable表中id=1数据的username改成user5
```
for item in session.Query(CullinanTable).filter(CullinanTable.id == 1):
    item.username = 'user5'
```

### 删除数据
有时候，可能会想删除掉一些不需要的数据，修改数据也是需要先通过Query()查找到数据，然后执行delete()，最后commit()一下即可删除掉数据库中的数据。<br/>
有两种方式可以进行数据的删除。<br/>
第一种
```
#delete cullinantable where id == 1;
item = session.Query(CullinanTable).filter(CullinanTable.id == 1).delete()
session.commit()
```
第二种
```
item = session.Query(CullinanTable).filter(CullinanTable.id == 1).first()
session.delete(item)
session.commit()
```