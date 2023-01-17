### #. INTRO
A hash table is a data structure used to store key:value pairs in a way that allows for fast insertion and retrieval(look-up) of data.  
In C you can implement a hash table using an array of linked lists or an array of arrays.  
Hash tables are also called `associative arrays`.  
Hash tables use a hash function to compute indexes for the key. Based on the Hash Table index, we can store the value at the appropriate location.  
If two different keys get the same index, we need to use other data structures (buckets) to account for these collisions. Buckets can be linked lists or arrays. 
If we choose a good hash function, the chances of collision are almost zero.  
On average, the time complexity is O(1) constant access time. This is called `Amortized Time Complexity`.  
Hash tables are flexible as they can be used to implement a wide variety of data structures such as sets, maps and dictionaries.  
Knowing how to construct a hash table from scratch is a crucial skill.  
Any hash table implementation has the following components:  
- A good Hash function to map keys to values  
- A hash table data structure that supports `insert`, `search`, `delete` operations.  
- A data structure to account for collision of keys.  


Here is a step-by-step implementation of a hash table with chaining in C:  
### 0. HEADER FILES  
```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

``` 
### 1. HASH TABLE STRUCTURE
Define a structure for the hash table that includes an array of linked lists and a size variable to keep track of the number of elements in the hash table.  
```
typedef struct hash_table {
    int size;
    struct linked_list **array;
} hash_table;

```  
The `hash_table` structure has two fields: `size`, which stores the size of the hash table, and `array`, which is a pointer to an array of pointers to linked list nodes. 

### 2. LINKED LIST NODE STRUCTURE  
Define a structure for the linked list nodes. Each node should have a key, value, and a pointer to the next node.  
```
typedef struct linked_list {
    char *key;
    char *value;
    struct linked_list *next;
} linked_list;

```
The `linked_list` structure has three fields: `key`, which stores the key of the key-value pair; `value`, which stores the value of the key-value pair; and `next`, which is a pointer to the next node in the linked list.  

### 3. HASH FUNCTION IMPLEMENTATION  
Implement a hash function to map the keys to indices in the array. A simple hash function that can be used is the `modulo operator`:
```
int hash(char *key, int size) {
    int sum = 0;
    for (int i = 0; key[i] != '\0'; i++) {
        sum += key[i];
    }
    return sum % size;
}

```  
- The function takes two arguments: `key`, which is a pointer to a null-terminated string representing the key; and `size`, which is the size of the hash table.  
- The function first initializes a variable `sum` to 0. It then iterates through the characters in the key using a for loop, adding the ASCII values of each character to sum.  
- Finally, the function returns the remainder of `sum` divided by `size`. This maps the key to an index in the array of the hash table.  

### 4. CREATE HASH TABLE FUNCTION  
Implement a function to create a new hash table. This function should allocate memory for the hash table and initialize the size and array variables.  
```
hash_table *create_hash_table(int size) {
    hash_table *ht = malloc(sizeof(hash_table));
    ht->size = size;
    ht->array = malloc(size * sizeof(linked_list *));

    // Initialize each element of the array to NULL
    for (int i = 0; i < size; i++) {
        ht->array[i] = NULL;
    }

    return ht;
}

```  
- The function takes a single argument: `size`, which is the size of the hash table.  
- The function begins by allocating memory for the hash table using the `malloc()` function and storing the result in a pointer `ht`  
- It then sets the `size` field of `ht` to the `size` argument, and allocates memory for the array of pointers to linked list nodes using the `malloc()` function. 
- The function then uses a for loop to initialize each element of the array to NULL. 
- Finally, the function returns the pointer to the newly created hash table.  


### 5. INSERT FUNCTION  
Implement a function to insert a key-value pair into the hash table. This function should use the hash function to determine the index in the array and then add the key-value pair to the linked list at that index. If the key already exists in the hash table, the function should update the value. If the key does not exist, the function creates a new node and add it to the beginning of the linked list at the index determined by the hash function. This handles collisions by chaining the nodes with different keys together in the linked list.  
```
void insert(hash_table *ht, char *key, char *value) {
    int index = hash(key, ht->size);
    linked_list *node = ht->array[index];

    // Key already exists, update the value
    while (node != NULL) {
        if (strcmp(node->key, key) == 0) {
            node->value = value;
            return;
        }
        node = node->next;
    }

    // Key does not exist, insert new node
    node = malloc(sizeof(linked_list));
    node->key = key;
    node->value = value;
    node->next = ht->array[index];
    ht->array[index] = node;
}

```  
- The function takes three arguments: `ht`, which is a pointer to the hash table; `key`, which is a pointer to a null-terminated string representing the key; and `value`, which is a pointer to a null-terminated string representing the value.  
- The function begins by calculating the index in the array where the key-value pair should be stored using the `hash function`.  
- It then initializes a pointer `node` to the first node in the linked list at that index  
- The while loop iterates through the linked list until node becomes NULL, which indicates that the end of the list has been reached.  
- The if statement checks if the current node's key matches the key we are trying to insert. If it does, the function updates the value of the current node and returns.
- If the key does not exist in the hash table, the function creates a new node and adds it to the beginning of the linked list at the index determined by the hash function. 
- It does this by allocating memory for the new node using the `malloc()` function, setting the `key` and `value` fields of the node to the `key` and `value` arguments, and updating the `next` field to point to the current head of the linked list. It then updates the head of the linked list to the new node.

