##Write doc comments for all exposed API elements
**Javadoc generates API documentation automatically from source code with specially formatted documentation comments, more commonly known as doc comments**

[How to write doc comments](http://www.oracle.com/technetwork/articles/java/index-137868.html)

The doc comment for a method should describe succinctly the contract between the method and its client

```java
/**
 * Returns the element at the specified position in this list. *
 * <p>This method is <i>not</i> guaranteed to run in constant
 * time. In some implementations it may run in time proportional * to the element position.
 *
 * @param index index of element to return; must be
 * non-negative and less than the size of this list
 * @return the element at the specified position in this list
 * @throws IndexOutOfBoundsException if the index is out of range
 *         ({@code index < 0 || index >= this.size()})
 */
E get(int index);
```
