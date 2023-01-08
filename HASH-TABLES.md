### 0. INTRO
A hash table is a data structure used to store keys/values in a way that allows for fast insertion and retrieval.  
In C you can implement a hash table using an array of linked lists or an array of arrays.  
Hash tables are also called associative arrays.  
Hast tables use a hash function to compute indexes for the key. Based on the Hash Table index, we can store the value at the appropriate location.  
If two different keys get the same index, we need to use other data structures (buckets) to account for these collisions.  
If we choose a good hash function, the chances of collision are almost zero.  
On average, the time complexity is O(1) constant access time. This is called Amortized Time Complexity.  
Knowing how to construct a hash table from scratch is a crucial skill.  
Any hash table implementation has the following components:  
- A good Hash function to map keys to values  
- A hash table data structure that supports `insert`, `search`, `delete` operations.  
- A data structure to account for collision of keys.  

### 1. CHOOSE A HASH FUNCTION  
choose a good hash function that has low chance for collision.  
For illustration purposes, we'll use a simple hash function that simply sums the ASCII values of the string.  
```
#define CAPACITY 50000 // Size of the Hash Table

unsigned long hash_function(char* str) {
    unsigned long i = 0;
    for (int j=0; str[j]; j++)
        i += str[j];
    return i % CAPACITY;
}

```  
The strings `hel` and `Cau` collide since they have the same ASCII value.
N/B : We must return a number within the capacity of the hash table otherwise, we may access `unbound memory location` leading to an error.  

### 2. DEFINE ITEM(NODE) STRUCTURE  
A hash table is an array of items(nodes) which themselves are a key: value pair.  
Let's define our item structure.  
```
// Struct for a key/value pair
typedef struct Ht_item{
  char* key;
  char* value;
} Ht_item;

```  
### 3. DEFINE HASH TABLE STRUCTURE
The hash table is an array of pointers. These pointers point to the first node of a linked list.  
We will also keep track of the number of elements/ items/ nodes in the hash table using `count`, and store the size of the table in `size`.  
Hash Table structure  
```
struct HashTable {
    /*array of pointers to table items*/
    Ht_item** items;
    int size;
    int count;
}HashTable;

```  
### 4. CREATE THE HASH TABLE ITEMS  
a function that creates table items.  
We need to allocate memory for the key and value then return a pointer to the item.  
```
Ht_item* create_item(char* key, char* value) {
    // Creates a pointer to a new hash table item
    Ht_item* item = (Ht_item*) malloc (sizeof(Ht_item));
    if (!item)
        return (NULL);
    // the key and value are also character arrays so we have to allocate memory for them
    item->key = (char*) malloc (strlen(key) + 1);
    item->value = (char*) malloc (strlen(value) + 1);
    
    item->key = key;
    item->value = value;

    return item;
}

```  
### 5. CREATE THE HASH TABLE  
A function that creates a hash table.   
This allocates memory for the wrapper structure HashTable and sets all  items which are pointers to NULL.  
```
HashTable* create_table(int size) {
    // Creates a pointer to a new HashTable
    HashTable* table = (HashTable*) malloc (sizeof(HashTable));
    if(!table)
        return (NULL);
    table->size = size;
    table->count = 0;
    table->items = (Ht_item**) calloc (table->size, sizeof(Ht_item*));
    for (int i=0; i<table->size; i++)
        table->items[i] = NULL;

    return table;
}

```  
`calloc` creates `size` number of memory spaces of size `Ht_item`     

### 6. FREE MEMORY  
As a C/ C++ programmer, it is your responsibility to free up memory that you have allocated on the heap using `malloc()` or `calloc()`.  
```
void free_item(Ht_item* item) {
    // Frees an item
    free(item->key);
    free(item->value);
    free(item);
}

void free_table(HashTable* table) {
    // Frees the table
    for (int i=0; i<table->size; i++) {
        Ht_item* item = table->items[i];
        if (item != NULL)
            free_item(item);
    }

    free(table->items);
    free(table);
}

```  

### 7. INSERT INTO THE HASH TABLE  
Algorithm:  
- create an item based on the key: value pair.
- compute the index based on the hash function  
- check if the index is already occupied or not
- if not occupied, insert value to position index
- otherwise its a collision and we need to handle it.  

To create an item, call the `create_item(key, value)` 
Use the `hash_function(key)` function to get the index.  
If we are inserting the key for the first time, the item must be NULL. Otherwise the exact key:value pair already exists , or it is a collision. In this case we'll define another function `handle_collision()`, which handles a collision.  

```
void handle_collision(HashTable* table, Ht_item* item);

void ht_insert(HashTable* table, char* key, char* value) {
	// Create the item
	Ht_item* item = create_item(key, value);

	Ht_item* current_item = table->items[index];
	
	if (current_item == NULL) {
	    // Key does not exist.
	    if (table->count == table->size) {
	        // Hash Table Full
	        printf("Insert Error: Hash Table is full\n");
	        return;
	    }
	    
	    // Insert directly
	    table->items[index] = item; 
	    table->count++;
	}

	else {
    		// Scenario 1: We only need to update value
    		if (strcmp(current_item->key, key) == 0) {
        		strcpy(table->items[index]->value, value);
        		return;
    		}
    
    	else {
			// Scenario 2: Collision
		  	// We will handle case this a bit later
          	handle_collision(table, item);
          	return;
    	}
	}
}

```  

### 8. Search Items in the Hash Table  
If we want to check if the insertion was done correctly, we also need to define a search function, that checks if the key exists or not, and returns the corresponding value if it does.  
It simply moves to non-NULL items and compares the key. Otherwise, we will return NULL   
```
char* ht_search(HashTable* table, char* key) {
    // Searches the key in the hashtable
    // and returns NULL if it doesn't exist
    int index = hash_function(key);
    Ht_item* item = table->items[index];

    // Ensure that we move to a non NULL item
    if (item != NULL) {
        if (strcmp(item->key, key) == 0)
            return item->value;
    }
    return NULL;
}

```  
### 9. PRINT HASH TABLE   
```
void print_table(HashTable* table) {
    printf("\nHash Table\n-------------------\n");
    for (int i=0; i<table->size; i++) {
        if (table->items[i]) {
            printf("Index:%d, Key:%s, Value:%s\n", i, table->items[i]->key, table->items[i]->value);
        }
    }
    printf("-------------------\n\n");
}

```  
### 10. HANDLE COLLISSIONS  
There are different ways through which a collision can be resolved.  
We will look a Separate `Chaining` which aims to create independent chains for all items that have the same hash index.  
We will create these chains using Linked lists.  
When there is a collision, we will add the items that collide on the same index on an `overflow Bucket List`. Thus we will not have to delete any existing records on our hash table.  
Due to linked lists having `O(n)` time complexity for insertion, searching and deletion, in case of a collision, we will have a worst case access time of `O(n)`. The advantage of this method is that it is a good choice if your hash table has a low capacity. 

### 11. DELETE FROM HASH TABLE  
The method is similar to insertion  
Algorithm:  
- Compute the hash index and get the item
- if it's NULL, we don't need to do anything.  
- otherwise compare keys and if there is no collision chain for that index, remove the item from the table.  
- if a collision chain exists, remove the element and shift the links accordingly  


