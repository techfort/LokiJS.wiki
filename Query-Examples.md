Loki JS supports several paths for querying the database.  These generally fall into 'find' and 'where' categories.  

### 'Where' queries
These queries leverage javascript functions to filter data.  This is the slowest but most versatile method for filtering documents in a collection.  Essentially we will test your filter on every document in the collection to see if it should be in the results.

```javascript
// simple anonymous filter
var results = coll.where(function(obj) {
  return obj.legs === 8;
});

// -or- set up named filter function
function sleipnirFilter(obj) {
  return obj.legs === 8;
}

// and then pass that
results = coll.where(sleipnirFunction);
```

### 'Find' queries
Find queries are based on subset of mongo query syntax.  This method is capable of utilizing indexes and when used with Collection Transforms or Dynamic Views, these filters can be saved into the database itself.  This is the preferred method for querying a Loki database.  Query everything (or filter as much as you can) with find queries, and use 'where' filtering if there are edge cases which find does not support (or does not support yet).

### 'Find' Operators
The primary operators currently supported are : 

* $eq - filter for document(s) with property of (strict) equality
* $gt - filter for document(s) with property greater than provided value
* $gte - filter for document(s) with property greater or equal to provided value
* $lt - filter for document(s) with property less than provided value
* $lte - filter for document(s) with property less than or equal to provided value
* $ne - filter for document(s) with property not equal to provided value
* $regex - filter for document(s) with property matching provided regular expression
* $in - filter for document(s) with property matching any of the provided array values.
* $containsAny - filter for document(s) with property containing any of the provided values
* $contains - filter for document(s) with property containing the provided value
* $and - filter for documents which meet all nested subexpressions
* $or - filter for documents which meet any of the nested subexpressions

### Features which support 'find' queries
These operators can be used to compose find filter objects which can be used within : 
* Collection find()
* Collection findOne()
* (chained) Resultset find()
* Collection Transforms
* DynamicView applyFind()

### 'Find' Operator Examples : 

$eq / $ne : 
```javascript
// explicit
var results = coll.find({'Name': { '$eq' : 'Odin' }});

// implicit (assumes equality operator)
results = coll.find({'Name': 'Odin'});

// not equal test
results = coll.find({'legs': { '$ne' : 8 }});
```

$regex:
```javascript
var results = coll.find({'Name': { '$regex' : /din/ }});
```
$in:
```javascript
var users = db.addCollection("users");
users.insert({ name : 'odin' });
users.insert({ name : 'thor' });
users.insert({ name : 'svafrlami' });

// match users with name in array set ['odin' or 'thor']
var results = users.find({ 'name' : { '$in' : ['odin', 'thor'] } });
```

$contains / $contains Any
```javascript
var users = db.addCollection("users");
users.insert({ name : 'odin', weapons : ['gungnir', 'draupnir']});
users.insert({ name : 'thor', weapons : ['mjolnir']});
users.insert({ name : 'svafrlami', weapons : ['tyrfing']});
users.insert({ name : 'arngrim', weapons : ['tyrfing']});

// returns 'svafrlami' and 'arngrim' documents
var results = users.find({ 'weapons' : { '$contains' : 'tyrfing' } });

// returns 'svafrlami', 'arngrim', and 'thor' documents
results = users.find({ 'weapons' : { '$containsAny' : ['tyrfing', 'mjolnir'] } });

```

### Composing Nested Queries

$and : 
```javascript
// fetch documents matching both sub-expressions
var results = coll.find({
  '$and': [{ 
      'Age' : {
        '$gt': 30
      }
    },{
      'Name' : 'Thor'
    }]
});
```

$or : 
```javascript
// fetch documents matching any of the sub-expressions
var results = coll.find({
  '$or': [{ 
      'Age' : {
        '$gte': '40'
      }
    },{
      'Name' : 'Thor'
    }]
});
```