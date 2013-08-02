Beginning with this release, the Mongoose project has moved to a release versioning approach similar to the [MongoDB](http://www.mongodb.org) and [Node.js](http://nodejs.org) projects. All odd numbered minor versions are to be considered _unstable_ where you should expect larger, potentially breaking changes to occur during iteration towards the next even numbered (stable) release. 

We feel this approach provides a cleaner, more consistent way to describe and iterate on new code branches than tagging pre-releases as "beta0", "beta1", etc.

Summary: 
- X.OddNumber.X is an **unstable** release
- X.EvenNumber.X is a **stable** release

For example: 3.7.0, 3.7.1 and 4.11.398 are unstable, whereas 3.8.0, 3.8.1, and 3.20.1 are stable.

For more information on this versioning scheme, please see the MongoDB [example](http://docs.mongodb.org/manual/release-notes/#release-version-numbers).

-----------

Mongoose 3.7 brings with it some significant changes under the hood. What follows are 

- [added: geoSearch support](./3.7-(unstable\)-Release-Notes#geosearch)
- [added: geoNear support](./3.7-(unstable\)-Release-Notes#geonear)
- [added: $geoWithin support (important if running MongoDB < 2.4)](./3.7-(unstable\)-Release-Notes#geowithin-changes)
- [added: model.update() now has an `overwrite` option](./3.7-(unstable\)-Release-Notes#modelupdate-now-supports-overwrite)
- [added: aggregation builder](./3.7-(unstable\)-Release-Notes#aggregation-builder)
- [changed: Model.aggregate() API](./3.7-(unstable\)-Release-Notes#modelaggregate-arguments)
- [changed: new query builder (mquery)](./3.7-(unstable\)-Release-Notes#mquery)
  - [within() changes](./3.7-(unstable\)-Release-Notes#within-changes)
  - [intersects() changes](./3.7-(unstable\)-Release-Notes#intersects-changes)
  - [geometry() changes](./3.7-(unstable\)-Release-Notes#querygeometry-no-longer-accepts-path)
  - [method chain validation (will error with invalid method combinations)](./3.7-(unstable\)-Release-Notes#validation-against-nonsensical-queries)
- [deprecated: query#nearSphere - use `Query#near()` with the `spherical` option instead](./3.7-(unstable\)-Release-Notes#nearsphere-deprecated)
- [deprecated: Query#center - use `Query#circle()` instead.](./3.7-(unstable\)-Release-Notes#querycenter-is-deprecated)
- [deprecated: Query#centerSphere - use `Query#circle()` instead.](./3.7-(unstable\)-Release-Notes#querycentersphere-is-deprecated)
- [deprecated: Query#slaveOk](./3.7-(unstable\)-Release-Notes#queryslaveok-is-deprecated)
- [deprecated: promise#addBack](./3.7-(unstable\)-Release-Notes#promiseaddback-is-deprecated)
- [deprecated: promise#addCallback](./3.7-(unstable\)-Release-Notes##promiseaddcallback-is-deprecated)
- [deprecated: promise#addErrback](./3.7-(unstable\)-Release-Notes##promiseadderrback-is-deprecated)
- [deprecated: promise#complete](./3.7-(unstable\)-Release-Notes##promisecomplete-is-deprecated)

## geoSearch

Mongoose now supports new geoSearch command in MongoDB. 

To use geoSearch, you must have a haystack index defined, which can be done as shown below:

```javascript
var schema = new Schema({
  pos : [Number],
  complex : {},
  type: String
});

schema.index({ "pos" : "geoHaystack", type : 1},{ bucketSize : 1});
mongoose.model('Geo', schema);
```

You can use the `geoSearch` command much like you would use `mapreduce()`. 

```javascript
Geo.geoSearch({ type : "place" }, { near : [9,9], maxDistance : 5 }, function (err, results, stats) {
  console.log(results);
});
```

For information on the required options and parameters, please see the [MongoDB docs](http://docs.mongodb.org/manual/reference/command/geoSearch/)
- [Pull Request](https://github.com/LearnBoost/mongoose/pull/1560)

## geoNear

We now have support for the `geoNear` command.

To use `geoNear`, your model must have a `2d` or `2dsphere` index. For more information on these, see the [MongoDB docs](http://docs.mongodb.org/manual/core/2d/)

```javascript
var schema = new Schema({
  pos : [Number],
  type: String
});

schema.index({ "pos" : "2dsphere"});

mongoose.model('Geo', schema);
```

Once that has been defined, you can access the geoNear method on the model.

```javascript
Geo.geoNear([9,9], { spherical : true, maxDistance : .1 }, function (err, results, stats) {
  console.log(results);
});
```

For more information on the `geoNear` command and required options, see the [MongoDB docs](http://docs.mongodb.org/manual/reference/command/geoNear/)

- [Pull Request](https://github.com/LearnBoost/mongoose/pull/1563)

## mquery

[mquery](https://github.com/aheckmann/mquery) is a fluent query building library for MongoDB. It's API is very similar to Mongoose's old query syntax, but it does have some improvements and is much more standardized. Any query you can construct with mquery, can now be constructed with Mongoose using the same syntax. At the same time, all old Mongoose syntax that mquery does not support should still be available (with 2 notable exceptions, see below). If any old syntax (that was using public APIs-- we do not guarantee support for any internal APIs used, and they have changed) does not work, please submit a report.

This change reduces the size of the Mongoose code base by a couple thousand lines. Additionally, it allows for you to integrate your own query engine should you desire.

- [mquery Documentation](https://github.com/aheckmann/mquery#use)
- [Pull Request](https://github.com/LearnBoost/mongoose/pull/1562)

## within() changes

In 3.6.x, a within query was constructed like this:

```javascript
Model.where('loc').within.geometry(geojsonPoly);
```

The syntax has now changed to:

```javascript
Model.where('loc').within().geometry(geojsonPoly);
```

A shim to revert these changes and return to the old syntax can be found [here](https://github.com/ebensing/mongoose-within)

## intersects() changes

In 3.6.x, a within query was constructed like this:

```javascript
Model.where('line').intersects.geometry(geojsonLine)
```
The syntax has now changed to:

```javascript
Model.where('line').intersects().geometry(geojsonLine)
```

A shim to revert these changes and return to the old syntax can be found [here](https://github.com/ebensing/mongoose-within)

## Query#geometry no longer accepts path

`geometry` no longer accepts a path argument. This makes the Mongoose query building much more semantically consistent. 

A query like this:
```js
Geo.within().geometry('loc', { type: 'Polygon', coordinates : coords });
```

Now turns into:
```js
Geo.where('loc').within().geometry({ type: 'Polygon', coordinates : coords });
```

## geoWithin changes

 **If you are running a version of MongoDB < 2.4 this affects you**. 

In MongoDB 2.4, `$within` was deprecated and `$geoWithin` was introduced which is 100% backward compatible with `$within`. For `.within()` queries, we now internally use `$geoWithin` by default. However, you can change this to remain backward compatible with old releases of MongoDB and force Mongoose to continue using `$within` by setting a flag. To toggle this flag, simply change the `use$geoWithin` property on the `Query` object.

```javascript
var mongoose = require('mongoose');
mongoose.Query.use$geoWithin = false;
```

## aggregation builder

There is now an API for building aggregation pipelines, courtesy of [njoyard](https://github.com/njoyard). It works very similar to query building in Mongoose.

### Example
```js
Model.aggregate({ $match: { age: { $gte: 21 }}}).unwind('tags').exec(cb);
```

All items returned will be **plain** objects and not mongoose documents.

### Supported Operations
- [project](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-project)
- [group](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-group)
- [match](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-match)
- [skip](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-skip)
- [limit](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-limit)
- [near](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-near)
- [unwind](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-unwind)
- [sort](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-sort)
- [read](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-read)

#### Links
- [MongoDB Aggregation](http://docs.mongodb.org/manual/applications/aggregation/)
- [Driver Aggregation](http://mongodb.github.com/node-mongodb-native/api-generated/collection.html#aggregate)
- [Pull Request](https://github.com/LearnBoost/mongoose/pull/1404)

## model.aggregate arguments

The `Model.aggregate()` argument signature has changed; now no longer accepting an options argument. Now that we are wrapping the driver's `aggregate` method, we can provide a cleaner, less error prone approach through the use of the new aggregation builders [read](http://mongoosejs.com/docs/api.html#aggregate_Aggregate-read) method.

```js
// old way of specifying the read preference option
Model.aggregate({ $match: {..}}, .. , { readPreference: 'primary' }, callback);

// new approach
Model.aggregate({ $match: {..}}, ..).read('primary').exec(callback)
```

## `model.update()` now supports overwrite

You can now pass the overwrite option to a model in order to override default update semantics.

`overwrite` is passed in via `setOptions`
```js
var q = Model.where({ _id: id }).setOptions({ overwrite: true });
```
This will cause the update to ignore the built-in protections in Mongoose and simply send the update as-is. This means that passing `{}` to update with overwrite will result in an empty document. This feature is useful when you need to override the default `$set` update behavior. 

```javascript
Model.findOne(id, function (err, doc) {
  console.log(doc); // { _id: 108, name: 'cajon' })

  Model.where({ _id : id }).setOptions({ overwrite: true }).update({ changed: true }, function (err) {
    base.findOne(function (err, doc) {
      console.log(doc); // { _id: 108, changed: true }) - the doc was overwritten
    });
  });
})
```

## nearSphere deprecated

While `nearSphere` still exists in the API, it will be removed in a future release. In its place, use the `near()` method with the `{ spherical : true }` option.

IE.
```javascript
Model.nearSphere({ center : [10,10] });
// becomes...
Model.near({ center : [10,10], spherical : true })
```

## Validation against nonsensical queries

The new query engine will now throw an error when nonsensical or invalid combinations are attempted. Some of these include:
- using `slice` with `distinct`
- using `limit` with `distinct`
- using `mod` without a preceding `where`
- using `maxScan` with `count`
- and more

Important to note that these types of queries never worked before. They would either not return results that were truly representative of the query or would fail silently. 

## Query#center is deprecated

Please use [Query#circle](http://mongoosejs.com/docs/api.html#query_Query-circle) instead.

```js
var area = { center: [50, 50], radius: 10, unique: true }
query.where('loc').within().circle(area)
```

## Query#centerSphere is deprecated

Please use [Query#circle](http://mongoosejs.com/docs/api.html#query_Query-circle) instead with the `spherical` option set.

```js
var area = { center: [50, 50], radius: 10, unique: true, spherical: true }
query.where('loc').within().circle(area)
```

## Query#slaveOk is deprecated

Use [Query#read](http://mongoosejs.com/docs/api.html#query_Query-read) instead with `secondaryPreferred`.

## Promise#addBack is deprecated

Use [Promise#onResolve](http://mongoosejs.com/docs/api.html#promise_Promise-onResolve) instead.

## Promise#addCallback is deprecated

Use [Promise#onFulFill](http://mongoosejs.com/docs/api.html#promise_Promise-onFulFill) instead.

## Promise#addErrback is deprecated

Use [Promise#onReject](http://mongoosejs.com/docs/api.html#promise_Promise-onReject) instead.

## Promise#complete is deprecated

Use [Promise#fulfill](http://mongoosejs.com/docs/api.html#promise_Promise-fulfill) instead.