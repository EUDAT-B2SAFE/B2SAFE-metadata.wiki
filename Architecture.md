The following picture describe the metadata flow and the architecture of the metadata component:

![https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-metadata/B2SAFE_metadata_flow.png](B2SAFE_metadata_flow.png)

The workflow includes three major software components, indicated with the surrounding boxes: the **iRODS** instance containing the data, the **messaging system**, where the changes in the data and metadata are collected and the Neo4j **graph** as the database holding the representation of the relations between data and metadata and the metadata itself.