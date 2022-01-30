List represents an ordered sequence of values where some value may occur more than one time.

ArrayList is one of the List implementations built atop an array, which is able to dynamically grow and shrink as you add/remove elements. Elements could be easily accessed by their indexes starting from zero

        1. Reference type is same as object type which is ArrayList 
        ArrayList<String> list1 = new ArrayList<>();

        2. Reference type is generic interface List (recommended)
        List<String> list2 = new ArrayList<>();

        3. Converting Arrays into List - modifiable list
        List<Integer> list = new ArrayList<>(Arrays.asList(2,5,3,6,9,3));

        4. Constructor accepting collection
        Collection<Integer> numberCollection = IntStream.range(0,10).boxed().collect(Collectors.toList());
        List<Integer> list = new ArrayList<>(numberCollection);
