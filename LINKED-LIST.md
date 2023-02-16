### 0. INTRO

***

A linked list is a linear data structure that is used to store a collection of data elements. Each element in a linked list is called a node, and each node contains two fields:  
- Data field. - stores the element's value
- A next field - stores a pointer to the next node in the list  

```c
struct node {
  int data;
  struct node *next;
};
```
One of the main advantages of linked lists is that they can be dynamically resized, as nodes can be added or removed from the list without the need to move any other elements. This makes them a useful data structure for implementing stacks, queues, and other dynamic data structures.  
However, they are not as efficient as arrays for indexing and accessing elements, as this requires traversing the list from the beginning to the desired element.

### 1. TYPES OF LIKED LISTS  
- Singly linked list: This is the most basic type of linked list, in which each node contains a data field and a single pointer to the next node in the list. The last node in the list has a null pointer.  

```c
struct node {
  int data;
  struct node *next;
};
```   
 
![singly](https://user-images.githubusercontent.com/86722164/211438473-3f46a7f8-b61f-4c60-b724-db3d433dfe5f.PNG)

- Doubly linked list: In a doubly linked list, each node contains two pointers: one pointing to the previous node in the list, and one pointing to the next node. This allows for traversal in both directions (forward and backward). The first node in the list has a previous null pointer while the last node has a next null pointer.   

```c
struct node {
  int data;
  struct node *prev;
  struct node *next;
};
```  
  
![doubly](https://user-images.githubusercontent.com/86722164/211438542-77f8faff-b3cd-420b-9f5f-70da0a4545a6.PNG)

- Circular linked list: A circular linked list is a variation of the singly linked list, in which the last node's next pointer points back to the first node in the list. This creates a circular structure, with no clear beginning or end. 

![circular](https://user-images.githubusercontent.com/86722164/211438570-f18f504d-844b-414d-853b-6a2a947e75c7.PNG)

- Multilinked list: In a multilinked list, each node can have more than two pointers, allowing it to point to multiple other nodes in the list. This can be useful for certain applications, such as representing graphs or tree structures.   

```c
struct node {
  int data;
  struct node *next[];
};
```  

- Doubly Circular list: The circular doubly linked list does not contain null in the previous field of the first node. 
![doubly circular](https://user-images.githubusercontent.com/86722164/211439080-e3a27af2-e751-48c8-984e-541e2077ea47.PNG)  

### 2. APPLICATIONS OF LINKED LISTS   

***
 
- Implementing stacks: Linked lists can be used to implement stack data structures, which support push and pop operations. The top of the stack is the head of the linked list, and new elements are added to the head of the list.

- Implementing queues: Linked lists can also be used to implement queue data structures, which support enqueue and dequeue operations. New elements are added to the tail of the linked list, and the head of the list represents the front of the queue.

- Storing data in dynamic data structures: Linked lists are useful for storing data in data structures that need to be resized dynamically, as elements can be added or removed from the list without the need to move other elements.

- Implementing graph data structures: Linked lists can be used to represent the edges in a graph, with each node in the list representing a vertex in the graph and the edges represented by pointers between nodes.

- Implementing sparse matrices: Linked lists can be used to store large, sparse matrices (matrices with a large number of zero elements) efficiently. In this case, each node in the linked list represents a non-zero element in the matrix, with the row and column indices stored in the data fields of the node.  

### 3. BASIC OPERATIONS  

***

- Inserting an element: To insert a new element into a linked list, you must first create a new node to store the element, and then adjust the pointers of the neighboring nodes to include the new node in the list.   

```c
struct node {
  int data;
  struct node *next;
};

void insert_node_at_position(struct node **head, int data, int position) {
  // Create a new node with the given data
  struct node *new_node = malloc(sizeof(struct node));
  new_node->data = data;
  new_node->next = NULL;

  // If the list is empty, set the new node as the head
  if (*head == NULL) {
    *head = new_node;
    return;
  }

  // If the position is 0, insert the new node at the head of the list
  if (position == 0) {
    new_node->next = *head;
    *head = new_node;
    return;
  }

  // Otherwise, find the node at the given position
  struct node *current = *head;
  int i;
  for (i = 0; i < position - 1 && current->next != NULL; i++) {
    current = current->next;
  }

  // If the position is valid, insert the new node
  if (current->next != NULL) {
    new_node->next = current->next;
    current->next = new_node;
  } else {
    // Otherwise, append the new node to the end of the list
    current->next = new_node;
  }
}

```

- Removing an element: To remove an element from a linked list, you must adjust the pointers of the neighboring nodes to remove the node from the list, and then free the memory occupied by the node.    

```c
struct node {
  int data;
  struct node *next;
};

void remove_node_at_position(struct node **head, int position) {
  // If the list is empty, do nothing
  if (*head == NULL) {
    return;
  }

  // Special case: If the head of the list is being removed, update the head
  if (position == 0) {
    struct node *temp = *head;
    *head = (*head)->next;
    free(temp);
    return;
  }

  // Otherwise, find the node at the given position
  struct node *current = *head;
  int i;
  for (i = 0; i < position - 1 && current->next != NULL; i++) {
    current = current->next;
  }

  // If the position is valid, remove the node
  if (current->next != NULL) {
    struct node *temp = current->next;
    current->next = temp->next;
    free(temp);
  }
}

```  

- Traversing the list: To traverse a linked list, you can start at the head of the list and follow the pointers to each successive node until you reach the end of the list (indicated by a null pointer).    

```c
void traverse_list(struct node *head) {
  struct node *current = head;
  while (current != NULL) {
    printf("%d ", current->data);
    current = current->next;
  }
  printf("\n");
}
```  

- Searching the list: To search a linked list for a particular element, you can start at the head of the list and follow the pointers until you find the desired element or reach the end of the list.  

```c
struct node *get_node_at_position(struct node *head, int position) {
  // If the list is empty, return NULL
  if (head == NULL) {
    return NULL;
  }

  // Search the list for the node at the given position
  struct node *current = head;
  int i;
  for (i = 0; i < position && current->next != NULL; i++) {
    current = current->next;
  }

  // If the position is valid, return the node
  if (i == position) {
    return current;
  } else {
    return NULL;
  }
}

```

- Sorting the list: There are several algorithms that can be used to sort the elements of a linked list, such as merge sort and quick sort. These algorithms work by rearranging the pointers between nodes to put the elements in the desired order.  

### 4. COMPLEXITY ANALYSIS   

***

- Time complexity: Linked lists have a constant time complexity for inserting and deleting elements, as these operations only require adjusting the pointers of the neighboring nodes. However, linked lists have a linear time complexity for searching and accessing elements, as these operations require traversing the list from the beginning.

- Space complexity: Linked lists have a space complexity of O(n) for storing n elements, as each element requires its own node in the list.

## SOLVED PROBLEMS

***

### 1. DETECT A LOOP
To detect a loop in a linked list, we use `Floyd's cycle detection` algorithm.  
It uses two pointers one moving twice as fast as the other one. The faster one is called the `fast` pointer and the other one is called the `slow` pointer.  

![loop](https://user-images.githubusercontent.com/86722164/211680511-b6fbdf64-49e4-4515-9f00-1ea558932f63.PNG)   

ALGORITHM  
- Traverse linked list using two pointers.`fast` and `slow`  
- Move the `slow` pointer by one and the `fast` pointer by two.
- If these pointers meet at the same node then there is a loop. If pointers do not meet then the linked list doesn’t have a loop.  

```c
/* Link list node */
struct Node {
    int data;
    struct Node* next;
};

int detectLoop(struct Node* head)
{
    struct Node *slow = head, *fast = head;
  
    while (slow && fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            return 1;
        }
    }
    return 0;
}
```  

Time complexity: `O(N)`, Only one traversal of the loop is needed.
Auxiliary Space: `O(1)`.

### 2. FIND LENGTH OF LOOP
Given the head of a linked list. The task is to find if a loop exists in the linked list if yes then return the length of the loop in the linked list else return 0.  
ALGORITHM
- Find common point using Floyd's Cycle Detection algorithm which terminates when `fast` and `slow` pointers meet. This common point is one of the loop nodes
- Store this common point in a temporary variable `temp`
- keep a counter starting at 0 `count = 0`
- traverse the linked list until the same node is reached again. increase the count each time you move to the next node.
- print count as the length of the loop  

```c
#include <stdio.h>
#include <stdlib.h>
 
/* Link list node */
struct Node {
    int data;
    struct Node* next;
};

// Returns count of nodes present in loop.
int countNodes(struct Node* n)
{
    int res = 1;
    struct Node* temp = n;
    while (temp->next != n) {
        res++;
        temp = temp->next;
    }
    return res;
}

/* This function detects and counts loop
   nodes in the list. If loop is not there
   then returns 0 */
int countNodesinLoop(struct Node* list)
{
    struct Node *slow_p = list, *fast_p = list;
 
    while (slow_p && fast_p && fast_p->next) {
        slow_p = slow_p->next;
        fast_p = fast_p->next->next;
 
        /* If slow_p and fast_p meet at some point
           then there is a loop */
        if (slow_p == fast_p)
            return countNodes(slow_p);
    }
 
    /* Return 0 to indicate that there is no loop*/
    return 0;
}
```  

### 3. DETECT AND REMOVE LOOP
ALGORITHM
- detect loop using Floyd's cycle detection algorithm
- count the number of nodes in the loop. This give the integer k.
- fix both pointers to the head
- retain one pointer to the head and move the other to the k<sup>th</sup> node.
- move both pointers at he same pace till they meet at the loop starting node.
- move one of the pointers to the node just before the loop starting node
- set this pointer's next field to NULL  

```c
/* Link list node */
struct Node {
    int data;
    struct Node* next;
};

void removeLoop(Node* head)
{
    //detect loop
    struct Node *fast, *slow;
    fast = head;
    slow = head;
    
    while(slow && fast && fast -> next)
    {
        slow = slow -> next;
        fast = fast -> next -> next;
        if (fast == slow)
        {
            break;
        }
    }
    // no loop detected
    if(fast != slow)
    {
        return;
    }
    
    // count nodes
    int k = 1;
    while (fast -> next != slow)
    {
        fast = fast -> next;
        k++;
    }
    
    //reset pointers
    slow = head;
    fast = head;
    
    //move fast to kth node
    for (int i = 0; i < k; i++ )
    {
        fast = fast -> next;
    }
    
    // move both to loop stating node
    while (fast != slow)
    {
        fast = fast -> next;
        slow = slow -> next;
    }
    
    // move fast to node before loop starting node
    while (fast -> next != slow)
    {
        fast = fast -> next;
    }
    //detach
    fast -> next = NULL;
    return;
}
```
