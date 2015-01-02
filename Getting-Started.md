1. Get LuMongo
 * Download from [Releases](https://github.com/lumongo/lumongo/releases) and extract
   * OR
 * [[Compile From Source]]
2. [Setup MongoDB](http://docs.mongodb.org/manual/tutorial/)
3. Create Cluster
  1. Edit mongo.properties and cluster.properties if needed
  2. bash clusteradmin.sh --command createCluster --mongoConfig mongo.properties --clusterConfig cluster.properties
4. Register a Node
  1. Edit node.properties if needed
  1. bash clusteradmin.sh --command registerNode --mongoConfig mongo.properties --nodeConfig node.properties
5. Start LuMongo
  1. bash startnode.sh --mongoConfig mongo.properties