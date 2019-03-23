In general the MongoDatastore is an implementation of the IDatastoreBackend interface, specified by the ckanext-datastore plugin. As tackling the problem of data citation of evolving data is another goal of this extensions, some additional REST interfaces had to be defined.

The following diagram gives an overview of the architecture. The plugin is organized in layers for a better separation of concern. Components, that were already provided by *CKAN* are represented with a dashed border.

![](https://raw.githubusercontent.com/fwoerister/ckanext-mongodatastore/master/images/Architecture.png)

The lowest (orange) layers **MongoDB Controller** and **QueryStore Controller** can be seen as database access controllers. Both controller handle the communication with the database instances.

The **IDatastoreBackend implementation** (green) handles the Datastore API request and transforms them if needed.

The Datastore API provided by the datastore extension does not provide a method for restoring historic queries, therefore the API had to be extended by a *querystore_resolve* action.

The extension provides a UI for resolving queries as well. For this two UI controller are needed, that render the respective Jinja template