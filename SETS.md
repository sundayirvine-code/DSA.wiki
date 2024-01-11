Sets are one of the four built-in data types in Python used to store collections of data.  
The other three are Lists, Tuples, and Dictionaries.   
In Python, you can create a set using curly braces {} or the set() constructor:   
You can create a set by passing an iterable (e.g., a list) to the set() constructor. The constructor will create a set with unique elements from the iterable.  
 
```Python
fruits = {"apple", "banana", "cherry"}
print(fruits) # Output: {'banana', 'cherry', 'apple'}

colors = set(["red", "green", "blue"])
print(colors) # Output: {'blue', 'red', 'green'}

empty_set = set()
print(empty_set) # output: {}
```    

## Characteristics of Sets:
* Unordered: Sets do not have a defined order for their elements. The items can appear in a different order each time you access them.
* Unchangeable: Once a set is created, its items cannot be changed. However, you can add new items or remove existing ones.
* No Duplicates: Sets cannot have two items with the same value. Duplicate values are automatically ignored.  

```Python
numbers = {1, 2, 2, 3, 3, 3}
print(numbers)  # Outputs: {1, 2, 3}
```  

## Set Operations and Methods:
### Length of a Set:
To find the number of items in a set, use the len() function.

```Python
thisset = {"apple", "banana", "cherry"}
print(len(thisset))  # Output: 3
```  

### Value Equivalence in Sets:
In sets, values like True and 1, as well as False and 0, are considered the same and are treated as duplicates.

### Loop Through Set Items:
You can use a for loop to iterate through the items in a set and perform actions on each item.    

```Python
thisset = {"apple", "banana", "cherry"}
for x in thisset:
    print(x)
```    

### Check if an Item Exists:
You can check if a specific value is present in a set using the in keyword.  

```Python
thisset = {"apple", "banana", "cherry"}
print("banana" in thisset)  # Output: True
```   

### Add New Items:
While you cannot change existing items in a set, you can add new items to a set using the add() method (for adding individual items) or the `update()` method (for adding items from another iterable object.).  

```Python
thisset = {"apple", "banana", "cherry"}
thisset.add("orange")  # Adds "orange" to the set
thisset.update(["grape", "kiwi"])  # Adds multiple items to the set
```   

### Remove Items from a Set:
You can remove items from a set using various methods.   
The `remove()` method removes a specified item from the set. It raises a KeyError if the item doesn't exist in the set.  

```Python
thisset = {"apple", "banana", "cherry"}
thisset.remove("banana")
```   
The `discard()` method also removes a specified item from the set, but it does not raise an error if the item is not found.  

```Python
thisset = {"apple", "banana", "cherry"}
thisset.discard("banana")
```   
The `pop()` method removes a random item from the set and returns the removed item. Since sets are unordered, you won't know which item gets removed.  

```Python
thisset = {"apple", "banana", "cherry"}
x = thisset.pop()
```  
The `clear()` method empties the set, leaving you with an empty set.  

```Python
thisset = {"apple", "banana", "cherry"}
thisset.clear()
```  

You can use the `del` keyword to delete the entire set, removing it from memory.  

```Python
thisset = {"apple", "banana", "cherry"}
del thisset
# Attempting to print the set after deleting it will result in an error.
```    
### copy
Returns a new set that is a copy of the original set  

```Python
fruits = {"apple", "banana", "cherry"}
fruits_copy = fruits.copy()
```  

## Set Operations:
You can perform various set operations to join or manipulate sets.  

### Union of Sets:
Use the `union()` method to create a new set containing all items from both sets. The resulting set will exclude duplicate items.  

```Python
set1 = {1, 2, 3}
set2 = {3, 4, 5}
union_set = set1.union(set2)
print(union_set)  # Outputs: {1, 2, 3, 4, 5}
```   

### Update a Set with Another Set:
Use the `update()` method to insert all items from one set into another. Duplicate items are excluded.  

```Python
set1 = {1, 2, 3}
set2 = {3, 4, 5}
set1.update(set2)
print(set1)  # Outputs: {1, 2, 3, 4, 5}
```  

### Intersection of Sets:
Use the `intersection_update()` method to keep only the items that are present in both sets. Alternatively, the `intersection()` method returns a new set with items that are common to both sets.  

```Python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
intersection = set1.intersection(set2)
print(intersection)  # Outputs: {3, 4}

set1.intersection_update(set2)
print(set1)  # Outputs: {3, 4}
```   

### Symmetric Difference of Sets:
Use the `symmetric_difference_update()` method to keep only elements that are not present in both sets. The `symmetric_difference()` method returns a new set with elements that are not common to both sets.  

```Python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
sym_diff = set1.symmetric_difference(set2)
print(sym_diff)  # Outputs: {1, 2, 5, 6}
set1.symmetric_difference_update((set2)
print(set1)  # Outputs: {1, 2, 5, 6}
```  

### Difference Between Sets:
Use the `difference()` method to Return a new set containing elements that are in the first set but not in the second. `difference_update()` method removes the items from the set that are also in the specified set.

```Python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
diff = set1.difference(set2)
print(diff)  # Outputs: {1, 2}

set1.difference_update(set2)
print(set1)  # Outputs: {1, 2}
```      
### Checks for Intersection:
`isdisjoint()` Returns True if two sets have no elements in common (i.e., they are disjoint), otherwise, returns False.  

```python
set1 = {1, 2, 3}
set2 = {4, 5, 6}
result = set1.isdisjoint(set2)
print(result)  # Outputs: True  
```  

### Set Comprehensions: 
Just like lists and dictionaries, you can use set comprehensions to create sets in a concise way.  

```python
my_set = {x for x in range(10) if x % 2 == 0}
```  

### Built-in Set Functions:
`max()`: Returns the maximum element in the set.
`min()`: Returns the minimum element in the set.
`sum()`: Returns the sum of all elements in the set.  

```python
my_set = {1, 2, 3, 4, 5}
max_val = max(my_set)
min_val = min(my_set)
sum_val = sum(my_set)
```  

### Set Operations Using Operators:
You can use operators like `| (union)`, `& (intersection)`, and `- (difference)` for set operations.  

```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}
union_set = set1 | set2 # {1, 2, 3, 4, 5}
intersection_set = set1 & set2 # {3}
difference_set = set1 - set2 # {1,2}
```   

### Set Comparison:
You can use comparison operators like `== (equality)` and `!= (inequality)` to compare sets.  

```python
set1 = {1, 2, 3}
set2 = {3, 2, 1}
are_equal = set1 == set2  # True
not_equal = set1 != set2  # False 
```  

### Subset:
You can use the `issubset()` method to check if one set is a subset of another set. It returns True if the set on which the method is called is a subset of the specified set, and False otherwise.  

```python
set1 = {1, 2, 3}
set2 = {1, 2, 3, 4, 5}
result = set1.issubset(set2)  # True (set1 is a subset of set2)
```  
In this example, set1 is a subset of set2 because all elements of set1 are present in set2.

You can also use the `<=` operator as a shorthand for the issubset() method:  

```python
result = set1 <= set2  # True
```  

### Superset:
To check if one set is a superset of another set (i.e., it contains all the elements of the second set), you can use the `issuperset()` method. It returns True if the set on which the method is called is a superset of the specified set, and False otherwise.

```python
set1 = {1, 2, 3, 4, 5}
set2 = {1, 2, 3}
result = set1.issuperset(set2)  # True (set1 is a superset of set2)
```  

You can also use the `>=` operator as a shorthand for the `issuperset()` method:  

```python
result = set1 >= set2  # True
``` 
 





























