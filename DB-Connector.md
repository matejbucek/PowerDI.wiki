# DB Connector
In SimpleFW, we have a Wrapper class, that wraps around the `PHP PDO` called `EntityManager`.

### Use of `EntityManager`
```yaml
properties:
   ...
   db:
      default:
         dsn: "mysql:host=localhost;dbname=MyDB"
         username: 
         password: 
services:
   ...
   EntityManager:
      class: SimpleFW\Database\EntityManager
      arguments: ["%db.default.dsn%", "%db.default.username%", "%db.default.password%"]
```

Because of the use of `PDO`, you can use variety of supported Database servers.