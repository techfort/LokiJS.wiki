# Overview
LokiJS persistence is implemented via an adapter interface.  We support autosave and autoload options, simple key/value adapters as well as 'reference mode' adapters, and now internally support various methods of structured serialization which can ease creation of your own persistence adapters, as well as bulk or streamed data exchange.

LokiJS now supports three primary persistenceMethods : _filesystem ('fs'), 'localStorage', and indexeddb ('adapter')_.  If you do not provide any configuration of this, we will fallback to environment detection, using _filesystem_ for node and _localstorage_ for browser/cordova environment.

IndexedDB support is now provided as an implementation of a new 'adapter interface'. This new adapter interface (described in detail later), allows for future adaptation to any number of datasources.  Adapters may potentially be written for key/value stores like redis, jxcore memory store, custom web services/databases, or even websql (most likely to function as a key/value store).  This will hopefully allow loki to be adapted to environments where many loki clients can share a common data store.  

Another native adapter include a LokiFsStructuredAdapter, an external node module which can 'stream' the database as a series of smaller serializations.  This adapter requires less memory overhead when serializing larger databases.  This adapter will store the database and each collection in separate files, saving only collections which have changed since the last save.

We provide a LokiPartitioningAdapter, which can convert a simple 'key/value' store adapter into a partitioned adapter, keeping collections in separate files and saving only those which have changed since the last save.  Memory overhead and IO will likely be reduced depending on volume and distribution of documents across various collections.

For diagnostic and testing purposes we also natively support a LokiMemoryAdapter. This is a volatile memory and not intended for real databases, but allows introspection of serialization processes for unit testing or understanding our persistence functionality.

> In addition to our filesystem, localStorage, and indexedDB adapters, several community members have created their own adapters using this adapter interface.  Some of these include : 
* Cordova adapter : https://github.com/cosmith/loki-cordova-fs-adapter
* localForage adapter : https://github.com/paulhovey/loki-localforage-adapter

# Description of LokiIndexedAdapter
Since LokiJS is an in-memory database, persistence is mostly appropriate for saving the entire database as a single serialized string.  So for our implementation of an indexeddb adapter we have chosen an App/Key/Value catalog approach which essentially turns indexeddb into an enhanced key/value database.  Advantages include larger storage limits over localstorage, and a catalog based approach where you can store many databases, grouped by an 'App' context.  Since indexedDB storage is provided 'per-domain', and on any given domain you might be running several web 'apps' each with its own database(s), this structure allows for organization and expandibility.
> _**Note : the 'App' context is an conceptual separation, not a security partition. Security is provided by your web browser, partitioned per-domain within client storage in the browser/system.**_

### Simple Example of using LokiIndexedAdapter (for browser environments) :
```javascript
<script src="scripts/lokijs/lokijs.js"></script>
<script src="scripts/lokijs/loki-indexed-adapter.js"></script>
```
...
```javascript
var idbAdapter = new LokiIndexedAdapter('finance');
var db = new loki('test', { adapter: idbAdapter });
```

Note the 'finance' in this case represents an 'App' context and the 'test' designates the key (or database name).

# Description of LokiNativescriptAdapter
This adapter can be used when developing a nativescript application for iOS or Android, it persists the loki db to the filesystem using the native platform api.

### Simple Example of using LokiNativescriptAdapter :
```javascript
const loki = require ('lokijs');
const LokiNativescriptAdapter = require('lokijs/src/loki-nativescript-adapter');
let db = new loki('loki.json',{
            adapter:new LokiNativescriptAdapter()
});
```

# Configuring persistence adapters
If you are using the indexeddb adapter or just wish to explicitly specify which persistenceMethod (fs, localstorage, indexeddb) to use you can specify that in loki constructor options as well : 
    var db = new loki('test', { persistenceMethod: 'adapter', adapter: myAdapter });
This is currently optional and unnecessary since specifying an adapter automatically assumes persistence method of 'adapter', but this 'persistenceMethod' option exists for future override of default persistence Method.

## Autosave, Autoload and close()
LokiJS now supports automatic saving at user defined intervals, configured via loki constructor options.  This is supported for all persistenceMethods.  Data is only saved if changes have occurred since the last save.  You can also specify an autoload to immediately load a saved database during new loki construction.  If you need to process anything on load completion you can also specify your own autoloadCallback.  Finally, in an autosave scenario, if the user wants to exit or is notified of leaving the webpage (window.onbeforeunload) you can call close() on the database which will perform a final save (if needed).

> _**Note : the ability of loki to 'flush' data on events such as a browsers onbeforeunload event, depends on the storage adapter being synchronous.  Local storage and file system adapters are synchronous but indexeddb is asynchronous and cannot save when triggered from db.close() in an onbeforeunload event.**_


### Autosave example
```javascript
    var idbAdapter = new LokiIndexedAdapter('loki');
    var db = new loki('test', 
      {
        autosave: true, 
        autosaveInterval: 10000,
        adapter: idbAdapter
      });
```

