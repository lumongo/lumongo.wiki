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
## Creating an Index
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

**LuMongo supports indexes created from object annotations. For more info see section on Object Persistence.**

## Updating an Index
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

## Creating or Update an Index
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
The individual settings on IndexConfig are explained below:

```
defaultSearchField - The field that is searched if no field is given to a lucene query
defaultAnalyzer - The default analyzer for all fields not specified by a field config
fieldConfig - Overrides the default analyzer for a field
segmentFlushInterval - Indexes or deletes to segment before a flush is forced (default 1600)
segmentCommitInterval - Indexes or deletes to segment before a commit is forced (default 3200)
idleTimeWithoutCommit - Time without indexing before commit is        force in seconds (0 disables) (default 30)
applyUncommitedDeletes - Apply all deletes before search (default true)
blockCompression - Compresses indexing blocks stored to mongo (not recommended) (default false)
segmentQueryCacheSize - Number of queries cached at the segment level
segmentQueryCacheMaxAmount - Queries with more this this amount of documents returned are not cached

//The following are used in optimizing federation of segments.  The amount requested from each segment on a //query is (((amountRequestedByQuery / numberOfSegments) + minSegmentRequest) * requestFactor).
requestFactor - Use in calculation of request size for a segment (default 2.0)
minSegmentRequest - Added to the calculated request for a segment (default 2)
segmentTolerance - Difference in scores between segments tolerated before requesting full results (query request amount) from the segment (default 0.05)
```

These Analyzers are Available

```
KEYWORD - Field is searched as one token
LC_KEYWORD - Field is searched as one token in lowercase (case insenstive, use for wildcard searches)
WHITESPACE - Field is broken on spaces
LC_WHITESPACE - Field is broken on spaces and lowercased (case insenstive, use for wildcard searches)
STANDARD - Standard lucene analyzer (good for general full text)
STANDARD_FOLDING - Standard analyzer with ascii folding
STANDARD_NO_STOP - Standard lucene analyzer without english stop words
STANDARD_FOLDING_NO_STOP - Standard analyzer with ascii folding and no english stop words
NUMERIC_INT - Use to store Integers (numeric field)
NUMERIC_LONG - Use to store Longs (numeric field)
NUMERIC_FLOAT - Use to store Floats (numeric field)
NUMERIC_DOUBLE - Use to store Doubles (numeric field)
```

## Delete Index
```
lumongoWorkPool.deleteIndex(indexName);
```

## Storing / Indexing Documents

**LuMongo supports indexing and storing from object annotations. For more info see section on Object Persistence.**

### Text Document
```Java
IndexedDocBuilder docBuilder = new IndexedDocBuilder();
docBuilder.addField("issn", "1234-1234");
docBuilder.addField("title", "A really special title");
docBuilder.addFacet("issn", "1234-1234");
LMDoc indexedDoc = docBuilder.getIndexedDoc();

String xml = "...";

Store s = new Store("myDocumentId", "myTextIndex");
s.setIndexedDocument(indexedDoc);

ResultDocBuilder resultDocumentBuilder = new ResultDocBuilder();
resultDocumentBuilder.setDocument(xml);

//With compression false (default) the text is viewable from Mongo DB directly
//resultDocumentBuilder.setCompressed(true); 

//Optional metadata can be stored with any type of document
//resultDocumentBuilder.addMetaData("test1", "val1");
//resultDocumentBuilder.addMetaData("test2", "val2");

s.setResultDocument(resultDocumentBuilder); 

lumongoWorkPool.store(s);
```

### MongoDB/BSON Document
```Java
IndexedDocBuilder docBuilder = new IndexedDocBuilder();
docBuilder.addField("title", "Magic Java Beans");
docBuilder.addField("issn", "4321-4321");
docBuilder.addFacet("issn", "4321-4321");
LMDoc indexedDoc = docBuilder.getIndexedDoc();

DBObject dbObject = new BasicDBObject();
dbObject.put("someKey", "someValue");
dbObject.put("other key", "other value");

Store s = new Store("myId222", MY_INDEX_NAME);
s.setIndexedDocument(indexedDoc);
		
ResultDocBuilder resultDocumentBuilder = new ResultDocBuilder();
resultDocumentBuilder.setDocument(dbObject);
//With compression false the BSON is stored directly into Mongo and is useable
//externally.  This could be useful for things like Map-Reduce and the Aggregation Framework or just
//running queries
//resultDocumentBuilder.setCompressed(true);
s.setResultDocument(resultDocumentBuilder);
		
lumongoWorkPool.store(s);
```

