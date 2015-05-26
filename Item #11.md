####Override clone judiciously

Object's clone() method
```
protected native Object clone() throws CloneNotSupportedException;
```
Cloneable interface
```
public interface Cloneable {
}
```

**[General contract](http://grepcode.com/file/repository.grepcode.com/java/root/jdk/openjdk/6-b14/java/lang/Object.java#Object.clone%28%29) for the clone method**

Creates and returns a copy of this object. The precise meaning of “copy” may depend on the class of the object. The general intent is that, for any object x, the expression  
```x.clone() != x```  
will be true, and the expression  
```x.clone().getClass() == x.getClass()```  
will be true, but these are not absolute requirements. While it is typically the case that  
```x.clone().equals(x)```  
will be true, this is not an absolute requirement. Copying an object will typically entail creating a new instance of its class, but it may require copying of internal data structures as well. No constructors are called.

   * If you override the clone method in a nonfinal class, you should return an object obtained by invoking super.clone
      * super.clone() methods copys primitive values automatically
   * In practice, a class that implements Cloneable is expected to provide a properly functioning public clone() method.
   * clone() method functions as another constructor; you must ensure that it does no harm to the original object and that it properly establishes invariants on the clone

Example #1
```
public class Stack {
   private Object[] elements;
   private int size = 0;

   @Override public Stack clone() {
      try {
         Stack result = (Stack) super.clone();
         result.elements = elements.clone();
         return result;
      } catch (CloneNotSupportedException e) {
         throw new AssertionError();
      }
   }
}
```
