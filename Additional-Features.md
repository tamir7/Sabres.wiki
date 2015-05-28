Things I think about implementing or fixing.

+ **SabresFile**: Implement an option to save and retrieve file objects.

+ **Advanced Relational queries**: whereMatchesQuery like constraints.

+ **Optimize batch operations**: Some of the *allInBackground can be written better.

+ **selectKeys for include**: implement include(String key, List<String> selectKeys).

+ **GeoQueries**: I really don't want to do that.
 
+ **Include for Lists**: Currently, you need to fetchAll on the results of a SabresObject list.

+ **Importing and Exporting**: Not sure why I would want to do that.

+ **Multi level include**: so I could do include("actor.latestMovie.director").

+ **Virtual Keys**: That's not in Parse API, but I thought it would be nice to be able to tell Sabres to build a key-value pair where the value is a calculated (by Sabres) property. (via some query).