# Containment Cache

_Data structure that organizes sets of elements so that one can query for subsets/supersets efficiently._

Everything is organized around the `IContainmentCache` interface, which describes the main data structure. We also provide simple decorators to make a cache thread safe.

## References
* **Fréchette, Alexandre, and Newman, Neil, and Leyton-Brown, Kevin.** "_Solving the station repacking problem._" IJCAI. 2015. To appear
* **Hoffmann, Jörg, and Jana Koehler.** "_A new method to index and query sets._" IJCAI. 1999.