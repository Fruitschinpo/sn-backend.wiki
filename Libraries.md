### Third party tools
Here you can find information on what third party tools we use.

#### Add a tool to the project
All of the "imports" can be found in the [project.clj](https://github.com/Fruitschinpo/sn-backend/blob/master/project.clj) file under dependencies. Leiningen will then install all of the dependencies for you. Pretty neat.

It will look like this
```
:dependencies [[org.clojure/clojure "1.7.0"]
               [add tool here]
               [korma "0.4.2"]]
```

#### Our Tools
* [compojure](https://github.com/weavejester/compojure)
* [clojure/ring](https://github.com/ring-clojure/ring)
* [json-ring](https://github.com/ring-clojure/ring-json)
* [SQLKorma](http://sqlkorma.com/docs)
* [Dire](https://github.com/MichaelDrogalis/dire) 

The server uses [compojure](https://github.com/weavejester/compojure) for routing requests to the server. Additional information and usage can be found in the link. The routing is done in core.clj

For running the server on a port it uses [clojure/ring](https://github.com/ring-clojure/ring) We use the Jetty adapter and run it on port 3000. See the main function in core.clj

Creating json responses, we use [json-ring](https://github.com/ring-clojure/ring-json) This is setup in our handler, located in core.clj.

The database uses [SQLKorma](http://sqlkorma.com/docs) for creating queries to our database. The database is a MySQL using [MariaDB](https://mariadb.org/). We run it on port 3306. To change the database config edit it in the [db.clj](https://github.com/Fruitschinpo/sn-backend/blob/master/src/sn_backend/db.clj) file.

The [Dire](https://github.com/MichaelDrogalis/dire) library is for writing our error handling code. Simply put.