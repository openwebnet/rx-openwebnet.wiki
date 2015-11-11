TODO Notes

```
gradle init --type java-library

mvn archetype:generate \
  -DgroupId=com.github.niqdev \
  -DartifactId=rx-openwebnet \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```

Bintray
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

Domotic system test
```bash
#client
echo *1*1*21## | nc 192.168.1.41 20000

#server
while true; do ((echo "*#*1##";) | nc -l 20000) done
```

### Demo
```
# run server (from bash)
while true; do ((echo "*#*1##";) | nc -l 20000) done

# run client
./gradlew runOpenWebNetExample
```

Frame example
```
request command
(turn-on) *1*1*21##
(turn-off) *1*0*21##
response command
(ACK) *#*1##

request status
(is-on) *#1*21##
response status
(off) *1*0*21##*#*1##
```