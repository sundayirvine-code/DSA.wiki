#### Primitive Data Types  
- Defines a certain domain of values  
- Defines operations allowed on those values  

Example:  
1. #### Int  
- Takes only integer values  
- Operations: Addition, Subtraction, Multiplication, Division, Bitwise operations, %  
2. #### Float  
- Takes only floating point values
- Operations: Addition, Subtraction, Multiplication, Division, modulo & Bitwise operations are not allowed

#### User Defined Data Types  
Operations and values are not specified in the language itself but by the user.  
Examples:  
1. Structures
2. Union
3. Enumeration    

By using structures we are defining our own type by combining other data types  
 
```

struct Point{
       int x;
       int y;
};

```  

#### Abstract Data Types(ADT)  
Similar to user defined data types but further define operations  
performed on values using functions without specifying what is inside the function and  
how the operations are operations are performed.  
Example:  
A stack consists of elements of the same type arranged in a sequential order.  
Operations:  
1. initialize() - initialize an empty stack
2. push() - Insert an element
3. pop() - delete an element
4. isEmpty() - check if stack is empty
5. isFull() - check if stack is full  

We don't know how these operations are performed. Abstract Data Types hide implementation  
details from the user.  
There are multiple ways to implement an ADT.  
Example:  
A stack can be implemented using arrays or linked lists  
The program which uses such a data structure is called a `client program` while  
the program that implements the data structure is called `implementation.`  
#### ADVANTAGES OF ADT  
1. We can use operations without having to know their implementation.
2. If in future the implementation of an ADT is changed, the client program will work the same way.
3. We are able to separate usage from implementation.
4. Provide abstraction. i.e. hiding details from the user  

Since different data structures can be used to implement an ADT, the choice of data structure to use  
is based on its time and space efficiency.