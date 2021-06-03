For information about the different collections in the `dpdata` MongoDB database, see [MongoDB Structure](https://github.com/PREDICT-DPACC/dpdash/wiki/MongoDB-Structure).

In the following MongoDB shell commands, `metadata` has been used as a collection name.

Search
------

https://docs.mongodb.com/manual/reference/method/db.collection.find/

* Find all collections
```js
> db.metadata.find()
```

* Find just one collection
```js
> db.metadata.findOne({ "study": "BLS" })
```

Deletion
--------

https://stackoverflow.com/a/20492291/11932012

* Delete a collection
```js
> db.metadata.remove()
```

* Delete just one document from a collection
```js
> db.metadata.remove({ "study": "BLS" })
```

Projection
--------

A [projection operation](https://docs.mongodb.com/manual/tutorial/project-fields-from-query-results/) will return only the fields you specify, as well as `_id` unless you specifically exclude it.

* Return just the `path` and `_id` fields from all documents in the collection
```js
db.metadata.find({}, { "path": 1 })
```

* Return just the `path` field from the first document where the field `study`'s value is `BLS`
```js
> db.metadata.findOne({ "study": "BLS" }, { "path": 1, "_id": 0 })
```

Distinct
--------
https://docs.mongodb.com/manual/reference/method/db.collection.distinct/

* Return the distinct values for a specific field in a collection:
```js
> db.metadata.distinct("study")
```