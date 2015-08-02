Loki JS supports several paths for querying the database.  These generally fall into 'find' and 'where' categories.  

'Where' queries leverage javascript functions to filter data.  This is the slowest but most versatile method for filtering documents in a collection.

'Find' queries are based on subset of mongo query syntax.  This method is capable of utilizing indexes and when used with Collection Transforms or Dynamic Views, these filters can be saved into the database itself.  This is the preferred method for querying a Loki database.  Query everything (or filter as much as you can) with find queries, and use 'where' filtering if there are edge cases which find does not support (or does not support yet).

The primary operators currently supported are : 

* $eq - filter for document(s) with property of (exact) equality
* $gt - filter for document(s) with property greater than provided value
* $gte - filter for document(s) with property greater or equal to provided value
* $lt - filter for document(s) with property less than provided value
* $lte - filter for document(s) with property less than or equal to provided value
* $ne - filter for document(s) with property not equal to provided value
* $regex - filter for document(s) with property matching provided regular expression
* $in - filter for document(s) with array property containing provided array value
* $containsAny - filter for document(s) with property containing any of the provided values
* $contains - filter for document(s) with property containing the provided value
* $and - filter for documents which meet all nested subexpressions
* $or - filter for documents which meet any of the nested subexpressions