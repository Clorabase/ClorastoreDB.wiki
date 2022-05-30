# Clorastore database documentation
After this guide, I guarantee, you will never be required to see the documentation of this database. This guide will explain everything step-by-step with examples. So let's begin with the index.

## Table of content
- [Initializing](#initializing-database)
- [CRUD operations](#crud-operations)
- [Querying](#querying-data)
- [Example](#example)

It would be best if you first read [Acknowledegement](https://en.wikipedia.org/wiki/Document-oriented_database) and [javadocs](https://errorxcode.github.io/docs/clorastore/index.html). Anyway, let's get started.

## Initializing database
First of all, you have to get a singleton instance of the class. Singleton so that no other instance can modify the database concurrently. Get it by static `getInstance(Context, String)` method passing context and name of the database. Then get root collection by calling `getDatabase()` method.
**Example**:
```
Collection root = Clorastore.getInstance(this, "demo").getDatabase();
```
There is also `getDatabase(String relativePath)` method which also takes collections relative path from root. For example if there is a collection named 'mens' innside collection 'humans', you can pass `getDatabase("/humans/mens")`.
Note : Unlike [CloremDB](https://github.com/ErrorxCode/CloremDB) & [SyncDB](https://github.com/ErrorxCode/SyncDB), Initializing does not load the data. It is only loaded when required.
## CRUD operations
> CRUD is as easy as pie

First of all, create a new collection. We will only use this collection in the below example but you can use as many as you want. Every collection can contain an unlimited number of documents each with its data.
**Note:** Document can contain a maximum of 10 MB of data. This is to avoid speed capping.
```java
Collection collection = root.collection("contributors");
```
### Create
Then inside the collection, create a document & set the data to it.
```java
Map<String,Object> map = new HashMap<>();
map.put("name","Rahil");
map.put("score",78);
map.put("isMale",true);

root.document("myDoc").setData(map);
root.document("myDoc").setObject("user1",new Person(1,"Rahil"));
```

### Read
To read data of a document, just use `getData()` and `getObject()` respectively
```java
Map<String,? super Object> map = root.document("myDoc").getData();

String name = (String) map.get("name");
int score = (int) map.get("score");
boolean gender = (boolean) map.get("isMale");
```

### Update
There are 2 ways of updating data. One by setting new data to document and another by updating them one-by-one.
#### Way #1
In this way, we will again set data but with modified/updated map.
```java
Map<String,Object> map = new HashMap<>();
map.put("name","Rahil khan");
map.put("score",98);
map.put("isMale",true);
map.put("foo",bar) // Optional, To add new field in the document

root.document("myDoc").setData(map);
```
#### Way #2
In this way, we will only update required fields.
```java
root.document("myDoc").update("name","Rahil khan mev");
```

### Itration
You can also itrate over data in the database. First iterate over collection followed by documents and finally over their data. See the example below
**Example:**
```java
for (Collection collection : root.getCollections()){
    // All the collections in the 'root'
    for (String name : collection.getDocuments()){
        // Name of documents in each collection
        Document document = collection.document(name);
        // Iterating over map of each document
        document.getData().forEach((key,value) -> {
            // TODO : Your operation on data
        });
    }
}
```
In the above example, we first loop over all the collections present in the 'root' collection. Then for every collection, we iterate over their documents followed by the data of each document. This way we can iterate over the whole database. This is useful while manual sorting of data.

### Delete
Deleting data is also as simple as hell. Just call `delete()` method on the document or collection you want to delete.
**Example**
```java
root.document("anas").delete();  // Deletes the document from itself
root.delete("shubam"); // deletes the document from its collection
db.delete(); // Deletes the whole database
```
## Querying data
Query comes handy when you want to retrive data by filtering them on the basis of some condition.
To query data, call `query()` method on the collection from where to start querying. Consider the below data,

```java
 Map<String,Object> rahil = new HashMap<>();
 rahil.put("github","@Errorxcode");
 rahil.put("score",86);
 rahil.put("isStudent",true);

 Map<String,Object> shubam = new HashMap<>();
 shubam.put("github","@shubhamp98");
 shubam.put("score",72);
 shubam.put("isStudent",false);

 Map<String,Object> anas = new HashMap<>();
 anas.put("github","@anas43950");
 anas.put("score",98);
 anas.put("isStudent",true);


 root.document("rahil").setData(rahil);
 root.document("shubam").setData(shubam);
 root.document("anas").setData(anas);
```
**Now**,
#### To get all the documents whose score is greater than 80:
```java
Document[] topers = root.query().whereGreater("score", 80);  // [anas,rahil]
```

#### To get all the documents whose Github username is '@ErrorxCode':
```java
Document[] rahil = root.query().whereEqual("github","@ErrorxCode");  // [rahil]
```

#### To get data based on some custom conditions:
```java
Document[] students = root.query().where(map -> ((boolean) map.getOrDefault("isStudent",false)));
```
what we had done is that we passed a predicate (boolean value function) which tells the condition to retrieve across. You can form any type of condition using this predicate. If returned true, the query will include the document of whose data it is, Otherwise not.
**Example**:
```java
Document[] rahil = root.query().where(new Predicate<Map<String, ? super Object>>() {
    @Override
    public boolean test(Map<String, ? super Object> map) {
        return ((String) map.getOrDefault("github", "")).contains("e");
    }
});
```

You can also use this query on objects. Like this,
```java
Document[] documents = root.query().whereObject(Person.class, person -> person.id == 1); // [user1]
```
**CAUTION** : *Always Use `get default()` instead of `get()` method to avoid Exception*. If the key passed in `get(String key)` is not present in every document, It will return null which may lead to some sort of exception.

## Example
A all-in-one example will help you understand better. Here it is:-
```java
Map<String,Object> rahil = new HashMap<>();
rahil.put("github","@Errorxcode");
rahil.put("score",86);
rahil.put("isStudent",true);

Map<String,Object> shubam = new HashMap<>();
rahil.put("github","@shubhamp98");
rahil.put("score",72);
rahil.put("isStudent",false);

Map<String,Object> anas = new HashMap<>();
rahil.put("github","@anas43950");
rahil.put("score",98);
rahil.put("isStudent",true);

// Inserting data
root.document("rahil").setData(rahil);
root.document("shubam").setData(shubam);
root.document("anas").setData(anas);

// Reading data
String name = (String) root.document("rahil").getData().get("github");
int score = (int) root.document("shubam").getData().get("score");
boolean student = (boolean) root.document("anas").getData().get("isStudent");

// Updating data
root.document("rahil").update("score",90);
root.document("shubam").update("isStudent",true);
root.document("anas").update("isStudent",false);

// Deleting
root.document("anas").delete();
root.delete("shubam");
db.delete();
```

## That's it
That's all that you need to learn about the "Clorastore database". You have mastered the database, it's time to contribute now.