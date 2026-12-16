# Array Lists

## Core methods
- `.size()`: Returns the number of elements in the AL (`int`)
- `.add(E)` adds element `E` to the end of the list resizing the list
- `.add(index, E)`: Adds the element `E` at the index `index`

---

## **Example**
```java
import java.util.ArrayList;

public class ArrayListExample {
    public static void main(String[] args) {
        // Create an ArrayList that holds 
        // gpa scores: 3.85, 3.68, 3.97, 2.736
        
        ArrayList<Double> gpa = new ArrayList<>();
        // ...
    }
}
```

---

## Data Manipulation Methods 
- `.remove(index)`: removed the element at index (`int`), automatically resizing the AL. Returns the element that was removed.
- `.remove(E)`: Removes the first occurence of the Object `E`, and returns a boolean (`true` is removed and `false` if not found).
- `.set(index, E)`: Sets the value at index (`int`) to Object `E`. Returns the element that was replaced.
- `.get(index)` Returns the object `E` located at index (`int`). *NOTE: This is the AL equiv of [i]*.

## **Ex.** Given an AL of Strings that store **names** of people. Write a code segment to replace all occurences
"Demilade" with "DemiKing"

```java
import java.util.ArrayList;
import java.util.Collectors;
import java.util.stream.*;

public static void main(String[] args) {
    // ...
    names = names.stream().map(x -> x.equals("demilade") ? "demiking" : x)
                    .collect(Collectors.toCollection(ArrayList::new));
}
```

---

## Removing elements - A cautionary tale...
Consider the list : `{"Tom", "Mary", "Tom", "Tom", "Ken", "Tom"}`
Removes all occurances of "Tom"

```java
list.stream().removeIf(x -> x.equals("Tom"))
    .collect(Collectors.toCollection(ArrayList::new));
```

---

## Algorithm Efficiency - A study
Goal: remove all occurences of an element.

#### Solution 1

```java
for (int i = list.size() - 1; i >= 0; i--) {
    if (list.get(i).equals("Tom")) list.remove(i);
}
```

#### Solution 2

```java
while (list.indexOf(element) >= 0) {
    list.remove(list.indexOf(element));
}
```

#### Solution 3

```java
while(list.remove(element));
```

---

## Searching methods

- `indexOf(E)`: Returns the index (`int`) of the first occurence of `E`, or -1 if not found.
- `.lastIndexOf(E)`: Returns the index (`int`) of the last occurence of `E`, or -1 if not found.
- `.contains(E)` Returns `true` if `E` is found in the AL, `false` if it is not.

## Copying & for-each loops
For-each loops work with ArrayLists...

Given an `AL<Doubles>` `scores`...

```java
for (double num : scores) {
    // ...    
}
```

```java
ArrayList<String> namesCopy = new ArrayList(names);
```
