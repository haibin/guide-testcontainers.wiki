# How to run

Start the DB.

```
$ docker run --name postgres-container --rm -p 5432:5432 -d postgres-sample
```

Start the app with `devc`, not `dev`. (Question: Why `dev` does not work??)

`devc` will start the app in a container and `dev` won't.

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

# DB

![image](https://github.com/user-attachments/assets/6e80af42-1d7d-4951-9c42-2914a734f5d1)

server.xml

```
    <library id="postgresql-library">
        <fileset dir="${shared.resource.dir}/" includes="*.jar" />
    </library>

    <dataSource id="DefaultDataSource" jndiName="jdbc/postgresql">
        <jdbcDriver libraryRef="postgresql-library" />
        <!-- tag::postgresProperties[] -->
        <properties.postgresql databaseName="${db.database}"
                               serverName="${db.hostname}"
                               portNumber="${db.portnum}"
                               user="${db.username}"
                               password="${db.password}"/>
        <!-- end::postgresProperties[] -->
    </dataSource>
```

pom.xml

```
<plugin>
    <groupId>io.openliberty.tools</groupId>
    <artifactId>liberty-maven-plugin</artifactId>
    <configuration>
        <copyDependencies>
            <dependencyGroup>
                <location>${project.build.directory}/liberty/wlp/usr/shared/resources</location>
                <dependency>
                    <groupId>org.postgresql</groupId>
                    <artifactId>postgresql</artifactId>
                </dependency>
            </dependencyGroup>
        </copyDependencies>
    </configuration>
    <version>3.11.2</version>
</plugin>
```

# Debug

By default, we should see the `System.out.println` on the console.

```
[INFO] [AUDIT   ] CWWKZ0003I: The application inventory updated in 0.299 seconds.
[INFO] === list contents
[INFO] === list contents
[INFO] Running maven-resources-plugin:resources
```

# Integration tests

Start the app and DB containers.

```
            postgresContainer.start();
            inventoryContainer.start();
```

## App container

What is `inventoryContainer`?

```
private static final String DB_HOST = "postgres";

private static LibertyContainer inventoryContainer = new LibertyContainer(invImage, httpPort, httpsPort)
              .withEnv("DB_HOSTNAME", DB_HOST)
              .withNetwork(network)
              .waitingFor(Wait.forHttp("/health/ready").forPort(httpPort))
              .withLogConsumer(
                new Slf4jLogConsumer(LoggerFactory.getLogger(LibertyContainer.class))
              );
```

What is `invImage`?

```
    private static ImageFromDockerfile invImage =
        new ImageFromDockerfile("inventory:1.0-SNAPSHOT")
              .withDockerfile(Paths.get("./Dockerfile"));
```

Without the DB, usually the `Dockerfile` needs to copy the code (war file, not source code) and the config.

```
COPY --chown=1001:0 src/main/liberty/config/ /config/
COPY --chown=1001:0 target/inventory.war /config/apps
```

With the DB, we will need to add the following.

```
RUN mvn dependency:copy \
        -Dartifact=org.postgresql:postgresql:42.7.2 \
        -DoutputDirectory=/work

COPY --chown=1001:0  --from=staging /work/postgresql-*.jar /opt/ol/wlp/usr/shared/resources/
```

## DB container

```
    private static ImageFromDockerfile postgresImage
        = new ImageFromDockerfile("postgres-sample")
              .withDockerfile(Paths.get("../postgres/Dockerfile"));

    private static GenericContainer<?> postgresContainer = new GenericContainer<>(postgresImage)
              .withNetwork(network)
              .withExposedPorts(DB_PORT)
              .withNetworkAliases(DB_HOST)
              .withLogConsumer(new Slf4jLogConsumer(logger));
```

## Rest client

Note that it does not use the `@RegisterRestClient` annotation. It creates manually once (in `@BeforeAll`) as below.

```
    private static SystemResourceClient createRestClient(String urlPath) {
        ClientBuilder builder = ResteasyClientBuilder.newBuilder();
        ResteasyClient client = (ResteasyClient) builder.build();
        ResteasyWebTarget target = client.target(UriBuilder.fromPath(urlPath));
        return target.proxy(SystemResourceClient.class);
    }
```

# CI

See `.github/workflows/test.yml` and `scripts/testApp.sh`


## App running in container (using Testcontainers)

```
docker pull -q icr.io/appcafe/open-liberty:kernel-slim-java11-openj9-ubi
mvn -ntp clean verify
```

## App running locally (not in container)

Start the DB.

```
cd ../postgres
docker build -t postgres-sample .
docker run --name postgres-container -p 5432:5432 -d postgres-sample
```

Steps:
* liberty:create
* liberty:install-feature
* liberty:deploy
* liberty:start
* failsafe:integration-test (Run the integration tests)
* liberty:stop
* failsafe:verify (Verify the test results)


```
cd ../finish
mvn -ntp \
    -Dhttp.keepAlive=false \
    -Dmaven.wagon.http.pool=false \
    -Dmaven.wagon.httpconnectionManager.ttlSeconds=120 \
    -q clean compile test-compile \
    liberty:create \
    liberty:install-feature \
    liberty:deploy
mvn -ntp liberty:start
mvn -ntp -Dhttp.keepAlive=false \
    -Dmaven.wagon.http.pool=false \
    -Dmaven.wagon.httpconnectionManager.ttlSeconds=120 \
    failsafe:integration-test liberty:stop
mvn -ntp failsafe:verify
```

Stop the DB.

```
docker stop postgres-container
docker rm postgres-container
```

# Docker

The `features.sh` script adds the requested XML snippets to enable Liberty features by using [featureUtility](https://openliberty.io/docs/latest/reference/command/featureUtility-commands.html). Because you’re starting with the kernel-slim image, which provides only the bare minimum server, the script reads your server.xml file to identify the required features and installs them into your Docker image.

The `configure.sh` script adds the requested server configurations, applies any interim fixes, and populates caches to optimize the runtime.

