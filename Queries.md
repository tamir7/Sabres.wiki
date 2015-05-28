## Basic Queries

In many cases, `getInBackground` isn't powerful enough to specify which objects you want to retrieve. The `SabresQuery` offers different ways to retrieve a list of objects rather than just a single object.

The general pattern is to create a SabresQuery, put conditions on it, and then retrieve a List of matching SabresObjects using the `findInBackground` method with a `FindCallback`. For example, to retrieve movies with a particular directorName, use the `whereEqualTo` method to constrain the value for a key:

```java
SabresQuery<Movie> query = SabresQuery.getQuery(Movie.class);
query.whereEqualTo("directorName", "Quentin Tarantino");
query.findInBackground(new FindCallback<Movie>() {
    public void done(List<Movie> movies, SabresException e) {
        if (e == null) {
            Log.d("movies", "Retrieved " + movies.size() + " movies");
        } else {
            Log.d("movies", "Error: " + e.getMessage());
        }
    }
});
```

`findInBackground` works similarly to `getInBackground` in that it assures the database operations are done on a background thread, and runs its callback in the main thread.

## Query Constraints

There are several ways to put constraints on the objects found by a `SabresQuery`. You can filter out objects with a particular key-value pair with whereNotEqualTo:

```java
query.whereNotEqualTo("directorName", "Guy Ritchie");
```

You can give multiple constraints, and objects will only be in the results if they match all of the constraints. In other words, it's like an AND of constraints.

```java
query.whereNotEqualTo("directorName", "Guy Ritchie");
query.whereGreaterThan("rating", 8);
```

You can limit the number of results with `setLimit`. By default, results are not limited.

```java
query.setLimit(10); // limit to at most 10 results
```

If you want exactly one result, a more convenient alternative may be to use `getFirst` or `getFirstBackground` instead of using find.

```java
SabresQuery<Movie> query = SabresQuery.getQuery(Movie.class);
query.whereEqualTo("title", "Fight Club");
query.getFirstInBackground(new GetCallback<Movie>() {
    public void done(Movie movie, SabresException e) {
        if (object == null) {
            Log.d("movie", "The getFirst request failed.");
        } else {
            Log.d("movie", "Retrieved the movie.");
        }
    }
});
```

You can skip the first results with `setSkip`. This can be useful for pagination:

```java
query.setSkip(10); // skip the first 10 results
```

For sortable types like numbers and strings, you can control the order in which results are returned:

```java
// Sorts the results in ascending order by the rating field.
query.addAscendingOrder("rating");

// Sorts the results in descending order by the title field if the previous sort keys are equal.
query.addDescendingOrder("title");
```

For sortable types, you can also use comparisons in queries:

```java
// Restricts to rating < 8
query.whereLessThan("rating", 8);

// Restricts to rating <= 8
query.whereLessThanOrEqualTo("rating", 8);

// Restricts to rating > 8
query.whereGreaterThan("rating", 8);

// Restricts to rating >= 8
query.whereGreaterThanOrEqualTo("rating", 8);
```

If you want to retrieve objects matching several different values, you can use `whereContainedIn`, providing a collection of acceptable values. This is often useful to replace multiple queries with a single query. For example, if you want to retrieve movies made by any director in a particular list:

```java
String[] names = {"Guy Ritchie", "David Fincher", "Quentin Tarantino"};
query.whereContainedIn("directorName", Arrays.asList(names));
```

If you want to retrieve objects that do not match any of several values you can use `whereNotContainedIn`, providing an array of acceptable values. For example, if you want to retrieve movies from directors besides those in a list:

```java
String[] names = {"Guy Ritchie", "David Fincher", "Quentin Tarantino"};
query.whereNotContainedIn("directorName", Arrays.asList(names));
```

If you want to retrieve objects that have a particular key set, you can use `whereExists`. Conversely, if you want to retrieve objects without a particular key set, you can use `whereDoesNotExist`.

// Finds objects that have the rating set
query.whereExists("rating");

// Finds objects that don't have the rating set
query.whereDoesNotExist("rating");

You can restrict the fields returned by calling `selectKeys` with a list of keys. To retrieve documents that contain only the `title` and `rating` fields (and also special built-in field  objectId):

