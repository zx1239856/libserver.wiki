## 代码结构

整体上我们采用了数据库-服务器-客户端(Database-Server-Client)的架构，它们之间分别通过SQL语句和json的方式形成连接并交换数据。

### 服务器端

![服务器端代码结构](https://github.com/zx1239856/libserver/blob/master/docs/img/Server.png)

### 客户端

![客户端代码结构](https://github.com/zx1239856/libserver/blob/master/docs/img/Client.png)