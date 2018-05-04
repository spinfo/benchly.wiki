This describes how to setup a small environment consisting of:

* A Workbench server
* A Workbench coordinator with frontend
* A simulated S3 API endpoint (via [minio](https://minio.io))

## Setting up a Workbench server

Download the [Strings & Structures Workbench project](https://github.com/spinfo/stringsnstructures) and do a standard build:

```
git clone git@github.com:spinfo/stringsnstructures.git
cd stringsnstructures 
mvn clean package
```

Run the webserver on port `4568` using `/tmp/workbench.sqlite` as the database location. The `-n` option is a name that has to be unique for each instance connected to the workbench coordinator (that we will set up later.)

The environment variable `BENCHLY_SHARED_SECRET` is used to encrypt storage credentials between workbench server and coordinator without exposing the real credential to the applications user. A dummy value is used here.

```
export BENCHLY_SHARED_SECRET="a-shared-secret"
java -jar target/release/modulewebserver.jar -n workbench1 -p 4568 --db-file='/tmp/workbench.sqlite'
```

You should now get a 200 response with some JSON from:

```
curl localhost:4568/status
```

## Setting up the benchly coordinator

Download and do a standard build:

```