### 6. GET FUNCTION IMPLEMENTATION  
Implement a function to retrieve the value for a given key from the hash table. This function should use the hash function to determine the index in the array and then search the linked list at that index for the key. If the key is found, the function should return the value; otherwise, it should return a sentinel value indicating that the key was not found.  
```
char *get(hash_table *ht, char *key) {
    int index = hash(key, ht->size);
    linked_list *node = ht->array[index];

    while (node != NULL) {
        if (strcmp(node->key, key) == 0) {
            return node->value;
        }
        node = node->next;
    }

    // Key not found
    return NULL;
}

```  
- The function takes two arguments: `ht`, which is a pointer to the hash table; and `key`, which is a pointer to a null-terminated string representing the key. 
- The function begins by calculating the index in the array where the key-value pair is stored using the `hash` function. It then initializes a pointer `node` to the first node in the linked list at that index. 
- The while loop iterates through the linked list until `node` becomes `NULL`, which indicates that the end of the list has been reached. The if statement checks if the current node's key matches the key we are searching for. If it does, the function returns the value of the current node. 
- If the key is not found in the hash table, the function reaches the end of the linked list and the while loop terminates. In this case, the function returns `NULL`.

### 7. REMOVE FUNCTION IMPLEMENTATION  
Implement a function to remove a key-value pair from the hash table. This function should use the hash function to determine the index in the array and then search the linked list at that index for the key. If the key is found, the function should remove the node from the linked list and free the memory.  
```
void remove_key(hash_table *ht, char *key) {
    int index = hash(key, ht->size);
    linked_list *node = ht->array[index];
    linked_list *prev = NULL;

    while (node != NULL) {
        if (strcmp(node->key, key) == 0) {
            if (prev == NULL) {
                ht->array[index] = node->next;
            } else {
                prev->next = node->next;
            }
            free(node->key);
            free(node->value);
            free(node);
            return;
        }
        prev = node;
        node = node->next;
    }
}
```  
- The first line of the function calculates the index in the array where the key-value pair is stored using the hash function.  
- The second line initializes a pointer `node` to the first node in the linked list at that index.  
- The third line initializes a pointer `prev` to `NULL`. `prev` will be used to keep track of the previous node while iterating through the linked list.  
- The while loop iterates through the linked list until `node` becomes `NULL`, which indicates that the end of the list has been reached.  
- The if statement checks if the current node's key matches the key we are searching for.
- If the key is found, the if-else statement checks if the node is the first node in the linked list. If it is, the head of the linked list is updated to point to the next node.
- If it is not the first node, the previous node's next pointer is updated to skip over the current node. This removes the current node from the linked list.
- Finally, the function frees the memory allocated for the `key`, `value`, and `node` itself using the `free()` function. The function then returns.
- If the key is not found in the hash table, the function simply reaches the end of the linked list and the while loop terminates, and the function returns without doing anything.  

### 8. DESTROY HASH TABLE FUNCTION  
Implement a function to destroy the hash table and free all allocated memory. This function should iterate through the array and free all the nodes in each linked list, and then free the array and the hash table itself.  
```  
void destroy_hash_table(hash_table *ht) {
    for (int i = 0; i < ht->size; i++) {
        linked_list *node = ht->array[i];
        while (node != NULL) {
            linked_list *temp = node;
            node = node->next;
            free(temp->key);
            free(temp->value);
            free(temp);
        }
    }
    free(ht->array);
    free(ht);
}

```
- The function begins with a for loop that iterates through each element of the array in the hash table. For each element, it initializes a pointer `node` to the first node in the linked list.  
- The inner while loop then iterates through the linked list, freeing the memory allocated for the `key`, `value`, and `node` itself using the `free()` function. It does this by first storing a pointer to the current node in a temporary variable `temp`, and then updating `node` to point to the next node. This allows the current node to be freed without losing the reference to the next node.  
- Once the inner while loop has completed, the for loop continues to the next element of the array  
- After the for loop has completed, the function frees the memory allocated for the array and the hash table itself.  

### 9. COLLISION RESOLUTION TECHNIQUES  
- #### CHAINING 
Chaining: In chaining, each slot in the hash table contains a linked list of elements that have hashed to that slot. When an element is added to the hash table and there is already an element at the slot to which it hashes, the new element is added to the end of the linked list for that slot.  
  
- #### OPEN ADDRESSING:  
In open addressing, all elements are stored in the hash table itself, rather than in a separate data structure like a linked list. When a collision occurs, the hash table searches for an empty slot to place the new element, rather than adding it to a linked list. There are several different probing sequences that can be used to search for an empty slot, such as linear probing, quadratic probing, and double hashing.