### Binary Document
```Java
IndexedDocBuilder docBuilder = new IndexedDocBuilder();
docBuilder.addField("title", "Another great and special book");
docBuilder.addField("issn", "1111-1111");
docBuilder.addFacet("issn", "1111-1111");
LMDoc indexedDoc = docBuilder.getIndexedDoc();

byte[] bytes = ...;
Store s = new Store("myid333", "myIndexName");
s.setIndexedDocument(indexedDoc);
ResultDocBuilder resultDocumentBuilder = new ResultDocBuilder();
resultDocumentBuilder.setDocument(bytes);

lumongoWorkPool.store(s);
```

### Storing Associated Documents
```Java
String uniqueId = "myid123";
String indexName = MY_INDEX_NAME;
String filename = "myfile2";
		
AssociatedBuilder associatedBuilder = new AssociatedBuilder();
associatedBuilder.setFilename(filename);
associatedBuilder.setCompressed(false);
associatedBuilder.setDocument("Some Text3");
associatedBuilder.addMetaData("mydata", "myvalue2");
associatedBuilder.addMetaData("sometypeinfo", "text file2");
		
//can be part of the same store request as the document
Store s = new Store(uniqueId, indexName);

//multiple associated documented can be added at once
s.addAssociatedDocument(associatedBuilder);

lumongoWorkPool.store(s);
```

### Storing Large Associated Documents (Streaming)
```Java
String uniqueId = "myid333";
String filename = "myfilename";
String indexName = "myIndexName";
		
StoreLargeAssociated storeLargeAssociated = new StoreLargeAssociated(uniqueId, indexName, filename, new File("/tmp/myFile"));
		
lumongoWorkPool.storeLargeAssociated(storeLargeAssociated);
```

## Fetching Documents

### Fetch Document
```Java
FetchDocument fetchDocument = new FetchDocument("myid1111", "myIndexName");

FetchResult fetchResult = lumongoWorkPool.fetch(fetchDocument);

if (fetchResult.hasResultDocument()) {

    //can use these checks if document type is unknown
    if (fetchResult.isDocumentText()) {
        String text = fetchResult.getDocumentAsUtf8();
    }
    
    if (fetchResult.isDocumentBson()) {
         DBObject object = fetchResult.getDocumentAsBson();
    }    
   
    if (fetchResult.isDocumentBinary()) {
        byte[] bytes = fetchResult.getDocumentAsBytes();
    }

    //If metadata is stored with the document
    //Map<String, String> meta = fetchResult.getMeta();	
}
```


### Fetch All Associated
```Java

FetchAllAssociated fetchAssociated = new FetchAllAssociated("myid123", "myIndexName");

FetchResult fetchResult = lumongoWorkPool.fetch(fetchAssociated);

for (AssociatedResult ad : fetchResult.getAssociatedDocuments()) {
    //use correct function for document type
    String text = ad.getDocumentAsUtf8();
}
```

### Fetch Associated
```Java
FetchAssociated fetchAssociated = new FetchAssociated("myid123", "myIndexName",  "myfile2");

FetchResult fetchResult = lumongoWorkPool.fetch(fetchAssociated);

if (fetchResult.getAssociatedDocumentCount() != 0) {
	AssociatedResult ad = fetchResult.getAssociatedDocument(0);
        //use correct function for document type
	String text = ad.getDocumentAsUtf8();
}
```

### Fetch Large Associated (Streaming)
```Java
FetchLargeAssociated fetchLargeAssociated = new FetchLargeAssociated("myid333", "myIndexName", "myfilename", new File("/tmp/myFetchedFile"));
lumongoWorkPool.fetchLargeAssociated(fetchLargeAssociated);
```

