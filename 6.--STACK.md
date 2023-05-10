A stack is a linear data structure where insertions and deletions are allowed only at the end called the `top of the stack`.  
When we define a stack as an ADT, then we are only interested in knowing the stack operations from the user point of view.  
The user is not interested in knowing the implementation details but rather the operations that can be performed.  

#### Primary Stack operations  
1. `push(data)` : Insert data onto stack
2. `pop()` : delete the last inserted element from the stack

#### Secondary Stack Operations  
1. `top()` : Returns the last inserted element without removing it  
2. `size()` : Returns the number of elements in the stack  
3. `isEmpty()` : Returns true if the stack is empty else false.
4. `isFull()` : Returns true if the stack is full else returns false  

Because a stack is a linear data structure, we can implement it using an array or a linked list  

### [1. Array Implementation of stack](https://github.com/sundayirvine-code/DSA/tree/main/stack/Array)  
`stack_arr`:  
|  `   0     ` | `   1     ` |  `   2     ` | `  3      ` | `    4    ` |
| --------- | ---------- | --------- | ---------- | ---------- |
           
We are now interested in the implementation details of stack.  
Insertions and deletions must be performed at the end of the array.  
We will keep a variable top that will keep track of the last inserted/ topmost element in the array.  
To indicate the stack is empty we will put -1 in the variable top(an invalid index).  
Incrementing top means we ae storing a value on our stack.  
N/B:  
top = 0 means that the topmost element is at index 0 and that there is only one element in the stack.  

**[`push() function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Array/C/push.c)**  
Top is incremented by one  
A new element is pushed at the position top    
If there is no enough space in the stack, we call this state the `stack overflow` and the new element can't be pushed.  
  
**[`pop() function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Array/C/pop.c)**  
We have to check the `stack underflow` condition i.e. when stack is empty.(we can't pop an empty stack)  
We give the user an illusion that the top element id deleted by decrementing the top variable.  
top variable always keeps track of the topmost element of the stack. If top is decremented by one, then the user will  
perceive that the topmost element is deleted.  
the deleted element is returned.  


**[`print_stack() function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Array/C/print_stack.c)**  
**[`isFull() Function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Array/C/is_full.c)**  
**[`isEmpty() Function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Array/C/is_empty.c)**  
**[`top() Function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Array/C/peek.c)**  
**[`size() Function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Array/C/size.c)**
 

### [2. Linked List Implementation](https://github.com/sundayirvine-code/DSA/tree/main/stack/Linked_List)  
We use linked list implementation when the size of the stack is not known in advance.  
With a Linked list, we can create as many nodes as we like. There is no size limitation like in the array implementation.  
We prefer the beginning if the linked list as the top of the stack because the time complexity of adding and removing the first node of the list is O(1) as compared to the last node which is O(n).  
The `push()` function inserts a node at the beginning of the list while the `pop()` function removes an element a the beginning of the list.  
`stack overflow` occurs when there is no space left to dynamically allocate memory. In that case `malloc()` will return `NULL`.  
`stack underflow` occurs when the `top pointer`(pointer to the first node of the list) is `NULL`.  

**[`push() function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Linked_List/c/push.c)**  
- create a new node  
- check the `stack overflow` condition  
- put the address of the first node of the list in the link part of the new node  
- update the top pointer and make it point to the new node of the list.  

**[`pop() function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Linked_List/c/pop.c)**   
- create a temporary pointer for the purpose of deletion  
- update the temporary pointer so that it can point to the first node of the linked list
- store the value of the first node somewhere
- update the top pointer so that it can point to the next node of the linked list.
- delete the node pointed to by the temporary pointer. 
- return the value of the first node  

**[`isEmpty() function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Linked_List/c/isEmpty.c)**    
**[`print_stack function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Linked_List/c/print.c)**  
**[`top() function`](https://github.com/sundayirvine-code/DSA/blob/main/stack/Linked_List/c/peek.c)**  
