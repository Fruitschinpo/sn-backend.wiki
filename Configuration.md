## Contents
1. [Database](#database)
2. [Server] (#server)

## Database

### Connect to database with CLI
```
mysql -u sortnight -p sortnight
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