For command line tools to create a cluster see [[Cluster Tutorial|Cluster]]

## Get Current Cluster Members
```Shell
bash indexadmin.sh --command getCurrentMembers
```

## Get Indexes
```Shell
bash indexadmin.sh --command getIndexes
```

## Get Index Document Count
```Shell
bash indexadmin.sh --command getCount --index myIndex'
```

## Get Fields Used By an Index
```Shell
bash indexadmin.sh --command getFields --index myIndex
```

## Clear Index
```Shell
bash indexadmin.sh --command clearIndex --index myIndex
```

## Delete Index
```Shell
bash indexadmin.sh --command deleteIndex --index myIndex
```

## Optimize Index (only recommended for content that is not frequently updated)
```Shell
bash indexadmin.sh --command optimize --index myIndex
```

## Search

### Basic Search
```Shell
bash search.sh --index someIndex --query "title:water" --amount 10
```

### Search without realtime (faster under load, but shows only changes since last commit)
```Shell
bash search.sh --index someIndex --query "title:water" --amount 10 --realTime false
```

## Fetch Document
```Shell
bash fetch.sh --uid someUniqueId > myOutput.file
```

## Associated Documents
### Store Associated Document (Uses rest interface to allow streaming of large documents)
```Shell
bash storeassociated.sh --uniqueId someUniqueId --fileName myAssociatedDocumentName
     --fileToStore /tmp/myFileToStore 
```

### Fetch Associated Document (Uses rest interface to allow streaming of large documents)
```Shell
bash fetchassociated.sh --uniqueId someUniqueId --fileName myAssociatedDocumentName
     --outputFile /home/user/myDocument
```

## Get Terms
### Get Terms For Index
```Shell
bash terms.sh --index myIndex --field title
```

### Get Terms For Index Starting with a Term
```Shell
bash terms.sh --index myIndex --field title --startTerm yellow
```

### Get Terms For Index With Minimum Document Frequency
```Shell
bash terms.sh --index myIndex --field title --minDocFreq 10000
```
