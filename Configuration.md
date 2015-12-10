## Contents
1. [Database](#database)
2. [Server] (#server)

## Database

### Connect to database with CLI
```
mysql -u sortnight -p sortnight
```

### Create sortnight database
Once connected to the database server you can create the sortnight database:
```
CREATE DATABASE sortnight; 
USE sortnight;
```

### Create sortnight user in database
Once you have a sortnight database, and you're connected to the database server.

Then create a sortnight user and give it access to the database:
```
CREATE USER 'sortnight'@'localhost';
SET PASSWORD FOR 'sortnight'@'localhost' = PASSWORD('secret');
GRANT ALL ON sortnight.* TO 'sortnight'@'localhost';
```

The user name is: sortnight, and it's password is "secret".

You then need to add the database tables,relations and data. This is done by doing:
(While logged in as your sortnight user, mysql -u sortnight -p)
```
SOURCE file.sql (The source for the db.sql file in the backend project, if you ran mysql -u sortnight -p inside the directory you could then just type,
SOURCE db.sql)
```

### DB-Conf
Our database config looks like this:
```
(defdb ^{:dynamic false} db (mysql {:db "sortnight"
                       :user "sortnight"
                       :password "secret"
                       :host "localhost"
                       :port "3306"
                       :delimiters ""}))
```
Make sure your database has a sortnight user, with the password secret. And that your mysql server is running on port 3306. The defdb method is from SQLKorma.

Change the config in [db.clj](https://github.com/Fruitschinpo/sn-backend/blob/master/src/sn_backend/db.clj)

## Server
We use the Jetty adapter and run it on port 3000.

```
(defn -main 
  "Main method for the server, runs a jetty server on port 3000 with our app handler"  []
  (run-jetty #'app {:port 3000}))
```

Change the config in [core.clj](https://github.com/Fruitschinpo/sn-backend/blob/master/src/sn_backend/core.clj)