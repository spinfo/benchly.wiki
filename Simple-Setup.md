This describes how to setup a small example environment consisting of:

* A Workbench server
* A Workbench coordinator with frontend
* A simulated S3 API endpoint (using [minio](https://minio.io))

## Workbench server

Download the [Strings & Structures Workbench project](https://github.com/spinfo/stringsnstructures) and do a standard build:

```
git clone git@github.com:spinfo/stringsnstructures.git
cd stringsnstructures 
mvn clean package
```

Run the webserver on port `4568` using `/tmp/workbench.sqlite` as the database location. The `-n` option is a name that has to be unique for each instance connected to the workbench coordinator (that we will set up later.)

```
export BENCHLY_SHARED_SECRET="dummy-shared-secret-for-testing"
java -jar target/release/modulewebserver.jar -n workbench1 -p 4568 --db-file='/tmp/workbench.sqlite'
```

The environment variable `BENCHLY_SHARED_SECRET` is used to encrypt storage credentials between workbench server and coordinator without exposing the real credential to the applications user.

You should now get a 200 response with some JSON from:

```
curl localhost:4568/status
```

## Frontend

Download [the frontend](https://github.com/spinfo/benchly-frontend), install dependencies and build:

```
git clone git@github.com:spinfo/benchly-frontend.git
npm install
npm run build
```

This mainly builds the files `dist/build.js` and `dist/build.js.map`. Together with `index.html` these are the only files necessary to serve the frontend. (Leave them in place for this example.)

## benchly coordinator

Download and do a standard build:

```
git clone git@github.com:spinfo/benchly.git
cd benchly
mvn clean package
```

Now run it using an sqlite database file and directly serve the frontend.

```
java -jar target/benchly.jar --jdbc-url="jdbc:sqlite:/tmp/benchly.sqlite" --frontend-path="../benchly-frontend"
```

Alternatively you may configure a mysql database and use an appropriate jdbc url for the connection. The frontend paramter may be omitted, e.g. if you wish to serve it via a separate web server.

You should now be able to navigate to [localhost:4567](localhost:4567).

## Minio storage

(To be continued)




