To delete all records from a certain source from the index (this is typically fast):

    curl -u user:password http://localhost:8080/solr/biblio/update -s -H 'Content-type:text/xml; charset=utf-8' -d "<delete><query>id:source.*</query></delete>"

Then commit the changes (this will take its time):

    curl -u user:password http://localhost:8080/solr/biblio/update -s -H 'Content-type:text/xml; charset=utf-8' -d "<commit/>"

To optimize the index:

    curl -u user:password http://localhost:8080/solr/biblio/update -s -H 'Content-type:text/xml; charset=utf-8' -d "<optimize/>"