## Querying

### Simple Query
```Java
int numberOfResults = 10;

String normalLuceneQuery = "issn:1234-1234 AND title:special";
Query query = new Query("myIndexName", normalLuceneQuery, numberOfResults);

//optionally set realtime to false for better performance under high indexing load
//this will prevent flushing segments become searching
//query.setRealTime(false);

QueryResult queryResult = lumongoWorkPool.query(query);

long totalHits = queryResult.getTotalHits();

System.out.println("Found <" + totalHits + "> hits");
for (ScoredResult sr : queryResult.getResults()) {
	System.out.println("Matching document <" + sr.getUniqueId() + "> with score <" + sr.getScore() + ">");
}
```

### Search Multiple Indexes
```Java
int numberOfResults = 10;

String normalLuceneQuery = "issn:4321-1234 AND title:java";
Query query = new Query(Arrays.asList("myIndexName", "myIndexName2"), normalLuceneQuery, numberOfResults);

//optionally set realtime to false for better performance under high indexing load
//this will prevent flushing segments become searching
//query.setRealTime(false);

QueryResult queryResult = lumongoWorkPool.query(query);

long totalHits = queryResult.getTotalHits();

System.out.println("Found <" + totalHits + "> hits");
for (ScoredResult sr : queryResult.getResults()) {
	System.out.println("Matching document <" + sr.getUniqueId() + "> with score <" + sr.getScore() + ">");
}
```

### Paging Query Results
```Java
Query query = new Query("myIndexName", "issn:1234-1234 AND title:special", 10);
		
QueryResult firstResult = lumongoWorkPool.query(query);
		
query.setLastResult(firstResult);
		
QueryResult secondResult = lumongoWorkPool.query(query);
```

### Sorting
```Java
Query query = new Query("myIndexName", "title:special", 10);
query.addFieldSort("issn", Direction.ASCENDING); //Field must be KEYWORD, LC_KEYWORD, or NUMERIC
QueryResult queryResult = lumongoWorkPool.query(query);
```

### Filter Queries (fq) and Query Fields (qf)
```Java
Query query = new Query("myIndexName", "cancer cure", numberOfResults);
query.addQueryField("abstract");
query.addQueryField("title");
query.addFilterQuery("title:special");
query.addFilterQuery("issn:1234-1234");
QueryResult queryResult = lumongoWorkPool.query(query);
```

### Requesting Facets
```Java
// Can set number of documents to return to 0 unless you want the documents
// at the same time

Query query = new Query(Arrays.asList("myIndexName", "myIndexName2"), "title:special", 0);
int maxFacets = 30;
query.addCountRequest(maxFacets, "issn");

QueryResult queryResult = lumongoWorkPool.query(query);
for (FacetCount fc : queryResult.getFacetCounts("issn")) {
	System.out.println("Facet <" + fc.getFacet() + "> with count <" + fc.getCount() + ">");
}
```

### Drilling Down Facets
```Java
Query query = new Query("myIndexName", "title:special", 0);
query.addDrillDown("issn", "1111-1111");
QueryResult queryResult = lumongoWorkPool.query(query);
for (FacetCount fc : queryResult.getFacetCounts("issn")) {
   System.out.println("Facet <" + fc.getFacet() + "> with count <" + fc.getCount() + ">");
}
```

## Deleting

### Delete From Index
```Java
//Deletes the document from the index but not any associated documents
DeleteFromIndex deleteFromIndex = new DeleteFromIndex("myid111", "myIndexName");
lumongoWorkPool.delete(deleteFromIndex);
```

### Delete Completely
```Java
//Deletes the result document, the index documents and all associated documents associated with an id
DeleteFull deleteFull = new DeleteFull("myid123", MY_INDEX_NAME);
lumongoWorkPool.delete(deleteFull);
```

### Delete Single Associated
```Java
//Removes a single associated document with the unique id and filename given
DeleteAssociated deleteAssociated = new DeleteAssociated("myid123", "myIndexName", "myfile2");
lumongoWorkPool.delete(deleteAssociated);
```

