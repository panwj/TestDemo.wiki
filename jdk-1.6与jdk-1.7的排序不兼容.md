### 官方给出的不兼容文档
Area: API: Utilities  
Synopsis: Updated sort behavior for Arrays and Collections may throw an IllegalArgumentException  
Description: The sorting algorithm used by java.util.Arrays.sort and (indirectly) by java.util.Collections.sort has been replaced.   
The new sort implementation may throw an IllegalArgumentException if it detects a Comparable that violates the Comparable contract.   
The previous implementation silently ignored such a situation.  
If the previous behavior is desired, you can use the new system property, java.util.Arrays.useLegacyMergeSort,   
to restore previous mergesort behavior.  
Nature of Incompatibility: behavioral  
RFE: 6804124  

描述的意思是说，java.util.Arrays.sort(java.util.Collections.sort调用的也是此方法)方法中的排序算法在JDK7中已经被替换了。如果违法了比较的约束新的排序算法也许会抛出llegalArgumentException异常。JDK6中的实现则忽略了这种情况

抛出的异常：
````java
Caused by: java.lang.IllegalArgumentException: Comparison method violates its general contract!
                                                       at java.util.TimSort.mergeLo(TimSort.java:761)
                                                       at java.util.TimSort.mergeAt(TimSort.java:497)
                                                       at java.util.TimSort.mergeCollapse(TimSort.java:424)
                                                       at java.util.TimSort.sort(TimSort.java:210)
                                                       at java.util.Arrays.sort(Arrays.java:1998)
                                                       at java.util.Collections.sort(Collections.java:1900)
````
因为：java版本问题，java1.7使用TimSort，而TimSort发现comparable违反Comparable contract会抛出

### jdk 1.6

Sorts the specified array of objects according to the order induced by the specified comparator. All elements in the array must be mutually comparable by the specified comparator (that is, c.compare(e1, e2) must not throw a ClassCastException for any elements e1 and e2 in the array).
This sort is guaranteed to be stable: equal elements will not be reordered as a result of the sort.
The sorting algorithm is a modified mergesort (in which the merge is omitted if the highest element in the low sublist is less than the lowest element in the high sublist). This algorithm offers guaranteed n*log(n) performance.
Parameters:
a the array to be sorted
c the comparator to determine the order of the array. A null value indicates that the elements' natural ordering should be used.

Throws:
java.lang.ClassCastException if the array contains elements that are not mutually comparable using the specified comparator.

````java
1217
1218    public static <T> void More ...sort(T[] a, Comparator<? super T> c) {
1219        T[] aux = (T[])a.clone();
1220        if (c==null)
1221            mergeSort(aux, a, 0, a.length, 0);
1222        else
1223            mergeSort(aux, a, 0, a.length, 0, c);
1224    }
````

Compares its two arguments for order. Returns a negative integer, zero, or a positive integer as the first argument is less than, equal to, or greater than the second.
In the foregoing description, the notation sgn(expression) designates the mathematical signum function, which is defined to return one of -1, 0, or 1 according to whether the value of expression is negative, zero or positive.

The implementor must ensure that sgn(compare(x, y)) == -sgn(compare(y, x)) for all x and y. (This implies that compare(x, y) must throw an exception if and only if compare(y, x) throws an exception.)

The implementor must also ensure that the relation is transitive: ((compare(x, y)>0) && (compare(y, z)>0)) implies compare(x, z)>0.
Finally, the implementor must ensure that compare(x, y)==0 implies that sgn(compare(x, z))==sgn(compare(y, z)) for all z.

It is generally the case, but not strictly required that (compare(x, y)==0) == (x.equals(y)). Generally speaking, any comparator that violates this condition should clearly indicate this fact. The recommended language is "Note: this comparator imposes orderings that are inconsistent with equals."

Parameters:
o1 the first object to be compared.
o2 the second object to be compared.

Returns:
a negative integer, zero, or a positive integer as the first argument is less than, equal to, or greater than the second.
Throws:
java.lang.ClassCastException if the arguments' types prevent them from being compared by this comparator.

````java
136
137    int More ...compare(T o1, T o2);
````

### jdk1.7

