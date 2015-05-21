####Avoid finalizers

Finalizer or Finalize Methods
  * http://en.wikipedia.org/wiki/Finalizer
  * http://docs.oracle.com/javase/7/docs/api/java/lang/Object.html#finalize%28%29

Why?
  * No guarantee that finalizers will get executed promptly
    * never do anything time-critical in a finalizer
  * No guarantee that they’ll get executed at all
  * Severe performance penalty for using finalizers
    * Object creation and deletion slowed down
