### Description
List represents an ordered sequence of values where some value may occur more than one time.

ArrayList is one of the List implementations built atop an array, which is able to dynamically grow and shrink as you add/remove elements. Elements could be easily accessed by their indexes starting from zero.

ArrayList is a generic class, so you can parameterize it with any type you want and the compiler will ensure that, for example, you will not be able to put Integer values inside a collection of Strings. Also, you don't need to cast elements when retrieving them from a collection.

It is good practice to use generic interface List as a variable type, because it decouples it from a particular implementation. see 2.

***


### Constructors

        1. Reference type is same as object type which is ArrayList 
        ArrayList<String> list = new ArrayList<>();

        2. Reference type is generic interface List (recommended)
        List<String> list = new ArrayList<>();

        3. Converting Arrays into List - modifiable list
        List<Integer> list = new ArrayList<>(Arrays.asList(2,5,3,6,9,3));

        4. Fixed Size List - cannot be modified
        List<String> list = Arrays.asList("A", "B", "C", "D", "E");

        5. Constructor accepting collection
        Collection<Integer> numberCollection = IntStream.range(0,10).boxed().collect(Collectors.toList());
        List<Integer> list = new ArrayList<>(numberCollection);

***


### Methods

**Add an element**

Add element to the end of the list - <br>
`list.add(5);`

Add element to a specific position/index -<br>
`list.add(0, 5); 0 - index, 5 - value`

add() method returns boolean<br>

**Get an element**<br>
Get method returns the value at the index<br>
`list.get(int index)`<br>
`list.get(0);`

**Remove an element**

Remove method removes an element from provided index location<br>
`list.remove(0); - removes first element of the list`<br>
remove() returns element value which got removed<br>

**Search an Element**

Find index of a value or find last index of a value <br>
`list.indexOf(5);`<br>
`list.lastIndexOf(5);`

***

### Iterating over List

**Iterator**

`Iterator<Integer> iterator = list.iterator();`<br>
  `while(iterator.hasNext()){`<br>
        `System.out.print(iterator.next());`<br>
  `}`<br>

**ListIterator**

ListIterator can be used for backward traversal using `hasPrevious() and previous()`<br>
We can provide a starting position which in this case is the end of the List<br>

`ListIterator<Integer> listIterator = list.listIterator(list.size());`<br>
        `while(listIterator.hasPrevious()){`<br>
            `System.out.print(listIterator.previous());`<br>
        `}`<br>

### Collections Utility methods (java.util.Collections)-

`1. Collections.min(list);`<br>
`2. Collections.max(list);`<br>
`3. Collections.sort(list);`<br>
`4. Collections.reverse(list);`<br>
`5. Collections.swap(list, int i, int j); - i,j are index`<br>

### How to print all elements of list 

`list.stream().foreach(System.out::print);`<br>
`list.stream().distinct().foreach(System.out::print);`