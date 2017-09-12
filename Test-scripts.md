In the folder B2SAFE-METADATA-HOME/test/B2Safe_neo4j_client_test there are a couple of bash scripts, which can be used to test the correct deployment and configuration of the metadata component.  
1. **create_graph_test.sh**: it uploads a folder with nested collections to a b2safe instance, create a root manifest and a sub-collection one, and then execute the [b2safe_neo4j_client][1] to create the metadata graph. The expected result should look like this:

![create graph](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-metadata/create_graph.png)

It is necessary to change the parameters at the beginning of the script according to the local environment.
Note that if you execute the script as irods admin and you set a different name in the iRODS_USER variable, then you need to export the iRODS variable "clientUserName" equal to the iRODS_USER, before running the script.  

2. **update_graph_test.sh**: it replaces one sub-collection and an object in the collection uploaded by the create_graph_test.sh. Therefore it can be executed only after the first one. The expected results is similar to the above one:

![update graph](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-metadata/update_graph.png)

[1]: https://github.com/EUDAT-B2SAFE/B2SAFE-metadata/wiki/Executable-scripts#b2safe_neo4j_client---defining-a-graph "b2safe_neo4j_client"