### Delete All Associated
```Java
DeleteAllAssociated deleteAllAssociated = new DeleteAllAssociated("myid123", "myIndexName");
lumongoWorkPool.delete(deleteAllAssociated);
```

## Other Operations

### Get Current Document Count for Index
```Java
GetNumberOfDocsResult result = lumongoWorkPool.getNumberOfDocs("myIndexName");
System.out.println(result.getNumberOfDocs());
```

### Get Fields for Index
```Java
GetFieldsResult result = lumongoWorkPool.getFields(new GetFields("myIndexName"));
System.out.println(result.getFieldNames());
```

#Get Terms for Field
```Java
GetTermsResult getTermsResult = lumongoWorkPool.getAllTerms(new GetAllTerms("myIndexName", "title"));
for (Term term : getTermsResult.getTerms()) {
   System.out.println(term.getValue() + ": " + term.getDocFreq());
}
```

#Get Cluster Members
```Java
GetMembersResult getMembersResult = lumongoWorkPool.getMembers();
for (LMMember member : getMembersResult.getMembers()) {
    System.out.println(member);
}
```

#Async API
Every Function has a Corresponding Async Version
```Java
Query query = new Query(MY_INDEX_NAME, "issn:1234-1234 AND title:special", 10);

ListenableFuture<QueryResult> resultFuture = lumongoWorkPool.queryAsync(query);

Futures.addCallback(resultFuture, new FutureCallback<QueryResult>() {

    @Override
    public void onSuccess(QueryResult explosion) {
	
    }

    @Override
    public void onFailure(Throwable thrown) {
	
    }
});
```


## Object Persistence / Mapping

### Annotated Object Example
```Java
@Settings(
    indexName = "wikipedia",
    numberOfSegments = 16,
    segmentFlushInterval = 1000,
    segmentCommitInterval = 6000
    )
public class Article {

    public Article() {

    }

    @UniqueId
    private String id;

    @Saved
    @Indexed(LMAnalyzer.STANDARD)
    private String title;

    @Saved
    @Indexed(LMAnalyzer.NUMERIC_INT)
    private Integer namespace;

    @DefaultSearch
    @Saved(compressed = true)
    @Indexed(LMAnalyzer.STANDARD)
    private String text;

    @Saved
    @Indexed(LMAnalyzer.NUMERIC_LONG)
    private Long revision;

    @Saved
    @Indexed(LMAnalyzer.NUMERIC_INT)
    private Integer userId;

    @Saved
    @Indexed(LMAnalyzer.STANDARD)
    private String user;

    @Saved
    @Indexed(LMAnalyzer.NUMERIC_LONG)
    private Date revisionDate;

    //Getters and Setters
    //....
}
```

### Creating Index for Annotated Class Example
```Java
Mapper<Article> mapper = new Mapper< Article >(Article.class);
lumongoWorkPool.createOrUpdateIndex(mapper.createOrUpdateIndex());
```

### Storing an Object
```Java
Article article = new Article();
...
Store store = mapper.createStore(article);
lumongoWorkPool.store(store);   
```

# Querying and Fetching
```Java
Query query = new Query("wikipedia", "title:a*", 10);
QueryResult queryResult = lumongoWorkPool.query(query);

BatchFetch batchFetch = new BatchFetch().addFetchDocumentsFromResults(queryResult);
BatchFetchResult bfr = lumongoWorkPool.batchFetch(batchFetch);

List<Article> articles = mapper.fromBatchFetchResult(bfr);
```

# Client Side Document Caching
```Java
int maxSize = 2000;
DocumentCache documentCache = new DocumentCache(lumongoWorkPool, maxSize);

Query query = new Query("wikipedia", "title:a*", 10);

//each query result from the query has a timestamp
QueryResult queryResult = lumongoWorkPool.query(query);

//the cache compares the timestamp of the query result with the one in the cache
BatchFetchResult batchFetchResult = documentCache.fetch(queryResult);

List< Article > articles = mapper.fromBatchFetchResult(batchFetchResult);
```

