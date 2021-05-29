In the following tips, `metadata` has been used as a collection name.

Search
------

https://docs.mongodb.com/manual/reference/method/db.collection.find/

* Find all collections
> db.metadata.find()

* Find just one collection
> db.metadata.findOne({"study":"BLS"})


Deletion
--------

https://stackoverflow.com/a/20492291/11932012

* Delete a collection
> db.metadata.remove()

* Delete just one document from a collection
> db.metadata.remove({"study":"BLS"})

