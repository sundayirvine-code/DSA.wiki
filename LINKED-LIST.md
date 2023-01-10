### 0. INTRO
A linked list is a linear data structure that is used to store a collection of data elements. Each element in a linked list is called a node, and each node contains two fields:  
- Data field. - stores the element's value
- A next field - stores a pointer to the next node in the list  
```
struct node {
  int data;
  struct node *next;
};
```
One of the main advantages of linked lists is that they can be dynamically resized, as nodes can be added or removed from the list without the need to move any other elements. This makes them a useful data structure for implementing stacks, queues, and other dynamic data structures.  
However, they are not as efficient as arrays for indexing and accessing elements, as this requires traversing the list from the beginning to the desired element.

### 1. TYPES OF LIKED LISTS  
- Singly linked list: This is the most basic type of linked list, in which each node contains a data field and a single pointer to the next node in the list. The last node in the list has a null pointer.
```
struct node {
  int data;
  struct node *next;
};
```   
 
![singly](https://user-images.githubusercontent.com/86722164/211438473-3f46a7f8-b61f-4c60-b724-db3d433dfe5f.PNG)

- Doubly linked list: In a doubly linked list, each node contains two pointers: one pointing to the previous node in the list, and one pointing to the next node. This allows for traversal in both directions (forward and backward). The first node in the list has a previous null pointer while the last node has a next null pointer.  
```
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
```
struct node {
  int data;
  struct node *next[];
};
```
- Doubly Circular list: The circular doubly linked list does not contain null in the previous field of the first node. 
![doubly circular](https://user-images.githubusercontent.com/86722164/211439080-e3a27af2-e751-48c8-984e-541e2077ea47.PNG)
