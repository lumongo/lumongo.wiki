## Creating a Client

```Java
//Create the cluster configuration by adding cluster servers
LumongoPoolConfig lumongoPoolConfig = new LumongoPoolConfig();
lumongoPoolConfig.addMember("localhost");

//optional settings (default values shown)
lumongoPoolConfig.setDefaultRetries(0);//Number of attempts to try before throwing an exception
lumongoPoolConfig.setMaxConnections(8); //Maximum connections per server
lumongoPoolConfig.setMaxIdle(8); //Maximum idle connections per server
lumongoPoolConfig.setCompressedConnection(false); //Use this for WAN client connections
lumongoPoolConfig.setPoolName(null); //For logging purposes only, null gives default of lumongoPool-n
lumongoPoolConfig.setMemberUpdateEnabled(true); //Periodicly update the members of the cluster
lumongoPoolConfig.setMemberUpdateInterval(10000); //Interval to update the members in ms
lumongoPoolConfig.setRoutingEnabled(true); //enable routing indexing to the correct server, this only works if automatic member updating is enabled or it is periodically called manually.

//create the connection pool
LumongoWorkPool lumongoWorkPool = new LumongoWorkPool(lumongoPoolConfig);
```

## Updating Current Members (Optional)
```Java
lumongoWorkPool.updateMembers();
```
## Creating an index
```Java
String defaultSearchField = "title";
int numberOfSegments = 16;
String uniqueIdField = "uid";

IndexConfig indexConfig = new IndexConfig(defaultSearchField);
indexConfig.setDefaultAnalyzer(LMAnalyzer.KEYWORD); //The default analyzer is used on any field that is not explicitly defined
indexConfig.setFieldAnalyzer("title", LMAnalyzer.STANDARD);
indexConfig.setFieldAnalyzer("issn", LMAnalyzer.LC_KEYWORD);
indexConfig.setFieldAnalyzer("an", LMAnalyzer.NUMERIC_INT);

CreateIndex createIndex = new CreateIndex("myIndexName", numberOfSegments, uniqueIdField, indexConfig);
createIndex.setFaceted(true);
lumongoWorkPool.createIndex(createIndex);
```
The number of segments, unique id field, and faceting cannot be changed for the index once the index is created. Set number of segments to greater or equal to the maximum number of servers possible in the cluster.

**LuMongo supports indexes created from update object annotations. For more info see section on Object Persistence.**

## Updating an index
```Java
String defaultSearchField = "abstract";
IndexConfig indexConfig = new IndexConfig(defaultSearchField);
indexConfig.setDefaultAnalyzer(LMAnalyzer.LC_KEYWORD);
indexConfig.setFieldAnalyzer("title", LMAnalyzer.STANDARD);
indexConfig.setFieldAnalyzer("issn", LMAnalyzer.LC_KEYWORD);
indexConfig.setFieldAnalyzer("an", LMAnalyzer.NUMERIC_INT);
indexConfig.setFieldAnalyzer("abstract", LMAnalyzer.STANDARD);

UpdateIndex updateIndex = new UpdateIndex("myIndexName", indexConfig);
lumongoWorkPool.updateIndex(updateIndex);
```

**Changing or adding analyzers for fields that are already indexed may require re-indexing for desired results.**

## Creating or Update an index
```Java
String defaultSearchField = "abstract";
int numberOfSegments = 16;
String uniqueIdField = "uid";

IndexConfig indexConfig = new IndexConfig(defaultSearchField);
indexConfig.setDefaultAnalyzer(LMAnalyzer.LC_KEYWORD);
indexConfig.setFieldAnalyzer("title", LMAnalyzer.STANDARD);
indexConfig.setFieldAnalyzer("issn", LMAnalyzer.LC_KEYWORD);
indexConfig.setFieldAnalyzer("an", LMAnalyzer.NUMERIC_INT);
indexConfig.setFieldAnalyzer("abstract", LMAnalyzer.STANDARD);

CreateOrUpdateIndex createOrUpdateIndex = new CreateOrUpdateIndex(indexName, numberOfSegments, uniqueIdField, indexConfig);
createOrUpdateIndex.setFaceted(true);
CreateOrUpdateIndexResult result = lumongoWorkPool.createOrUpdateIndex(createOrUpdateIndex);
System.out.println(result.isNewIndex());
System.out.println(result.isUpdatedIndex());
```

**Note that an update cannot change the number of segments, the unique id field, or the faceting setting. and that changing or adding analyzers for fields that are already indexed may require re-indexing for desired results**

## Index Config Details

