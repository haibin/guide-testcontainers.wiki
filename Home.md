Welcome to the guide-testcontainers wiki!

Start the DB.

```
$ docker run --name postgres-container --rm -p 5432:5432 -d postgres-sample
```

Start the app with `devc`, not `dev`.

```
$ mvn liberty:devc \
    -DcontainerRunOpts="-e DB_HOSTNAME=172.17.0.2" \
    -DserverStartTimeout=240
```