- #### SEPARATE CHAINING WITH RED-BLACK TREES:  
This technique is similar to chaining, but it uses a self-balancing binary search tree (such as a red-black tree) instead of a linked list to store the elements in each slot. This allows for faster search and insertion times, as the time complexity for these operations is logarithmic in the number of elements in the tree.

- #### SEPARATE CHAINING WITH SKIP LISTS:  
This technique is also similar to chaining, but it uses a skip list instead of a linked list to store the elements in each slot. A skip list is a data structure that allows for fast search and insertion, and it has a time complexity that is logarithmic in the number of elements in the list.

- #### LINEAR PROBING WITH BACKWARD/FOWARD POINTING:  
In this technique, the hash table is constructed as a linear array, and when a collision occurs, the new element is placed in the next available slot. To ensure that the hash table remains efficient, pointers are used to link the elements together.

### 10. PYTHON DICTIONARIES  
In Python, a dictionary is a collection of key-value pairs, where each key is unique. Dictionaries are defined using curly braces {} and are accessed using square brackets [].   
Example:  
```
 my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
print(my_dict['key1']) # Output: 'value1'
```  

In Python, dictionaries are implemented as a hash table. 
The keys of a dictionary must be immutable and hashable, which means that the keys must be able to be hashed (i.e., the hash function must return the same value for the same key) and must not change while they are being used as keys in the dictionary. This is why lists and dictionaries can't be keys of a dictionary, but tuples can.  
Python uses a technique called `open addressing` to resolve collisions, which occur when two or more keys have the same hash value. When a collision occurs, the system looks for the next empty slot in the hash table and stores the key-value pair there. This process is called `probing`.  
In python, the built-in hash function is used to compute the hash value for the keys, which is an integer. However, the actual algorithm used by the built-in hash function is an implementation detail and may change between different versions of Python or even between different runs of the same version of Python.

#### DICTIONARY METHODS
Here is a list of some of the most commonly used methods for dictionaries in Python:

- `dict.clear()`: Removes all items from the dictionary.  

   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   my_dict.clear()
   print(my_dict) # Output: {}
   ```  

- `dict.copy()`: Returns a shallow copy of the dictionary.  
   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   my_dict_copy = my_dict.copy()
   my_dict['key4'] = 'value4'
   print(my_dict) # Output: {'key1': 'value1', 'key2': 'value2', 
   'key3': 'value3', 'key4': 'value4'}
   print(my_dict_copy) # Output: {'key1': 'value1', 'key2': 'value2', 
  'key3': 'value3'}
   ```
- `dict.fromkeys(iterable, value)`: Returns a new dictionary with keys from the iterable and values set to the specified value.   
 
   ```
   keys = ['key1', 'key2', 'key3']
   my_dict = dict.fromkeys(keys, 'value')
   print(my_dict) # Output: {'key1': 'value', 'key2': 'value', 
   'key3': 'value'}
   ```   

- `dict.get(key, default)`: Returns the value for the specified key, or a default value if the key is not found.   

   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   value = my_dict.get('key4', 'default_value')
   print(value) # Output: 'default_value'
   ```  

- `dict.items()`: Returns a view object that displays a list of the dictionary's key-value pairs in the form of tuples.  
  
   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   items = my_dict.items()
   print(items) # Output: dict_items([('key1', 'value1'), ('key2', 
   'value2'), ('key3', 'value3')])
   ```  

- `dict.keys()`: Returns a view object that displays a list of the dictionary's keys.  
   
   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   keys = my_dict.keys()
   print(keys) # Output: dict_keys(['key1', 'key2', 'key3'])
   ```  

- `dict.pop(key, default)`: Removes the specified key and returns its value, or returns a default value if the key is not found.  
   
   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   keys = my_dict.keys()
   print(keys) # Output: dict_keys(['key1', 'key2', 'key3'])
   ```  

- `dict.popitem()`: Removes and returns an arbitrary key-value pair from the dictionary.   
 
   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   item = my_dict.popitem()
   print(item) # Output: ('key3', 'value3')
   print(my_dict)
   ```  

- `dict.setdefault(key, default)`: Returns the value for the specified key, or sets and returns a default value if the key is not found.  
   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   value = my_dict.setdefault('key4', 'default_value')
   print(value) # Output: 'default_value'
   print(my_dict) # Output: {'key1': 'value1', 'key2': 'value2', 
   'key3': 'value3', 'key4': 'default_value'}
   ```   

- `dict.update(other)`: Merges the contents of another dictionary into the current dictionary, overwriting any existing keys.  
 
   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   other_dict = {'key4': 'value4', 'key5': 'value5'}
   my_dict.update(other_dict)
   print(my_dict) # Output: {'key1': 'value1', 'key2': 'value2', 
   'key3': 'value3', 'key4': 'value4', 'key5': 'value5'}
   ```  

- `dict.values()`: Returns a view object that displays a list of the dictionary's values.  

   ```
   my_dict = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
   values_view = my_dict.values()
   values = list(values_view)
   print(values) # Output: ['value1', 'value2', 'value3']
   ```  

Note that these methods are available on any instance of a dictionary.  
Also, remember that python dictionaries are mutable so that any methods that change the state of the dictionary will change the original dictionary and not a copy of it.