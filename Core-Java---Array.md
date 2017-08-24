* Check If Array Contains A Certain Value
```
   public static boolean contains(Integer[] arr, Integer item) {
      List<Integer> list = Arrays.asList(arr);
      Set<Integer> set = new HashSet<Integer>(list);
      return set.contains(item);
   }
```

```
   public static boolean contains(Integer[] arr, Integer item) {
      return Arrays.stream(arr).anyMatch(item::equals);
   }
```

* Array to List Examples

* Split String Into ArrayList Examples

* List to Array Examples
```
List<String> myList = new ArrayList<String>();
myList.add("Apple");
myList.add("Banana");
myList.add("Orange");
String[] myArray = myList.toArray(new String[0]);
```

```
List<String> myList = new ArrayList<String>();
myList.add("Apple");
myList.add("Banana");
myList.add("Orange");
String[] myArray = myList.stream().toArray(String[]::new);
```

* Sort Array Examples
* * Sort Portion of Array Using Arrays.sort()
```
int[] myArray = { 5, 2, 7, 3, 9, 1, 4, 11 };
Arrays.sort(myArray, 2, 6);
System.out.println(Arrays.toString(myArray));
```

* * Sort Array of Custom Class Using Arrays.sort()
```
import java.util.Arrays;
public class Test {
   public static void main(String[] args) {
      Person[] myArray = new Person[5];
      myArray[0] = new Person("John", 5);
      myArray[1] = new Person("Peter", 2);
      myArray[2] = new Person("Anthony", 15);
      myArray[3] = new Person("Sally", 8);
      myArray[4] = new Person("Cory", 7);
      Arrays.sort(myArray);
      System.out.println(Arrays.toString(myArray));
   }
}
public class Person implements Comparable<Person> {
   String name;
   int age;
   public Person(String name, int age) {
      this.name = name;
      this.age = age;
   }
   public String toString() {
      return "[name: " + name + ", age: " + age + "]";
   }
   @Override
   public int compareTo(Person o) {
      return Integer.valueOf(age).compareTo(o.age);
   }
}
```
* * Sort Array of Custom Class Using Arrays.sort() and Custom Comparator
```
import java.util.Arrays;
public class Test {
   public static void main(String[] args) {
      Person[] myArray = new Person[5];
      myArray[0] = new Person("John", 5);
      myArray[1] = new Person("Peter", 2);
      myArray[2] = new Person("Anthony", 15);
      myArray[3] = new Person("Sally", 8);
      myArray[4] = new Person("Cory", 7);
      Arrays.sort(myArray, Person.NAME_COMPARATOR);
      System.out.println(Arrays.toString(myArray));
      Arrays.sort(myArray, Person.AGE_COMPARATOR);
      System.out.println(Arrays.toString(myArray));
   }
}
import java.util.Comparator;
public class Person {
   public static Comparator<Person> AGE_COMPARATOR = new Comparator<Person>() {
      @Override
      public int compare(final Person o1, final Person o2) {
         return Integer.valueOf(o1.age).compareTo(o2.age);
      }
   };
   public static Comparator<Person> NAME_COMPARATOR = new Comparator<Person>() {
      @Override
      public int compare(final Person o1, final Person o2) {
         return o1.name.compareTo(o2.name);
      }
   };
   String name;
   int age;
   public Person(String name, int age) {
      this.name = name;
      this.age = age;
   }
   public String toString() {
      return "[name: " + name + ", age: " + age + "]";
   }
}
```

* * Sort Array In Descending Order Using Arrays.sort()
```
import java.util.Arrays;
import java.util.Comparator;
public class Test {
   public static void main(String[] args) {
      Integer[] myArray = { 5, 2, 7, 3, 9 };
      Arrays.sort(myArray, new Comparator<Integer>(){
         @Override
         public int compare(Integer arg0, Integer arg1) {
            return -1 * arg0.compareTo(arg1);
         }});
      System.out.println(Arrays.toString(myArray));
   }
}
```

* * Sort Array Using Custom Logic
```
import java.util.Arrays;
public class Test {
   public static void bubbleSort(Integer[] arr) {
      int j = 0;
      Integer tmp;
      boolean sorted = false;
      while (!sorted) {
         sorted = true;
         j++;
         for (int i = 0; i < arr.length - j; i++) {
            if (arr[i].compareTo(arr[i + 1]) > 0) {
               tmp = arr[i];
               arr[i] = arr[i + 1];
               arr[i + 1] = tmp;
               sorted = false;
            }
         }
      }
   }
   public static void main(String[] args) {
      Integer[] myArray = { 5, 2, 7, 3, 9 };
      bubbleSort(myArray);
      System.out.println(Arrays.toString(myArray));
   }
}
```


* ArrayList To Array
```
   public static void main(String[] args) {
      String[] myArray = { "Apple", "Banana", "Orange" };
      List<String> myList = new ArrayList<String>(Arrays.asList(myArray));
      myList.add("Guava");
   }
```

* String Array Examples
* Int Array Examples

* Print Array Examples
```
   private static void printArray(int[] anArray) {
      System.out.println(Arrays.toString(anArray));
   }
```

```
   private static void printArray(int[][][] anArray) {
      System.out.println(Arrays.deepToString(anArray));
   }
```

* Array Length Examples
* Array To String
* Split String Into Array Of Integers Example
```
   public static void main(String[] args) {
      String sampleString = "Cat,Dog,Elephant";
      String[] items = sampleString.split(",");
      List<String> itemList = new ArrayList<String>(Arrays.asList(items));
      itemList.add("Fox");
      System.out.println(itemList);
   }
```

* Initialize Array Examples
