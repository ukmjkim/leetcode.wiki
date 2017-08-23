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

* Double To String 2 Decimal Places Examples
* Prime Number Program in
* Tutorial - Read Input From Console
* Integer To String Examples
* Read Text File Examples
* Double To String Examples
* Tutorial - Setup Your Windows Development Environment
* Tutorial - Primitive Types
* Array to List Examples
* String To Long Examples
* String To Integer Examples
* Tutorial - Simple Hello World Application
* Split String Into ArrayList Examples
* String Split Dot Or Period Examples
* Double To String Without Exponential Scientific Notation
* Integer To String With Commas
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

* Long To String Examples
* Sort Array Examples
* Float To String 2 Decimal Places Examples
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
* String Replace Tutorial And Examples
* String To Float Examples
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

* Float To String Without Exponential Scientific Notation
* Left Pad String With Zeros Examples
* Array Length Examples
* String Length Examples
* String Contains Examples
* String Split Pipe Examples
* String Split Space Or Whitespace Examples
* Left Pad String With Spaces Examples
* Left Pad String Examples
* String Split Limit Examples
* Float To String Examples
* Integer To Fixed Length String Examples
* String Split Newline Examples
* Integer To String With Leading Zeros
* Tutorial - Variables and Assignment Statements
* String Split Tutorial And Examples
* String To Double Examples
* Double To Int
* Substring Examples
* Array To String
* String Split Count Examples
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
