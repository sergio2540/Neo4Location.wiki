#POST
##Create trajectories

```shell 
curl -X POST -H "Content-Type: application/json" -d @examples/create-3-5-10.json -k https://localhost:7473/neo4location/trajectories
```

#GET

##All trajectories
```shell 
curl -X GET -H "Content-Type: application/json" -k https://localhost:7473/neo4location/trajectories
```

##All Trajectores from user 000
```shell 
curl -X GET -H "Content-Type: application/json" -k "https://localhost:7473/neo4location/trajectories?username=000"
```

##Trajectories with starting point inside a bbox
```shell 
curl -X GET -H "Content-Type: application/json" -k "https://localhost:7473/neo4location/trajectories?lat=lat1&lon=lon1&lat=lat2&lon=lon2"
```

##N most Trajectories:
```shell 
curl -X GET -H "Content-Type: application/json" -k "https://localhost:7473/neo4location/trajectories?lat=20&lat=50&lon=80&lon=23&lat=20&lat=50&lon=80&lon=23&sum=n.degree&orderBy=n.degree&limit=n"
```
neo4location/trajectories?username=u&skip=2&limit=5&sum=degree&orderBy=degree

##Filtering Trajectories:
```shell 
curl -X GET -H "Content-Type: application/json" -k "https://localhost:7473/neo4location/trajectories?username=000&skip=2&limit=5"
```
