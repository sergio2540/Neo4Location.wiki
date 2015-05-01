# Installing Neo4Location in Windows 

1. [Download Neo4j](http://neo4j.com/download-thanks/?edition=community&release=2.2.1&architecture=x32)
2. Extract ```.zip```
3. Add [neo4location.jar](https://github.com/sergio2540/Neo4Location/raw/master/neo4location.jar) to ```neo4j-community-2.2.1\plugins```
4. Add line ```org.neo4j.server.thirdparty_jaxrs_classes=org.neo4location.server.plugins=/neo4location``` to file ```neo4j-community-2.2.1\conf\neo4j-server.properties```
5. Run neo4j
```shell
cd ./neo4j-community-2.2.1/bin/
Neo4j.bat
```

# Installing Neo4Location in Linux 

1. [Download Neo4j](http://neo4j.com/download-thanks/?edition=community&release=2.2.1&flavour=unix)
2. ```tar -xvzf neo4j-community-2.2.1-unix.tar.gz```
3. Add [neo4location.jar](https://github.com/sergio2540/Neo4Location/raw/master/neo4location.jar) to ```neo4j-community-2.2.1/plugins```
4. Add line ```org.neo4j.server.thirdparty_jaxrs_classes=org.neo4location.server.plugins=/neo4location``` to file ```neo4j-community-2.2.1/conf\neo4j-server.properties```
5. Run neo4j
```shell
cd ./neo4j-community-2.2.1/bin/
neo4j start
```

#Auth

##Default Login

username: neo4j

password: neo4j

##REST API
Requests should include an Authorization header, with a value of Basic <payload>, where "payload" is a base64 encoded string of "username:password"

##Disabling auth
Replace ```dbms.security.auth_enabled=true``` with ```dbms.security.auth_enabled=false``` in file ```neo4j-community-2.2.1\conf\neo4j-server.properties```

#API

##Create trajectories

```shell 
auth=$(echo "neo4j:neo4j"| base64)
curl -X POST -H "Authorization: Basic $auth" -H "Content-Type: application/json" -d examples/create-3-5-10.json -k https://localhost:7473/neo4location/trajectories
```


