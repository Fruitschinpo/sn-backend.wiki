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

Edit your apache config file. e.g /etc/apache2/httpd.conf.
Find your httpd.conf or apache.conf and edit it and add the proxy pass.

Then the ProxyPass in apache will look like this:
```
ProxyPass "/search/movie" "http://localhost:3000/search/movie"
ProxyPassReverse "/search/movie" "http://localhost:3000/search/movie"
```
The port 3000 is the one the server is running on. If you've changed it, make sure your ProxyPass has that port.

## I need to add error validation for my route. Where do I add it?
We use the Dire library to write our error management. 

**WE DO NOT WRITE ERROR CODE IN THE DB.CLJ FILE** 

That's since we wan't to keep our queries simple and sweet. The error management code will go in the specific file. For example,
in the [user.clj](https://github.com/Fruitschinpo/sn-backend/blob/master/src/sn_backend/user.clj)
has error validation if the user already exists. To see how you write your error checks, please consult the [Dire documentation](https://github.com/MichaelDrogalis/dire)

And don't forget to add an appropriate error code in your response code in core.clj. 
e.g
```
(defn create-user
  "Creates a user in the database, if the email is taken returns an error object. Refer to the user file to see what it contains."
  [req]
  (handle-request req user/register-user 400 201))
```
400 is a BAD REQUEST code, and 201 is CREATED code.