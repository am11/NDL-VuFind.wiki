A sample JSON that can be loaded into Solr for testing hierarchical facets:

    [
     {"id" : "TestDoc1", "title" : "Test Document 1", "building": ["0/MainLibrary/", "1/MainLibrary/Adults/"]},
     {"id" : "TestDoc2", "title" : "Test Document 2", "building": ["0/MainLibrary/", "1/MainLibrary/Children/"]},
     {"id" : "TestDoc3", "title" : "Test Document 3", "building": ["0/BranchLibrary/", "1/BranchLibrary/Adults/"]},
     {"id" : "TestDoc4", "title" : "Test Document 4", "building": ["0/BranchLibrary/", "1/BranchLibrary/Adults/"]}
    ]