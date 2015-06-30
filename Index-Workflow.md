Index History: https://github.com/VertNet/dwc-indexer/wiki/Index-History

Harvest Workflow: https://github.com/VertNet/gulo/wiki/Harvest-Workflow

Task Queue Status: http://indexer.vertnet-portal.appspot.com/mapreduce/status

# Costs
The cost to index is roughly US$1 per 100k records.
The cost to delete is exactly US$1 per 100k records.
The baseline cost for App Engine for ~13M records is US$0.91 per day.

# Index Information
To get information about an index using the Search API call search.get_indexes(), for example, for the namespace 'index-2014-03-12':

http://indexer.vertnet-portal.appspot.com/list-indexes?namespace=index-2014-03-12

# Harvest First
Indexing begins with data harvested (https://github.com/VertNet/gulo/wiki/Harvest-Workflow) to Google Cloud Storage at:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/ 

The harvester automatically makes a folder named for the date the harvest was begun, such as:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/2014-02-06/

Folders are made for each harvested resource using a concatenation of the resource short name from the IPT and a UUID generated during harvest, to create a folder of the form:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/2014-02-06/uta_herps-ab66591b-c17a-47b7-86e7-a6843e602c9b/

Within the folder for the resource are one or more files that have been split into 10000 or less records and prepared for indexing from the original Darwin Core Archive. These files have the usual names from a split command (aa, ab, ac, etc.).

# Then Index
Indexing is in its own code repository at the following URL:

https://github.com/VertNet/dwc-indexer

Make sure the code you are deploying is up to date.

```bash
git checkout master
git pull
git checkout -b feature/newfeature
```

Remove the storage folder and all its contents. This is for local deployment and testing only and should not be deployed to App Engine.

From root, deploy the application to App Engine:
```bash
appcfg.py update .
```
This will deploy to the default version as defined in app.yaml (indexer in the following example):

```bash
application: vertnet-portal
version: indexer
runtime: python27
threadsafe: false
api_version: 1
```

The console should give a log of the deployment, something like this:
```bash
dev:dwc-indexer tuco$ appcfg.py update .
05:08 PM Application: vertnet-portal; version: indexer
05:08 PM Host: appengine.google.com
05:08 PM 
Starting update of app: vertnet-portal, version: indexer
05:08 PM Getting current resource limits.
Email: gtuco.btuco
Password for gtuco.btuco: 
05:08 PM Scanning files on local disk.
05:08 PM Cloning 383 application files.
05:08 PM Compilation starting.
05:09 PM Compilation completed.
05:09 PM Starting deployment.
05:09 PM Checking if deployment succeeded.
05:09 PM Deployment successful.
05:09 PM Checking if updated app version is serving.
05:09 PM Completed update of app: vertnet-portal, version: indexer
05:09 PM Uploading index definitions.
05:09 PM Uploading task queue entries.
```

If you get errors such as the following, remember to remove the storage folder and all its contents before deploying:

2014-06-11 13:13:43,590 ERROR appcfg.py:2154 Ignoring file 'storage/search_indexes': Too long (max 32000000 bytes, file is 134592540 bytes) 

2014-06-11 13:13:43,656 ERROR appcfg.py:1679 Invalid character in filename: storage/blobs/dev~vertnet-portal/n/ncoded_gs_file:dm4taGFydmVzdC90Y3djX3ZlcnRzLmNzdg==

## Index all resources in a harvest
To index everything in a given harvest directory, run:

http://indexer.vertnet-portal.appspot.com/index-gcs-path?gcs_path=vertnet-harvesting/data/2014-02-06/*&shard_count=32&namespace=[example:index-2014-02-06]&index_name=dwc

tells the application to create an index named dwc in the namespace given using all resources found in the Google Cloud Storage path vertnet-harvesting/data/2014-01-11. Notice the "*" at the end to recursively index all of the files within that path.

## Index one resource
A specific resource can be indexed by adding the path to the harvested folder for the resource, the number of shards to use, the namespace for the resulting index, and the index_name as follows:

http://indexer.vertnet-portal.appspot.com/index-gcs-path?gcs_path=vertnet-harvesting/data/2014-02-06/utep_verts-6b4327e6-42d0-436a-b0e0-e81fddc60c73/*&shard_count=6&namespace=[example:index-2014-02-06]&index_name=dwc

The indexing task can be optimized by setting the shard_count equal to the number of folders within the given resource folder. This will assign a shard per file. You may not get as many shards as you request. Not yet sure why that is. If you do have one shard per file (where all but the last file have 10000 records in them), the time required to finish a job depends on how many shards are actually allocated, how intensive the indexing task is, and load on App Engine. Jobs that do not get enough shards will take twice as long to process. The largest resources (MCZ, AMNH Birds) can take 5 hours to index, while single shard jobs will usually finish within about 10 minutes.

Multiple indexing jobs can be run simultaneously, but more jobs increase the risk of a search.indexDocument() quota limit of 15k documents per minute. If a quota limit is reached, the Dashboard Logs for the indexer version of the vertnet-portal application will show an error such as 

```bash
Put #0 failed for doc ucmp/v/4492 (The API call search.IndexDocument() required more quota than is available.)
```

In practice, it seems to work pretty well to run on big job in parallel with a series of little jobs if more than one resource needs to be loaded.

### Monitoring the index job
The following URL will show the status of the mapreduce tasks for the indexer application:

http://indexer.vertnet-portal.appspot.com/mapreduce/status

### Monitoring the logs of the indexing job
In App Engine, the indexing job can be monitored for errors by visiting the URL for the indexer version of the vertnet-portal application in the App Engine Dashboard at:

https://appengine.google.com/logs?app_id=s~vertnet-portal&version_id=indexer.373639464546112887&severity_level_override=0&severity_level=3&filter=&filter_type=regex&date_type=now

The mapreduce status page for the job includes the parameters sent to the job (shard_count, processing_rate, resource, index_name, and namespace). It also shows the number of records processed as "mapper_calls" and the status of individual shards and the job as a whole.

### Possible errors
There are several common errors. The following error appears if the application was deployed without a CartoDB key:
IOError: [Errno 2] No such file or directory: '/base/data/home/apps/s~vertnet-portal/tuco.373419971726177055/vertnet/service/cdbkey.txt

The file vertnet/service/cdbkey.txt is needed to authenticate communication with CartoDB for the vertnet user. Get a copy of the file from an authorized administrator.

The following error appears if the application was deployed without an App Engine authorization file:
IOError: [Errno 2] No such file or directory: '/Users/tuco/Projects/VertNet/webapp/auth.txt'
The file webapp/auth.txt is needed to authenticate communication with App Engine the admin user. Get a copy of the file from an authorized administrator.

The following error appears when App Engine has a glitch. Usually App Engine rcovers from this gracefully by retrying (assumption):
Put #0 failed for doc centennial-museum/utep-vertebrates/081330e7-7974-41cb-9dde-762f2a0b8183 (Transient error, please try again.)

### Searching the index
As and after indexing occurs, queries can be made on the index to see if records are being added. To do so, in the App Engine Console, select Text Search, then enter the namespace for the index and click on "Refresh indexes", then select the index_name from the resulting list. 

Index namespace page:
https://appengine.google.com/search/indexes?&app_id=s~vertnet-portal&version_id=index.373657023138207252

Specific index search page:
https://appengine.google.com/search/documents?app_id=s~vertnet-portal&version_id=indexer&indexname=dwc&namespace=index-2014-02-06

## Deleting a resource from an index
Deleting a resource does not delete an index, even if it is the last resource in the index, it just deletes all documents for the resource in the index. There are two versions of the resource deleter, one for the dwc2013 type indexes, and one for the newer indexes. 

To delete a resource from a dwc2013-type index (2013-03-12, for example), we pass a “resource” parameter, which is the prefix to all the resource document ids in the index. This id is constructed from the orgname and title columns of the resource table in CartoDB as (orgname slug/title slug). For example, for the orgname "Schmidt Museum of Natural History, Emporia State University" and title "Schmidt Museum of Natural History_Mammals" in the resource table, the resource would be:

schmidt-museum-of-natural-history-emporia-state-university/schmidt-museum-of-natural-history-mammals

The URL to delete the resource from the index runs a task queue:

http://indexer.vertnet-portal.appspot.com/index-delete-resource?resource=schmidt-museum-of-natural-history-emporia-state-university/schmidt-museum-of-natural-history-mammals&index_name=dwc&namespace=[example:index-2014-02-06]

Deleting 3038934 records from an index took 195 minutes for an average rate of 15584 records per minute. Operations are theoretically capped at a rate of 15k per minute. Each record deletion is a Search API basic operation, which as of 2014-04-28 was billed at a rate of $0.10/10k operations (https://developers.google.com/appengine/docs/python/search/#Python_Search_API_quotas_and_pricing). Thus, deleting 100k records cost $1. There is currently no single operation to flush an entire index.
22min/100000 records. Note: Deletions no longer have a cost as of some time in 2015.

To delete a resource from a dwc2015-type index (2013-02-11a, for example), we pass a “gbifdatasetid” parameter, which is an identifier for all the records in a resource. The URL to delete the resource from the index runs a task queue:

http://indexer.vertnet-portal.appspot.com/index-delete-dataset?gbifdatasetid=[example:b6015b60-6f96-43a9-88e5-2f41854e8f07]&index_name=dwc&namespace=[example:index-2014-02-06]

## Cleaning an index
To remove all of the records from an index, the index-clean task must be enabled. It is disabled by default because it's effects are so dangerous. Although it costs nothing to clean an index (all operations are basic search operations), the time and cost to reload the index afterwards makes it better to only enable the task on purpose. To enable the index-clean task, uncomment it in the queue.yaml file so that it appears as follows:

```bash
# index-clean is dangerous - turn it on only if you really need to
- name: index-clean
  rate: 35/s
  retry_parameters:
    task_retry_limit: 7
    task_age_limit: 60m
    min_backoff_seconds: 30
    max_backoff_seconds: 960
    max_doublings: 7
```

Then redeploy the dwc-indexer app from the project root directory using 

```bash
appcfg.py update .
```

After successful deployment the index-clean task should appear as enabled in the App Engine Console. At that point the task can be invoked to remove all of the records from an index by substituting the namespace of the index for [namepspace] in the following URL:


http://indexer.vertnet-portal.appspot.com/index-clean?index_name=dwc&namespace=[namespace]


## Using an index
To set an application to use a particular index, edit appengine_config.py (https://github.com/VertNet/webapp/blob/master/appengine_config.py#L40) with the desired index name:

```bash
            return 'index-2014-02-06'
```

# Testing in a Development Environment
To run tests in App Engine on a development environment, install the latest Google App Engine.

In the dwc-indexer directory, get the latest for the branch you are testing. For example,

```bash
cd dwc-indexer
git checkout feature/verbatimrecord
git pull origin feature/verbatimrecord
```

Remove the dwc-indexer/storage folder completely. Then run the dwc-indexer application locally:

```bash
dev_appserver.py --storage_path=./storage .
```

To process the snippets of 10 records or less of harvested data files in the dwc directory into the local data store, open browser to:

```bash
http://localhost:8080/bootstrap-gcs
```

The processed data populate the storage directory and the finished bootstrap process will open the browser to the local blobstore where they are saved at

http://localhost:8000/blobstore

To index the bootstrapped data, use the index_name 'dwc' and namespace 'dwcns' to match the default settings that allow the index to be used in the local portal. Index by opening the browser to:

```bash
http://localhost:8080/index-gcs-path?index_name=dwc&namespace=dwcns&gcs_path=vn-harvest/*
```

A specific subset of resources can be indexed by specifying the appropriate path, such as

```bash
http://localhost:8080/index-gcs-path?index_name=dwc&namespace=dwcns&gcs_path=vn-harvest/kstc*
```

to index all of the resources beginning with kstc at the harvesting storage location.

Check the status of the indexing job from 

```bash
http://localhost:8080/mapreduce/status 
```

and you can also monitor it in the dev_appserver terminal window. When the MR job finishes successfully, the dev_appserver terminal window will display an INFO message similar to this:

INFO     2014-02-12 14:31:43,094 module.py:617] default: "POST /mapreduce/finalizejob_callback/15787653733484AD05D5F HTTP/1.1" 200 -

look at the data in the search interface for the index namespace. For example,

```bash
http://localhost:8000/search/index?namespace=dwcns&index=dwc
```

You can delete a resource by invoking index-delete-resource with resource value equal to the resource_id slug as explained under deleting a resource, above. One can use the optional dryrun parameter, which logs the deletes that would occur, but does not delete them.

```bash
http://localhost:8080/index-delete-resource?resource=charles-r-conner-museum/crcm-vertebrate-collection&index_name=dwc&namespace=dwcns&dryrun=1
```

Stop the dwc-indexer app using CTRL-C in the dev_appserver terminal window.

### Test Portal Locally
In the development environment, the index namespace in appengine_config.py should be dwcns by default. Should be no reason to change anything there.

To use the newly created index in a portal running locally, either clone the webapp repository or check out the latest:

```bash
cd webapp
git checkout master
git pull origin master
```

With the indexer stopped, run the portal locally from the webapp directory:

```bash
dev_appserver.py --storage_path=../dwc-indexer/storage ./app-dev.yaml
```

Open browser to test the portal locally:
http://localhost:8080

# References:
Google App Engine Index Building - https://developers.google.com/appengine/articles/index_building