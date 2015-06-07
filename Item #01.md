##Consider static factory methods instead of constructors

####Advantages
   1. Meaningful name for each constructor
   ```java
   BigInteger.probablePrime()
   ```
   2. No need to create object every time if it's unnecessary
      * Choose to use cached object or create a new one
   3. Possible to return subclass object
      * i.e) http://grepcode.com/file/repository.grepcode.com/java/root/jdk/openjdk/6-b14/java/util/Collection.java#Collection
   4. Easy to create parameterized type object
   ```java
   public static <K, V> HashMap<K, V> newInstance() {
      return new HashMap<K, V>();
   }

   Map<String, List<String>> m = HashMap.newInstance();
   ```

####Disadvantages
   1. Impossible to make subclass if a class is consist of static factory method without any public or protected constructor
   2. Hard to distinguish between static factory method and static method

####Naming Convention
```java
valueOf()
of()
getInstance()
newInstance()
getType()
newType()
```

Consider to make static factory method for each class because it has lots of advantages.
