## Where do I write database queries?
All database queries are written with SQLKorma. The file you write it in is [db.clj](https://github.com/Fruitschinpo/sn-backend/blob/master/src/sn_backend/db.clj)

## Where do I add routes in the server?
All our routes can be found in our handler function in [core.clj](https://github.com/Fruitschinpo/sn-backend/blob/master/src/sn_backend/core.clj#L46) The library that does the routing for us is Compojure.

## I added the route in the server, but my client can't access the route, why?
Make sure you've created a ProxyPass config for the route in your apache. 

Say you've created a "/search/movie" route:
```
(PUT "/search/movie" request
    (search-for-movie request))
```

Then the ProxyPass in apache will look like this:
```
ProxyPass "/search/movie" "http://localhost:3000/search/movie"
ProxyPassReverse "/search/movie" "http://localhost:3000/search/movie"
```
The port 3000 is the one the server is running on. If you've changed it, make sure your ProxyPass has that port.