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
./gradlew bintrayUpload

https://dl.bintray.com/niqdev/maven/com/github/niqdev/rx-openwebnet/
```

VPN
```bash
netstat -rn

# vpn gateway - my ip address in VPN
# 192.168.1.89 - 192.168.1.87
# 192.168.1.89 - 192.168.1.86

sudo route -n add -host 192.168.1.41 192.168.1.89
```