####Consider implementing Comparable
Comparable interface
```
public interface Comparable<T> {
       int compareTo(T t);
}
```
By implementing Comparable, you allow your class to interoperate with all of the many generic algorithms and collection implementations that depend on this interface
```
public class WordList {
   public static void main(String[] args) {
      Set<String> s = new TreeSet<String>();
      Collections.addAll(s, args);
      System.out.println(s);
   }
}
```

General Contract
   * Symmetric ```sgn(x.compareTo(y)) == -sgn(y.compare- To(x))```
   * Transitive ```(x.compareTo(y) > 0 && y.compareTo(z) > 0) implies x.compareTo(z) > 0```
   * ```compareTo(y) == 0```implies that ```sgn(x.compareTo(z)) == sgn(y.compareTo(z))```
   * It is strongly recommended, but not strictly required, that ```(x.compareTo(y) == 0) == (x.equals(y))```
