[TOC]

## General Info

After generating a Parse Server client API with either of the built-in templates (`standard` or `abstract`), you'll have a collection of classes, one for each Custom class on your Parse server, and one called `Server`.

The `Server` object contains the server configuration and is used internally by the other classes.

These classes make a lot of use of [Promises](https://github.com/jdonaldson/promhx). If you'd prefer an API which doesn't use Promises, you'll have to build your own templates.

Each of the generated classes has a few static methods for operating on the table itself, like `all`, `query`, `create` & `get`.

They also have regular properties, each relating to a column in the table.

Finally, they have methods for operations on the row, like `save`, `load`, `delete` & `revert`.

Under the hood, requests are batched where possible, by default it waits 1 frame to for calls to be batched. If you want it to wait longer, change the value in the `Server` class.

## Loading all objects from the backend.

```haxe
User.all().then(
	function(users){
		trace("Got all users: " + users.length);
		for (user in users){
			trace("User: "+user.username);
		}
	}
).catchError(
	function(err){
		trace("There was an error loading users");
	}
)
```

**Note:** I believe the Parse Server uses an maximum limit of 1000 entities, so if your table is at risk of going over this limit, use the query API instead with pagination.

## Querying the backend for objects

Executing a query is done by first getting a `ParseQuery` object, then applying rules to it, then sending it.

```haxe
User.query()
.where("username", ParseQueryOps.Eq("Adam Smith"))
.send().then(
	function(users){
		trace("Found users with name Adam Smith: " + users.length);
		for (user in users){
			trace("User: "+user.objectId);
		}
	}
).catchError(
	function(err){
		trace("There was an error querying users");
	}
)
```

### Query Pagination, Ordering & Single loading

```haxe
User.query()
	.limit(50) // Load 50 results per page
  	.skip(150) // Skip the first 150 results (i.e. 3 pages)
  	.order("score") // Sort results by 'score', in ascending order
  	.order("score", true)  // Sort results by 'score', in descending order
  	.sendSingle() // Alternative to send() which validates that only one object returns
```

Parse server has a query language that supports quite a few different operators.

### General query operators

```haxe
User.query()
	.where("username", ParseQueryOps.Eq("Adam Smith")) // Equal to
	.where("username", ParseQueryOps.NotEq("Adam Smith")) // Not equal to
	.where("username", ParseQueryOps.EqAny(["Adam Smith", "Abe Smith"])) // Equal in list
	.where("username", ParseQueryOps.NotEqAny(["Adam Smith", "Abe Smith"])) // Not equal in list
	.where("email", ParseQueryOps.Exists(true)) // Whether column value exists
	.where("email", ParseQueryOps.Exists(false)) // Whether column value doesn't exist
      
// Shortcut methods
	.whereEq("username", "Adam Smith") // Equal to
	.whereNotEq("username", "Adam Smith") // Not equal to
	.whereEqAny("username", ["Adam Smith", "Abe Smith"]) // Equal in list
	.whereNotEqAny("username", ["Adam Smith", "Abe Smith"]) // Not equal in list
	.whereExists("email", true) // Whether column value exists
	.whereExists("email", false) // Whether column value doesn't exist
```

### Numeric query operators

```haxe
User.query()
	.where("age", ParseQueryOps.LessThan(30))
	.where("age", ParseQueryOps.LessThanEq(30))
	.where("age", ParseQueryOps.GreaterThan(30))
	.where("age", ParseQueryOps.GreaterThanEq(30))
      
// Shortcut methods
	.whereLessThan("age", 30)
	.whereLessThanEq("age", 30)
	.whereGreaterThan("age", 30)
	.whereGreaterThanEq("age", 30)
```

### String query operators

```haxe
User.query()
    // Regex
	.where("username", ParseQueryOps.Regex(".* Smith"))
    // Full text search (Indexed strings only)
	.where("username", ParseQueryOps.Text("Smith"))
      
// Shortcut methods
	.whereRegex("username", ".* Smith")
	.whereText("username", "Smith")
```

### Array query operators

```haxe
User.query()
	.where("nicknames", ParseQueryOps.All(["Tiger", "Matee"])) // Contains all values
	.where("nicknames", ParseQueryOps.Contains("Tiger")) // Contains this value
      
// Shortcut methods
	.whereAll("nicknames", ["Tiger", "Matee"]) // Contains all values
	.whereContains("nicknames", "Tiger") // Contains this value
```

### Relational query operators

```haxe
User.query()
    // Select where relation matches object
	.where("city", ParseQueryOps.RelatedTo("City", "AKG9PJtxxx")) 
    // Select where relation matches sub-query
	.where("city", ParseQueryOps.Select(["name" => ParseQueryOps.Eq("Sydney")]))
    // Select where relation doesn't match sub-query
	.where("city", ParseQueryOps.DontSelect(["name" => ParseQueryOps.Eq("Sydney")])) 
      
// Shortcut methods
	.whereRelatedTo("city", "City", "AKG9PJtxxx") 
	.whereSelect("city", ["name" => ParseQueryOps.Eq("Sydney")])
	.whereDontSelect("city", ["name" => ParseQueryOps.Eq("Sydney")]) 
```

`Select` and `DontSelect` contain sub-queries which follow identical rules.

### Other query options

```haxe
User.query()
  	.include(["father", "mother"]) // include pointer objects in response
  	.keys(["username", "email"])   // Only load certain properties from the server (may have unexpected consequences)
```

## Editing & saving simple properties

Once you have an object, you can update it by setting it's fields, then save it by calling the `save` method

```haxe
User.query().whereEq("username", "Adam Smith").sendSingle()
  .then(
    function(user){
      	trace(user.hasChanges); // Outputs 'false'
      	user.username = "Amy Smith";
      	user.gender = "Female";
      	trace(user.hasChanges); // Outputs 'true'
      	user.save()
          .then(
            function(user){
              	trace("Save successful");
				trace(user.hasChanges); // Outputs 'false'
            }
       	);
    }
  )
```

You can revert local changes like this:

```haxe
User.query().whereEq("username", "Adam Smith").sendSingle()
  .then(
    function(user){
      	trace(user.username); // Outputs 'Adam Smith'
      	user.username = "Amy Smith";
      	trace(user.username); // Outputs 'Amy Smith'
      	user.revert();
      	trace(user.username); // Outputs 'Adam Smith'
    }
  )
```



## Uploading a File to the Parse Server

Parse Server holds a loose relationship between a file and the object which 'owns' this file.

This means you have to upload a file before associating it with any objects.

This is made easier as file property on an object will have an upload function that adds the relation after uploading.

```haxe
// Create a new local file ref
user.profileImage = ParseFile.local("C:/image.png", "image/png");
user.profileImageUpload(true)
// 'true' here means that the entity will be saved to the server after upload
// Without this the entity gets locally updated with the remote file reference, but not saved
.then(
  function(file){
 	trace("Upload successful");
  }
).catchError(
  function(err){
  	trace("There was an error uploading");
  }
)
```

## Using Pointers

Pointers allow for a one-to-one relationship in the Parse Server.

It's worth noting here that each object can be in a loaded or unloaded state.

When you load an object that has pointers, by default those pointers will be in an unloaded state, meaning that none of their remote data will be available.

```haxe
User.query().whereEq("username", "Adam Smith").sendSingle()
.then(
  function(adam){
    trace(adam.father.loaded); // Outputs 'false'
    trace(adam.father.username); // Outputs null
  }
)
```

If you need it to be loaded, include the pointer like this:

```haxe
User.query().whereEq("username", "Adam Smith").include(["father"]).sendSingle()
.then(
  function(adam){
    trace(adam.father.loaded); // Outputs 'true'
    trace(adam.father.username); // Outputs 'Dave Smith'
  }
)
```

To set a pointer to an existing object.

```haxe
User.query().whereRegex("username", ".* Smith").send()
.then(
  function(users){
    var adam = users[0];
    var dave = users[1];
    adam.father = dave;
    adam.save(); // Saves pointer into Adam's user row
  }
)
```

To set a pointer to a new object

```haxe
User.query().whereEq("username", "Adam Smith").include(["father"]).sendSingle()
.then(
  function(adam){
    adam.father = User.create();
    adam.father.username = "Dave Smith";
    adam.father.save() // Saves the new User to the Server
    .then(
    	function(fatherUser){
        	trace("Dave Saved");
        	adam.save(); // Saves pointer into Adam's user row
        	// must wait till Dave is saved otherwise no ID is available to save against Adam
    	}
    )
  }
)
```

## Using Relations

Relations are managed totally from their parent object and must be explicitly loaded and saved (i.e. you can't save a relation by saving it's parent object).

Loading a relationship:

```haxe
User.query().whereEq("username", "Adam Smith").sendSingle()
.then(
  function(adam){
    var adam = users[0];
    trace(adam.friends); // Outputs 'null'
    trace(adam.friendsLoaded); // Outputs 'false'
    adam.friendsLoad().then(
      function(friends){
        trace(adam.friends); // Outputs [User1, User2]
        trace(adam.friendsLoaded); // Outputs 'true'
      }
    );
  }
)
```

Editing a relationship:

```haxe
User.query().whereRegex("username", ".* Smith").send()
.then(
  function(users){
    var adam = users[0];
    var dave = users[1];
    
    // Add Dave to Adam's list of friends
    adam.friendsAdd(dave);
    adam.friendsSave().then(
      function(friends){
        trace("Successfully added");
      }
    )
    
    // Remove Adam from Dave's list of friends
    dave.friendsRemove(adam);
    dave.friendsSave().then(
      function(friends){
        trace("Successfully removed");
      }
    )
  }
)
```

## Object properties

The properties of these objects are getters/setters. This allows functionality like tracking changes to each object. This also means that the actual data is not really stored in the object, so you must make sure your code is using the getter/setters.

For example, this will not work:

```haxe
Reflect.field(user, "username");
```

But this will (when using `standard`):

```haxe
Reflect.getProperty(user, "username");
```

## Using `abstract` template

The abstract template has the same API as the standard one, but it is optimised for loading massive amounts of data. At runtime, each object is abstracted away, so that it's actual representation is it's `objectId` from the server.

This allows thousands of entities to be loaded from the server with very minimal object allocation.

The downside to this is that you must be more careful with how you are operating on your objects as things like reflection will not work.