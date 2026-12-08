# Utils classes
No dependencies. These are a couple of helper java classes I often use in my projects. They are written with a preference for speed of execution. Here are some that you might find most useful:

## Installation

```xml
<dependency>
	<groupId>net.clementlevallois.utils</groupId>
	<artifactId>utils-core</artifactId>
	<version>0.13</version>
</dependency>
```

Or [check on Maven](https://central.sonatype.com/artifact/net.clementlevallois.utils/utils-core) to see the latest version.


## Release
* 2023, April 13: version 0.13. Switched the backing map to `ConcurrentHashMap`. `addOne` and `addSeveral` read and then write the count. Concurrent updates to the same element can lose increments.

* 2022, March 28: version 0.12. Added a method that removes repeated chars in a string but keeps accents and diacritics
* 2022, March 24: release as a Maven artifact is attempted with a new versioning starting at 0.11

### Clock.java
A simple way to measure the execution time of part of your code, not for benchmark but to read in your logs. Outputs to System.out

### Multiset
Convenience class replacing the Multiset by Guava (when I realized I imported Guava just for this class).

### FindAllPairs
USeful to count all co-occurrences in a set of elements. Not multithreaded but still very optimized.

### License

[MIT License](LICENSE).
