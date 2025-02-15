Welcome to the guide-testcontainers wiki!

Start the DB.

```
$ docker run --name postgres-container --rm -p 5432:5432 -d postgres-sample
```

Start the app with `devc`, not `dev`. (Question: Why `dev` does not work??)

```
$ mvn liberty:devc \
    -DcontainerRunOpts="-e DB_HOSTNAME=172.17.0.2" \
    -DserverStartTimeout=240
```

Try it. Note that `inventory` is the context root.

```
$ curl http://localhost:9080/inventory/api/systems
[]
```

![image](https://github.com/user-attachments/assets/6e80af42-1d7d-4951-9c42-2914a734f5d1)

