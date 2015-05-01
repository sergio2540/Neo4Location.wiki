# Installing Neo4Location in Windows 

1. [Download Neo4j](http://neo4j.com/download-thanks/?edition=community&release=2.2.0&architecture=x32)
2. Extract ```.zip```
3. Add [neo4location.jar](https://github.com/sergio2540/Neo4Location/raw/master/neo4location.jar) and [Neo4j Spatial](https://github.com/neo4j-contrib/m2/blob/master/releases/org/neo4j/neo4j-spatial/0.14-neo4j-2.2.0/neo4j-spatial-0.14-neo4j-2.2.0-server-plugin.zip?raw=true) to ```neo4j-community-2.2.0\plugins```
4. Add line ```org.neo4j.server.thirdparty_jaxrs_classes=org.neo4location.server.plugins=/neo4location``` to file ```neo4j-community-2.2.0\conf\neo4j-server.properties```
5. Run neo4j
```shell
cd ./neo4j-community-2.2.0/bin/
Neo4j.bat
```

# Installing Neo4Location in Linux 

1. [Download Neo4j](http://neo4j.com/download-thanks/?edition=community&release=2.2.0&flavour=unix)
2. ```tar -xvzf neo4j-community-2.2.0-unix.tar.gz```
3. Add [neo4location.jar](https://github.com/sergio2540/Neo4Location/raw/master/neo4location.jar) and [Neo4j Spatial](https://github.com/neo4j-contrib/m2/blob/master/releases/org/neo4j/neo4j-spatial/0.14-neo4j-2.2.0/neo4j-spatial-0.14-neo4j-2.2.0-server-plugin.zip?raw=true) to ```neo4j-community-2.2.0/plugins```
4. Add line ```org.neo4j.server.thirdparty_jaxrs_classes=org.neo4location.server.plugins=/neo4location``` to file ```neo4j-community-2.2.0/conf\neo4j-server.properties```
5. Run neo4j
```shell
cd ./neo4j-community-2.2.0/bin/
neo4j start
```

#Auth

##Default Login

username: neo4j

password: neo4j

##REST API
Requests should include an Authorization header, with a value of Basic <payload>, where "payload" is a base64 encoded string of "username:password"

##Disabling auth
Replace ```dbms.security.auth_enabled=true``` with ```dbms.security.auth_enabled=false``` in file ```neo4j-community-2.2.0\conf\neo4j-server.properties```

#API

##Create trajectories

```shell 
curl -X POST -H "Content-Type: application/json" -d @examples/create-3-5-10.json -k https://localhost:7473/neo4location/trajectories
```

##Get all trajectories
```shell 
curl -X GET -H "Content-Type: application/json" -k https://localhost:7473/neo4location/trajectories
```

##Get all trajectores from user 000
```shell 
curl -X GET -H "Content-Type: application/json" -k "https://localhost:7473/neo4location/trajectories?username=000"
```

##Get trajectores Bbox and Timestamp range
```shell 
curl -X GET -H "Content-Type: application/json" -k "https://localhost:7473/neo4location/trajectories?lat=lat1&lon=lon1&lat=lat2&lon=lon2&timestamp=2000&timestamp=3000"
```

##Get n most Trajectories:
```shell 
curl -X GET -H "Content-Type: application/json" -k "https://localhost:7473/neo4location/trajectories?lat=20&lat=50&lon=80&lon=23&lat=20&lat=50&lon=80&lon=23&sum=indegree &limit=k"
```

##Get filtering Trajectories:
```shell 
curl -X GET -H "Content-Type: application/json" -k "https://localhost:7473/neo4location/trajectories?username=000&skip=2&limit=5"
```