```java
SabresQuery<Movie> query = SabresQuery.getQuery(Movie.class);
query.selectKeys(Arrays.asList("title", "rating"));
List<Movie> results = query.find();
```

## Queries on Array Values

If a key contains an array value, you can search for objects where the key's array value contains a specific value by:

```java
// Find objects where the array in actors contains the string "Brad Pitt".
query.whereEqualTo("actors", "Brad Pitt");
```

You can also search for objects where the key's array value contains each of the values provided in a list:

```java
// Find objects where the array in actors contains all of the strings: "Brad Pitt", "Edward Norton" and "Helena Bonham Carter"
ArrayList<String> actors = new ArrayList<>();
numbers.add("Brad Pitt");
numbers.add("Edward Norton");
numbers.add("Helena Bonham Carter");
query.whereContainsAll("actors", actors);
```

## Queries on String Values
Use whereStartsWith to restrict to string values that start with a particular string. Internally it uses the LIKE sqlite operator, this is indexed so it is efficient for large datasets:

```java
// Finds movies that start with "Fight".
SabresQuery<Movie> query = SabresQuery.getQuery(Movie.class);
query.whereStartsWith("title", "Fight");
```

## Relational Queries

If you want to retrieve objects where a field matches a particular SabresObject, you can use whereEqualTo just like for other data types. For example, if each `Movie` has a `Director` object in its director field, you can fetch movies for a particular director:

```java
// Assume SabresObject director was previously created.
SabresQuery<Movie> query = SabresQuery.getQuery(Movie.class);
query.whereEqualTo("director", director);

query.findInBackground(new FindCallback<Movie>() {
    public void done(List<Movie> movies, SabresException e) {
        if (e == null) {
            // movies list contains all movies with the given director.
        }
    }
});
```

In some situations, you want to return multiple types of related objects in one query. You can do this with the include method. For example, let's say you are retrieving the ten most rated movies, and you want to retrieve their directors at the same time:

```java
SabresQuery<Movie> query = SabresQuery.getQuery(Movie.class);

// Order by rating
query.orderByDescending("rating");

// Only retrieve the first ten
query.setLimit(10);

// Include the director data with each movie
query.include("director");

query.findInBackground(new FindCallback<Movie>() {
    public void done(List<Movie> movies, SabresException e) {
        if (e == null) {
            // movies contain the 10 most highly rated films, and the "director" field is populated.
            for (Movie movie : movies) {
                Director director = movie.getSabresObject("director");
                Log.e("Best Director", director.getString("name"));
            }
        }
    }
});
```

## Counting Objects

If you just need to count how many objects match a query, but you do not need to retrieve all the objects that match, you can use count instead of find. For example, to count how many movies a particular director directed:

```java
SabresQuery<Movie> query = SabresQuery.getQuery(Movie.class);
query.whereEqualTo("directorName", "Guy Ritchie");
query.countInBackground(new CountCallback() {
    public void done(Long count, SabresException e) {
        if (e == null) {
            // The count request succeeded. Log the count
            Log.d("Director", "Guy Ritchie has directed " + count + " movies");
        } else {
            // The request failed
        }
    }
});
```

## Compound Queries

If you want to find objects that match one of several queries, you can use `SabresQuery.or` method to construct a query that is an or of the queries passed in. For instance if you want to find movies who either have a high rating or a low rating, you can do:

```java
SabresQuery<Movie> highRating = SabresQuery.getQuery(Movie.class);
highRating.whereGreaterThan("rating", 9);

SabresQuery<Movie> lowRating = SabresQuery.getQuery(Movie.class);
lowRating.whereLessThan("rating", 5);

List<SabresQuery<Movie>> queries = new ArrayList<>>();
queries.add(highRating);
queries.add(lowRating);

SabresQuery<Movie> mainQuery = SabresQuery.or(queries);
mainQuery.findInBackground(new FindCallback<Movie>() {
    public void done(List<Movie> movies, SabresException e) {
        if (e == null) {
            // your results.
        }
    }
});
```

Note that Sabres does not support non-filtering constraints (e.g. setLimit, skip, orderBy..., include) in the subqueries of the compound query.
