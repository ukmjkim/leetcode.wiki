http://javadevnotes.com/java-sort-array-examples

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
