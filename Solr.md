## Solr Setup

For spatial search with polygons to work properly, JTS library is needed in Solr. Download from: <http://sourceforge.net/projects/jts-topo-suite/files/latest/download?source=files>. Files needed are jts and jts-io in jetty lib directory. Additionally perhaps needed new spatial4j library e.g. from <http://mvnrepository.com/artifact/com.spatial4j/spatial4j/0.3>?

## Solr Management

To delete the whole index:

1. Stop Solr (vufind.sh stop)
2. Delete all directories except conf from solr/biblio (make sure to delete the directories, not just their contents)
3. Start Solr


To delete all records from a certain source from the index (this is typically fast):

    curl -u user:password http://localhost:8080/solr/biblio/update -s -H 'Content-type:text/xml; charset=utf-8' -d "<delete><query>id:source.*</query></delete>"

Then commit the changes (this will take its time):

    curl -u user:password http://localhost:8080/solr/biblio/update -s -H 'Content-type:text/xml; charset=utf-8' -d "<commit/>"

To optimize the index:

    curl -u user:password http://localhost:8080/solr/biblio/update -s -H 'Content-type:text/xml; charset=utf-8' -d "<optimize/>"
