## Contents
1. [Database](#database)
2. [Server] (#server)

## Database
```
(defdb ^{:dynamic false} db (mysql {:db "sortnight"
                       :user "sortnight"
                       :password "secret"
                       :host "localhost"
                       :port "3306"
                       :delimiters ""}))
```
To change the database config edit it in the [db.clj](https://github.com/Fruitschinpo/sn-backend/blob/master/src/sn_backend/db.clj) file.

## Server
We use the Jetty adapter and run it on port 3000. See the main function in [core.clj](https://github.com/Fruitschinpo/sn-backend/blob/master/src/sn_backend/core.clj)