Sorts the specified list according to the order induced by the specified comparator. All elements in the list must be mutually comparable using the specified comparator (that is, c.compare(e1, e2) must not throw a ClassCastException for any elements e1 and e2 in the list).
This sort is guaranteed to be stable: equal elements will not be reordered as a result of the sort.
The specified list must be modifiable, but need not be resizable.
Implementation note: This implementation is a stable, adaptive, iterative mergesort that requires far fewer than n lg(n) comparisons when the input array is partially sorted, while offering the performance of a traditional mergesort when the input array is randomly ordered. If the input array is nearly sorted, the implementation requires approximately n comparisons. Temporary storage requirements vary from a small constant for nearly sorted input arrays to n/2 object references for randomly ordered input arrays.
The implementation takes equal advantage of ascending and descending order in its input array, and can take advantage of ascending and descending order in different parts of the same input array. It is well-suited to merging two or more sorted arrays: simply concatenate the arrays and sort the resulting array.
The implementation was adapted from Tim Peters's list sort for Python ( TimSort). It uses techiques from Peter McIlroy's "Optimistic Sorting and Information Theoretic Complexity", in Proceedings of the Fourth Annual ACM-SIAM Symposium on Discrete Algorithms, pp 467-474, January 1993.
This implementation dumps the specified list into an array, sorts the array, and iterates over the list resetting each element from the corresponding position in the array. This avoids the n2 log(n) performance that would result from attempting to sort a linked list in place.

Parameters:
list the list to be sorted.
c the comparator to determine the order of the list. A null value indicates that the elements' natural ordering should be used.

Throws:
java.lang.ClassCastException if the list contains elements that are not mutually comparable using the specified comparator.
java.lang.UnsupportedOperationException if the specified list's list-iterator does not support the set operation.
java.lang.IllegalArgumentException (optional) if the comparator is found to violate the Comparator contract

````java
214 
215     public static <T> void More ...sort(List<T> list, Comparator<? super T> c) {
216         Object[] a = list.toArray();
217         Arrays.sort(a, (Comparator)c);
218         ListIterator i = list.listIterator();
219         for (int j=0; j<a.length; j++) {
220             i.next();
221             i.set(a[j]);
222         }
223     }
````

Sorts the specified array of objects according to the order induced by the specified comparator. All elements in the array must be mutually comparable by the specified comparator (that is, c.compare(e1, e2) must not throw a ClassCastException for any elements e1 and e2 in the array).
This sort is guaranteed to be stable: equal elements will not be reordered as a result of the sort.
Implementation note: This implementation is a stable, adaptive, iterative mergesort that requires far fewer than n lg(n) comparisons when the input array is partially sorted, while offering the performance of a traditional mergesort when the input array is randomly ordered. If the input array is nearly sorted, the implementation requires approximately n comparisons. Temporary storage requirements vary from a small constant for nearly sorted input arrays to n/2 object references for randomly ordered input arrays.
The implementation takes equal advantage of ascending and descending order in its input array, and can take advantage of ascending and descending order in different parts of the the same input array. It is well-suited to merging two or more sorted arrays: simply concatenate the arrays and sort the resulting array.
The implementation was adapted from Tim Peters's list sort for Python ( TimSort). It uses techiques from Peter McIlroy's "Optimistic Sorting and Information Theoretic Complexity", in Proceedings of the Fourth Annual ACM-SIAM Symposium on Discrete Algorithms, pp 467-474, January 1993.

Parameters:
a the array to be sorted
c the comparator to determine the order of the array. A null value indicates that the elements' natural ordering should be used.

Throws:
java.lang.ClassCastException if the array contains elements that are not mutually comparable using the specified comparator
java.lang.IllegalArgumentException (optional) if the comparator is found to violate the Comparator contract

````java
654 
655     public static <T> void More ...sort(T[] a, Comparator<? super T> c) {
656         if (LegacyMergeSort.userRequested)
657             legacyMergeSort(a, c);
658         else
659             TimSort.sort(a, c);
660     }
````

### 测试数据
````java
int[] sample = new int[]
                {0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,
                        0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,-2,1,0,-2,0,0,0,0};
        List<Song> list = new ArrayList<>();
        for (int i=0; i < sample.length - 1; i++) {
            Song song = new Song();
            song.mDateAdded = sample[i];
            list.add(song);
        }
        AppUtil.sortAudioList(list);

public static void sortAudioList(List<Song> list) {
//        System.setProperty("java.util.Arrays.useLegacyMergeSort", "true");
        Collections.sort(list, new Comparator<Song>() {
            @Override
            public int compare(Song lhs, Song rhs) {
                if (lhs.mDateAdded > rhs.mDateAdded) {
                    return -1;
                } else if (lhs.mDateAdded < rhs.mDateAdded) {
                    return 1;
                } else {
                    return 0;
                }
            }
        });
    }
````

1.JVM加入如下参数-Djava.util.Arrays.useLegacyMergeSort=true，表示使用JDK6的排序算法

2.System.setProperty("java.util.Arrays.useLegacyMergeSort", "true");

3.按照规定的比较规则进行值的返回

对这个问题解释比较好的blog: http://blog.csdn.net/sells2012/article/details/18947849