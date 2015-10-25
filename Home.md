TODO Notes

```
gradle init --type java-library

mvn archetype:generate \
  -DgroupId=com.github.niqdev \
  -DartifactId=rx-openwebnet \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```

```
./gradlew
./gradlew bintrayUpload

https://dl.bintray.com/niqdev/maven/com/github/niqdev/rx-openwebnet/
```

```java
public class SimpleClient {

    private static final Logger log = LoggerFactory.getLogger(SimpleClient.class);

    public static void main(String[] args) {
        log.debug("send: {0}", args[0]);

        SocketClient client = new OpenWebNetClient(LOCALHOST, 20000);
        try {
            client.send(args[0]);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

```
# run server from command line
while true; do ((echo "ACK";) | nc -l 20000) done

# run client
./gradlew runSimpleClient

task runSimpleClient(type: JavaExec, dependsOn: classes) {
    main = 'com.reactive.socket.SimpleClient'
    args = "COMMAND".split().toList()
    classpath sourceSets.main.output.classesDir
    classpath configurations.runtime
}
```