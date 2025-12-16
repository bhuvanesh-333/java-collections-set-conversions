# Java Collections Set Conversions Practice

This Java program demonstrates converting data between different collection types: `ArrayList` → `LinkedList` → `HashSet` → `LinkedHashSet` → `TreeSet`, showing how each maintains (or loses) order and handles duplicates.

## Code Overview

**Static method chain creates and converts data:**
1. `ArrayList` with numbers 0-14, 30-15 (reverse), 10-19 (duplicates created)
2. `LinkedList` copy of ArrayList (maintains insertion order)
3. `HashSet` from LinkedList (unordered, removes duplicates)
4. `LinkedHashSet` from HashSet (insertion order preserved, no duplicates)
5. `TreeSet` from LinkedHashSet (sorted order, no duplicates)

## Key Learning Points

- **ArrayList**: Ordered, allows duplicates `[0-14, 30-15, 10-19]`
- **LinkedList**: Maintains same order as source
- **HashSet**: Unordered, removes duplicates (loses 10-14, 15-19)
- **LinkedHashSet**: Insertion order from HashSet construction
- **TreeSet**: Automatically sorts unique values

## Sample Output
the array list [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 30, 29, 28, 27, 26, 25, 24, 23, 22, 21, 20, 19, 18, 17, 16, 15, 10, 11, 12, 13, 14, 15, 16, [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27,15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27,ge folder structure: collections/list.java
2. Compile: javac collections/list.java
3. Run: java collections.list

Technologies Used
Java Collections Framework

ArrayList<Integer>, LinkedList<Integer>

HashSet<Integer>, LinkedHashSet<Integer>, TreeSet<Integer>

Purpose
Practice understanding:

Collection constructor chaining

Duplicate removal behavior

Order preservation vs sorting

Set interface implementations differences

text

This showcases your Java Collections Framework knowledge - perfect for junior developer interviews focusing on core Java concepts. Create the repo, push your `collections` package folder, and update the README with actual output from your run.
