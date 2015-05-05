javimmutable-collections contains a variety of fully immutable collections designed to suit different needs in an application.  This page describes the various collections (as of version 1.5) and their general performance characteristics.  For each collection the summary lists the JImmutables factory method used to create an instance, the general algorithmic complexity of the collection, and a description of the collection's uses and characteristics.

The complexity is expressed in big-oh notation which means "on the order of" or "within some constant multiple of" the value in parentheses.  logX(n) means log to the base X of the number of elements in the collection.  To give an idea of scale log32(100000) is 3.3 while log2(100000) is 16.6.  "Within some constant factor" means that there will be fixed costs associated with the implementation so one algorithm with a given big-oh complexity might be 2-3 times faster than another with the same complexity.

Generally speaking ArrayList will be much faster than JImmutableList since it simply updates an array but for most algorithms the difference will not be significant to overall run time.  JImmutableMaps are generally comparable in performance (i.e. within acceptable limits for most algorithms) to java.util.Maps.  See the [Comparative Performance](https://github.com/brianburton/java-immutable-collections/wiki/Comparative-Performance) page for an idea of how the immutable maps and arrays compare to java.util.Maps.

**Factory:** JImmutables.map()  
**Complexity:** O(log32(n))  
**Description:** A hash map using hashCode() and equals() methods of keys.  Keys and values are stored in hash mapped array tries using linked lists for collision handling (two keys having same hash code).  Performance scales roughly linearly with size of the collection since depth of the trie never exceeds 7 levels.  Intended as a replacement for java.util.HashMap.  Cursors visit elements in an unspecified order.  

**Factory:** JImmutables.sortedMap()  
**Complexity:** O(log2(n))  
**Description:** A tree map using a Comparator object to sort and compare keys.  Keys and values are stored in 2-3 trees.  Intended as a replacement for java.util.TreeMap.  Cursors visit elements in sort order of keys as specified by the Comparator.  

**Factory:** JImmutables.insertOrderMap()  
**Complexity:** O(2 * log32(n))  
**Description:** A hash map using hashCode() and equals() methods of keys.  Keys and values are stored in hash mapped array tries using linked lists for collision handling (two keys having same hash code).  A second integer trie is also used to govern cursor order.  Performance scales roughly linearly with size of the collection since depth of the trie never exceeds 7 levels.  Perhaps as much as twice the overhead of a map() since it maintains two data structures internally.  Intended as a replacement for java.util.LinkedHashMap.  Cursors visit elements in the order they were originally inserted into the map.

**Factory:** JImmutables.stack()  
**Complexity:** O(1) inserts/deletes at head, O(n) searches  
**Description:** A singly linked linear list of elements maintained in reverse insertion order.  Extremely fast inserts and deletes from the head but searches require looping through all elements to find a match.  Does not support insertion or deletion inside the list.  Useful as a stack or a fast temporary list of items where LIFO order is acceptable.  Cursors visit elements in LIFO (last in first out) order.

**Factory:** JImmutables.list()  
**Complexity:** O(log32(n))  
**Description:** A "list" implemented internally as an integer mapped trie.  Allows elements to be inserted or removed only at either end of the list.  Allows elements to be replaced anywhere within the list.  Intended as a replacement for java.util.List.  Cursors visit elements in order by index.

**Factory:** JImmutables.ralist()  
**Complexity:** O(log2(n))  
**Description:** A "list" implemented internally as a 2-3 tree.  Allows elements to be inserted, removed, and updated anywhere within the list.  Intended as a replacement for java.util.List in algorithms that require insertion or removal from the middle of the list.  Otherwise use list().  Cursors visit elements in order by index.

**Factory:** JImmutables.set()  
**Complexity:** O(log32(n))  
**Description:** A set implemented internally using a hash map.  Keys are stored in hash mapped array tries using hashCode() and equals() methods to compare keys.  Intended as a replacement for HashSet.  Cursors visit elements in an unspecified order.

**Factory:** JImmutables.sortedSet()  
**Complexity:** O(log2(n))  
**Description:** A set implemented internally using a 2-3 tree.  Keys are compared using a Comparator.  Intended as a replacement for TreeSet.  Cursors visit elements in sort order of keys as specified by the Comparator.

**Factory:** JImmutables.insertOrderSet()  
**Complexity:** O(2 * log32(n))  
**Description:** A set implemented internally using an integer trie for sort order and a hash mapped trie for searching.  Performance scales roughly linearly with size of the collection since depth of the trie never exceeds 7 levels.  Perhaps as much as twice the overhead of a set() since it maintains two data structures internally.  Intended as a replacement for java.util.LinkedHashSet.  Cursors visit elements in the order they were originally inserted into the map. 

**Factory:** JImmutables.listMap()  
**Complexity:** O(log32(n))  
**Description:** A hash map mapping keys to JImmutableLists.  Performance similar to JImmutables.map().  Cursors visit elements in an unspecified order.

**Factory:** JImmutables.sortedListMap()  
**Complexity:** O(log2(n))  
**Description:** A sorted map mapping keys to JImmutableLists.  Performance similar to JImmutables.sortedMap().  Cursors visit elements in sort order of keys as specified by the Comparator.

**Factory:** JImmutables.array()  
**Complexity:** O(log32(n))  
**Description:** A sparse array allowing any integer (positive or negative) as index.  Indexes do not need to be consecutive and the array allocates memory only for indexes actually inserted into the array.  Implemented internally as an integer trie with 32-way branching.  Cursors visit elements in order by index with negative indexes visited before positive indexes.  No direct java.util analog but similar to a TreeMap<Integer, T> but with better performance.