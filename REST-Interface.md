For the CRUD operations on the MongoDatastore, the Datastore API remaind unchanged. For more information about the Datastore API, checkout the [CKAN documentation](https://docs.ckan.org/en/latest/maintaining/datastore.html#the-datastore-api).

This plugin only extends the REST API by one operation:

**querystore_resolve**

it takes 3 parameters:
* pid
* offset
* limit

***

*Disclaimer: As not every operation specified by the IDatastoreBackend could be realized using a MongoDB, following operations will raise a NotImplementedError:*
* *create_function*
* *drop_function*
* *search_sql*