The JImmutableStressTest is a test program designed to weed out hard-to-find bugs in the library. It runs an infinite loop that feeds data to every implementation of every JImmutable Collection type, queries the data, and then deletes the data to verify that the collection always contains what it should. The goal of the StressTest is to find any problems that were not caught in the unit tests.

The StressTestLoop has a StressTest for every JImmutable data type: JImmutableArray, JImmutableListMap, JImmutableList, JImmutableMap, JImmutableMultiset, JImmutableRandomAccessList, JImmutableSetMap, JImmutableSet, and JImmutableStack.  Each StressTestable then tests each implementation of its corresponding data type.  For example, JImmutableMapListStressTest tests the JImmutableHashListMap, JImmutableInsertOrderListMap, and the JImmutableTreeListMap.

Some base classes are run by two different StressTests.  For example, JImmutableHashMultiset is tested by the JImmutableSetStressTest and the JImmutableMultisetStressTest.  This is because JImmutableMultiset implements JImmutableSet. It is both a set and a multiset, so it is tested as both.

Every StressTest follows this same general structure:

~~~~~
int size = random.nextInt(100000);
for (int loops = 1; loops <= 6; ++loops) {
	growing phase
	updating phase*
	shrinking phase
	contains phase*
}
cleanup phase
~~~~~

*not in every StressTest

By the end of the for loop, the size of the JImmutable collection being tested should match the int size. During each loop, the collection will be grown by a sixth of size. The growing phase calls the collections insert methods randomly until it has grown by one third of size. This phase is in every StressTest.  The updating phase is only used by StressTests for collections such as JImmutableMap, whose values can be changed without effecting the size of the collection.  In this phase, existing values are replaced with new ones.  For example, a key already in the JImmutableMap being tested would be picked at random and assigned a new value.  The shrining phase calls the collections delete methods randomly until it has shrunk by one sixth of size.  This phase is in every StressTest.  The contains phase tests methods that do not change the size of the collection (ex. contains, containsAll, get, find, etc.).  The StressTest randomly tests these methods to ensure that the expected result is returned.  The cleanup phase runs once the for loop has completed and the collection has reached its goal size.  This phase empties the collection of all values by randomly calling methods that reduce its size.