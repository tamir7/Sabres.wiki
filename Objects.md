# Objects

## The SabresObject

Storing data in Sabres is built around the `SabresObject`. Each `SabresObject` contains key-value pairs of Sabres compatible data. This data is schemaless, which means that you don't need to specify ahead of time what keys exist on each `SabresObject`. You simply set whatever key-value pairs you want, and Sabres will store it.

For example, let's say you're building a movie database. A single `SabresObject` could contain:

` Title: "Fight Club", Rating: 8.9, ViewCount: 6`

Keys must be alphanumeric strings. Values can be strings, numbers, booleans, or even arrays and objects. A Full list is supported types is found [here][www.fill_it_later.com].

`SabresObject` is an abstract class and should be extended by custom classes.

```java
public class Movie extends SabresObject {
}
```

## Saving Objects

Let's say you want to save the `Movie` described above to `Sabres`. The interface is similar to a `Map`, plus the `saveInBackground` method:

```java
Movie movie = new Movie();
movie.put("title", "Fight Club");
movie.put("rating", 8.9);
movie.put("viewCount", 6);
movie.saveInBackground();
```

There are a few fields you don't need to specify that are provided as a convenience. `objectId` is a unique identifier for each saved object. `createdAt` and `updatedAt` represent the time that each object was created and last modified in the database. Each of these fields is filled in by `Sabres`, so they don't exist on a `SabresObject` until a save operation has completed.

## Retrieving Objects

Saving data to `Sabres` is fun, but it's even more fun to get that data out again. If you have the objectId, you can retrieve the whole `SabresObject` using a `SabresQuery`:

```java
SabresQuery<Movie> query = SabresQuery.getQuery(Movie.class);
query.getInBackground(3 /* this is the objectId */, new GetCallback<Movie>() {
    @Override
    public void done(Movie movie, SabresException e) {
        if (e == null) {
            // got movie.
        } else {
            // something went wrong.
        }
    }
});
```

To get the values out of the `SabresObject`, there's a `getX` method for each data type:

```java
String title = movie.getString("title");
Double rating = movie.getDouble("rating");
Integer viewCount= movie.getInt("viewCount");
```

The three special values have their own accessors:

```java
Long objectId = movie.getObjectId();
Date updatedAt = movie.getUpdatedAt();
Date createdAt = movie.getCreatedAt();
```

If you need to refresh an object you already have with the latest data that is in `Sabres`, you can call the `fetchInBackground` method like so:

```java
movie.fetchInBackground(new FetchCallback() {
    @Override
    public void done(SabresException e) {
        if (e == null) {
            // object fetched.
        } else {
            // something went wrong.
        }
    }
});
```

The code in the `FetchCallback` will be run on the main thread.

## Updating Objects

Updating an object is simple. Just set some new data on it and call one of the save methods. Assuming you have saved the object and have the objectId, you can retrieve the `SabresObject` using a `SabresQuery` and update its data:

```java
SabresQuery<Movie> query = SabresQuery.getQuery(Movie.class);

// Retrieve the object by id
query.getInBackground(3, new GetCallback<Movie>() {
    public void done(Movie movie, SabresException e) {
        if (e == null) {
            movie.put("rating", 9.1)
            movie.put("viewCount" , 7);
            movie.saveInBackground();
        }
    }
});
```

Sabres automatically figures out which data has changed so only "dirty" fields will be saved.

## Counters

The above example contains a common use case. The "viewCount" field is a counter that we'll need to continually update with the number of times the movie was watched. Using the above method works but it's cumbersome and can lead to problems if you have multiple threads trying to update the same counter.

To help with storing counter-type data, Sabres provides methods that increment (or decrement) any number field. So, the same update can be rewritten as: 

```java
movie.increment("viewCount");
movie.saveInBackground();
```

You can also increment (or decrement) by any amount using `increment(key, amount)`.

## Arrays

To help with storing array data, there are two operations that can be used to atomically change an array field:

+ `add` and `addAll` append the given objects to the array. Only Unique object or values will be saved.

+ `removeAll` removes all instances of the given objects from an array field.

For example, we can add items to the set-like "actors" field like so:

```java
movie.addAll("actors", Arrays.asList("Brad Pitt", "Edward Norton"));
movie.saveInBackground();
```

## Deleting Objects

To delete an object from Sabres:

```java
movie.deleteInBackground();
```

If you want to run a callback when the delete is confirmed, you can provide a `DeleteCallback` to the `deleteInBackground` method. If you want to block the calling thread, you can use the `delete` method.

You can delete a single field from an object with the `remove` method:

```java
// After this, the rating field will be empty
movie.remove("rating");

// Saves the field deletion to Sabres
movie.saveInBackground();
```