### Autosave with autoload example
```javascript
    var idbAdapter = new lokiIndexedAdapter('loki');
    var db = new loki('test', 
      {
        autoload: true,
        autoloadCallback : loadHandler,
        autosave: true, 
        autosaveInterval: 10000,
        adapter: idbAdapter
      }); 

    function loadHandler() {
      // if database did not exist it will be empty so I will intitialize here
      var coll = db.getCollection('entries');
      if (coll === null) {
        coll = db.addCollection('entries');
      }
    }
```
[Try in Loki Sandbox](https://rawgit.com/techfort/LokiJS/master/examples/sandbox/LokiSandbox.htm#rawgist=https://gist.githubusercontent.com/obeliskos/447edca33d1274dd9a64767d23df56e9/raw/740d3bedc1ed76d3718acd207b6913281a11ed78/autoloadCallback).

# Minimal (Key/Value) adapter interface
Since a persistence adapter is registered with loki, loki can call it within **saveDatabase()** and **loadDatabase()**.  All other adapter functionality is for the benefit of the user, directly calling the adapter.  As such if you want to create your own adapter, an example of a minimum interface you need your adapter class to provide might look like this : 

```javascript
MyCustomAdapter.prototype.loadDatabase = function(dbname, callback) {
  // using dbname, load the database from wherever your adapter expects it
  var serializedDb = localStorage[dbname];

  var success = true; // make your own determinations

  if (success) {
    callback(serializedDb);
  }
  else {
    callback(new Error("There was a problem loading the database"));
  }
}
```

and a saveDatabase example might look like : 

```javascript
MyCustomAdapter.prototype.saveDatabase = function(dbname, dbstring, callback) {
  // store the database, for this example to localstorage
  localStorage[dbname] = dbstring;

  var success = true;  // make your own determinations
  if (success) {
    callback(null);
  }
  else {
    callback(new Error("An error was encountered loading " + dbname + " database."));
  }
}
```

# Advanced (Reference mode) adapter interface
An additional 'level' of adapter support would be for your adapter to support **'reference'** mode support.  This 'reference' mode will allow lokijs to provide your adapter with a reference to your loki object itself, from which you do advanced destructuring.  This 'reference' is a lightweight 'copy' of the database sharing only the collection.data[] document object instances with the original database.

To instruct loki that your adapter supports 'reference' mode, you will need to implement a top level property called 'mode' on your adapter and set it equal to 'reference'.  Having done that and configured that adapter to be used, whenever loki wishes to save the database it will instead call out to an exportDatabase() method on your adapter.  

A simple example of an advanced 'reference' mode adapter might look like : 
```javascript
function YourAdapter() {
   this.mode = "reference";
}

YourAdapter.prototype.exportDatabase = function(dbname, dbref, callback) {
  // deconstruct and persist the database however you want
  //dbref.collections.forEach(function(coll) {
  //  if (coll.dirty) {
  //    localStorage[dbname + "-" + coll.name] = JSON.stringify(coll);
  //  }
  //});

  var success = true; // make your own determinations

  if (success) {
    callback(null);
  }
  else {
    callback(new Error("some error occurred."));
  }
}

// reference mode uses the same loadDatabase method signature
YourAdapter.prototype.loadDatabase = function(dbname, callback) {
  // do some magic to reconstruct a new loki database object instance from wherever
  var newDatabase = new loki(dbname);
  newDatabase.loadJSON(localStorage[dbname]);
 
  var success = true; // make you own determinations

  // once reconstructed, loki will expect either a serialized response or a Loki object instance to reinflate from
  if (success) {
    callback(newSerialized);
  }
  else {
    callback(new Error("some error"));
  }
}
```

# LokiPartitioningAdapter 'shim' and LokiMemoryAdapter
Both of these adapters are useless on their own and it is best to explain and demonstrate their functionality with each other.  The LokiPartitioning adapter will convert a minimal 'key/value' persistence adapter into one which stores the database and each collection in separate 'keys'.  To demonstrate we will use our other new adapter which implements this minimal 'key/value' persistence adapter interface, but which only retains its key/value store in memory.  This will allow us to verify the partitioning adapter works while demonstrating how you might also use the LokiMemoryAdapter for your own testing and diagnostics.

> In order to see this in action you can view this [Loki Sandbox gist](https://rawgit.com/techfort/LokiJS/master/examples/sandbox/LokiSandbox.htm#rawgist=https://gist.githubusercontent.com/obeliskos/15c1aa87da16cd89b328eb84bbcdf8fa/raw/d91ac3fee212dc5aa96cb05f479d825faa17c1c8/PartitionedMemoryAdapterTest) in your browser.  

What is happening in that gist is that we create an instance of a LokiMemoryAdapter and pass an instance of that adapter to the LokiPartitioningAdapter.  We utilimately pass in the instance to the LokiPartitioning adapter to the database itself.  We then add multiple collections to our database, save it, update one of the collections (causing that collection's 'dirty' flag to be set), and save again.  When we examine the output of the script we can view the contents of the memory adapter's internal hash store to see how their are multiple keys for a single database.  We can also see that our modified collection (along with the database container itself) was saved again.  The database container currently has no 'dirty' flag set but since we remove all collection.data[] object instances from it, it is relatively lightweight.

> Although this example used the LokiPartitioningAdapter with our in-memory adapter, it can be used with real 'minimal' adapters such as LokiLocalStorageAdapter, LokiFsAdapter, LokiIndexedAdapter, or other 'minimal' database adapters.

# Loki Indexed adapter interface
In addition to core loadDatabase and saveDatabase methods, the loki Indexed adapter provides the ability to getDatabaseList (for the current app context), deleteDatabase, and getCatalogSummary to retrieve unfiltered list of app/keys along with the size in database.  (Note sizes reported may not be Unicode sizes so effective 'size' it may consume might be double that amount as indexeddb saves in Unicode).  The loki indexed adapter also is console-friendly... even though indexeddb is highly asynchronous, relying on callbacks, you can omit callbacks for many of its methods and will log results to console instead.  This makes experimenting, diagnosing, and maintenance of loki catalog easier to learn and inspect.

### Full Examples of using loki indexed adapter
```javascript
  // SAVE : will save App/Key/Val as 'finance'/'test'/{serializedDb}
  // if appContect ('finance' in this example) is omitted, 'loki' will be used
  var idbAdapter = new lokiIndexedAdapter('finance');
  var db = new loki('test', { adapter: idbAdapter });
  var coll = db.addCollection('testColl');
  coll.insert({test: 'val'});
  db.saveDatabase();  // could pass callback if needed for async complete

  // LOAD
  var idbAdapter = new LokiIndexedAdapter('finance');
  var db = new loki('test', { adapter: idbAdapter });
  db.loadDatabase({}, function(result) {
    console.log('done');
  });

  // GET DATABASE LIST
  var idbAdapter = new LokiIndexedAdapter('finance');
  idbAdapter.getDatabaseList(function(result) {
    // result is array of string names for that appcontext ('finance')
    result.forEach(function(str) {
      console.log(str);
    });
  });
  
  // DELETE DATABASE
  var idbAdapter = new LokiIndexedAdapter('finance');
  idbAdapter.deleteDatabase('test'); // delete 'finance'/'test' value from catalog

  // SUMMARY
  var idbAdapter = new LokiIndexedAdapter('finance');
  idbAdapter.getCatalogSummary(function(entries) {
    entries.forEach(function(obj) {
      console.log("app : " + obj.app);
      console.log("key : " + obj.key);
      console.log("size : " + obj.size);
    });
  });

```

### Examples of using loki Indexed adapter from console
```javascript
  // CONSOLE USAGE : if using from console for management/diagnostic, here are a few examples :
  var adapter = new LokiIndexedAdapter('loki');  // or whatever appContext you want to use
  adapter.getDatabaseList(); // with no callback passed, this method will log results to console
  adapter.saveDatabase('UserDatabase', JSON.stringify(myDb));
  adapter.loadDatabase('UserDatabase'); // will log the serialized db to console
  adapter.deleteDatabase('UserDatabase');
  adapter.getCatalogSummary(); // gets list of all keys along with their sizes
```

# 'Rolling your own' structured serialization mechanism
LokiJS has established several internal utility methods to assist users in developing optimal persistence or transmission of database contents.  Those mechanisms include the ability to decompose the database into 'partitions' of structured serializations or assembled into a line oriented format (non-partitioned) and either delimited (single delimited string per collection) or non-delimited (array of strings, one per document).  These utility methods are located on the Loki object instance itself as the 'serializeDestructured' and 'deserializeDestructured' methods.  They can be invoked to create structured json serialization for the entire database, or (if you pass a partition option) it can provide a single partition at a time.  This granularity may lower memory overhead but not as significantly as our LokiFsStructuredAdapter which is able to use ES6 generators and iterators along with node filesystem streams to have minimal memory overhead.  Internal loki structured serialization in its current form provides mild memory overhead reduction and increases I/O time if only some collections need to be saved.  It may also be useful for other data exchange or synchronization mechanisms. 

> To experiment with the various structured serialization formats you can view this [Loki Sandbox gist](https://rawgit.com/techfort/LokiJS/master/examples/sandbox/LokiSandbox.htm#rawgist=https://gist.githubusercontent.com/obeliskos/98a73205d7fe9746a687634e19a5eb89/raw/3821c9bbb6bae2689b00d16be9fae78dff430e28/destructuring%2520demo) and try various combinations of 'partitioned' and 'delimited' options (making sure both the serializeDestructured and deserializeDestructured use the same values.

Our 2.0.0 branch which is able to use ES6 language constructs may gain an iterable interface, natively within loki, in the future.