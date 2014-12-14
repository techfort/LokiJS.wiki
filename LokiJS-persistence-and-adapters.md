## Overview
In LokiJS version 1.1 we have made several enhancements to provide more refined persistence options.  We added indexeddb support (via new adapter interface), added autosave and autoload options, and allow explicit specification of persistenceMethod (with fallback to older environment detection if not provided).

So LokiJS now supports three primary persistenceMethods : _filesystem, localstorage, and indexeddb_.  If you do not provide any configuration of this, we will fallback to environment detection, using _filesystem_ for node/cordova and _localstorage_ for browser environment.  

## Description of lokiIndexedAdapter
Since LokiJS is an in-memory database, persistence is mostly appropriate for saving the entire database as a single serialized string.  So for our implementation of an indexeddb adapter we have chosen an App/Key/Value approach which essentially turns indexeddb into an enhanced key/value database.  Advantages include larger storage limits over localstorage, and a catalog based approach where you can store many databases, grouped by an 'App' context.  IndexedDB storage is provided per-domain and on any given domain you might be running several web 'apps' each with its own database(s), so this structure allows for expandibility.  Note : the 'App' context is an conceptual separation, not a security partition.

### Simple Example of using lokiIndexedAdapter (for browser environments) :
``` 
    var idbAdapter = new lokiIndexedAdapter('finance');
    var db = new loki('test', { adapter: idbAdapter });
```

Note the 'finance' in this case represents an 'App' context and the 'test' designates the key (or database name).

## Complete control of persistenceMethod 
If you are using the indexeddb adapter or just wish to explicitly specify which persistenceMethod (fs, localstorage, indexeddb) to use you can specify that in loki constructor options as well : 
    var db = new loki('test', { persistenceMethod: 'adapter', adapter: myAdapter });
This is currently optional and unnecessary since specifying an adapter automatically assumes persistence method of 'adapter', but this 'persistenceMethod' option exists for future override of default persistence Method.

## Autosave and Autoload
LokiJS now supports automatic saving at user defined intervals, configured via loki constructor options.  This is supported for all persistenceMethods.  Data is only saved if changes have occurred since the last save.  You can also specify an autoload to immediately load a saved database during new loki construction.  If you need to process anything on load completion you can also specify your own autoloadCallback.

### Autosave example
```
    var idbAdapter = new lokiIndexedAdapter('loki');
    var db = new loki('test', 
      {
        autosave: true, 
        autosaveInterval: 10000,
        adapter: idbAdapter
      });
```

### Autosave with autoload example
```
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
        db.addCollection('entries');
      }
    }
```
