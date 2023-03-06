### DEFINITION

A binary tree is a type of tree data structure where each node in the tree has at most two children, which are referred to as the left child and the right child.   
The topmost node in a binary tree is called the root node, and it is the starting point for traversing the tree.  
The nodes in a binary tree are organized into levels, where the root node is at level 0 and its children are at level 1, their children are at level 2, and so on.  
 They can be used to represent hierarchical relationships, such as the file system of a computer or the structure of a family tree.  

### TERMS
- `Node`: A single element of a binary tree which contains a value and 
  pointers to its left and right children (or null if it has no 
  children).
- `Root`: The topmost node of a binary tree.
- `Leaf`: A node that has no children.
- `Parent`: A node that has at least one child.
- `Child`: A node that is directly below and connected to another node 
  (its parent).
- `Sibling`: Nodes that have the same parent are called siblings.
- `Depth`: The depth of a node is the number of edges from the root to 
  that node.
- `Height`: The height of a node is the number of edges on the longest 
  path from that node to a leaf. The height of a binary tree is the 
  height of the root node.
- `Traversal`: The process of visiting every node in a binary tree 
  exactly once. Common traversal methods include in-order, pre-order, 
  and post-order.
- `Path`: refers to the sequence of nodes along the edges of a tree.
- `Subtree`: represents the descendants of a node.
- `Visiting`: refers to checking the value of a node when control is 
  on the node.
- `Key`: represents a value of a node based on which a search 
  operation is to be carried out for a node.  

![TREE](https://user-images.githubusercontent.com/86722164/221502214-5ccb68ba-7c22-476d-aa0e-0e674e0ba63b.PNG)

### TYPES OF TREES
- `Binary search tree`: A binary tree in which the value of each node 
  in the left subtree is less than or equal to the value of the parent 
  node, and the value of each node in the right subtree is greater 
  than or equal to the value of the parent node.
- `Complete binary tree`: A binary tree in which all levels except the 
  last level are completely filled, and all nodes are as far left as 
  possible on the last level.
- `Perfect binary tree`: A binary tree in which all levels of the tree 
  are completely filled.
- `Full binary tree`: A binary tree in which every node has either 
  zero or two children.
- `Balanced binary tree`: A binary tree in which the heights of the 
  left and right subtrees of every node differ by at most one.


### PROPERTIES
- Maximum number of nodes at a level: Given a binary tree of height 
  `h`, the maximum number of nodes that can be present at any level 
  `i` is `2^i`.
- Maximum number of nodes in a binary tree: A binary tree of height 
  `h` can have at most `2^(h+1) - 1` nodes.
- Minimum number of nodes in a binary tree: A binary tree of height 
  `h` can have at least h+1 nodes.
- The height of a binary tree: The height of a binary tree is the 
  number of edges in the longest path from the root node to any leaf 
  node. The height of an empty tree is -1.
- Maximum possible height of a binary tree with n nodes: A binary tree 
  with `n` nodes has a maximum possible height of `n-1`.
- Number of nodes in a binary tree: The number of nodes in a binary 
  tree is the sum of the number of nodes in its left and right 
  subtrees, plus one for the root node.
- Number of leaves in a binary tree: The number of leaves in a binary 
  tree is the number of nodes with no children.
- Maximum number of leaves in a binary tree: A binary tree of height h 
  can have at most 2^h leaves.
- The degree of a node: The degree of a node is the number of children 
  it has. In a binary tree, the degree of each node is at most 2.
- Full binary tree: A binary tree is a full binary tree if every node 
  has either 0 or 2 children.
- Complete binary tree: A binary tree is a complete binary tree if all 
  levels of the tree are completely filled, except possibly the last 
  level, which is filled from left to right.
- Perfect binary tree: A binary tree is a perfect binary tree if all 
  levels of the tree are completely filled and all leaf nodes are at 
  the same level.
- Balanced binary tree: A binary tree is a balanced binary tree if the 
  heights of the left and right subtrees of any node differ by at most 
  one.  

### STORAGE METHODS
`Array-based representation`:  
In this method, the nodes of the binary tree are stored in an array in level order traversal. If a node has index `i`, its left child has index `2i+1`, and its right child has index `2i+2`. This method has the advantage of being very space-efficient, but it is difficult to perform operations such as inserting or deleting nodes.

`Linked list-based representation`:  
In this method, each node of the binary tree is represented as a struct with three fields: a data field, a left child pointer, and a right child pointer. This method is easy to implement and allows for efficient insertion and deletion of nodes, but it requires more memory than the array-based representation.  

```C
struct node {
   int data;   
   struct node *leftChild;
   struct node *rightChild;
};
```

`Parent pointer-based representation`:  
In this method, each node of the binary tree is represented as a struct with three fields: a data field, a left child pointer, and a parent pointer. The parent pointer points to the node's parent. This method allows for efficient traversal of the tree in both directions, but it requires more memory than the linked list-based representation.

`Implicit tree representation`:  
In this method, the binary tree is represented as a linear array, where the left child of a node at index `i` is at index `2i+1`, and the right child is at index `2i+2`. Nodes that do not exist in the binary tree are represented as null values. This method is similar to the array-based representation but uses less memory by not storing null nodes.

`Heap-based representation`:  
In this method, the binary tree is represented as a complete binary tree, where each node contains a value greater than or equal to its children. This method is often used for implementing priority queues and allows for efficient insertion and deletion of nodes.  

### BASIC OPERATIONS
`Traversal`:  
Traversal is the process of visiting each node in the binary tree once in a specific order. There are three main types of tree traversal: in-order, pre-order, and post-order. 
- In-order traversal visits the left subtree, then the root, and then 
  the right subtree. 
- Pre-order traversal visits the root, then the left subtree, and then 
  the right subtree. 
- Post-order traversal visits the left subtree, then the right 
  subtree, and then the root.

`Insertion`:  
To insert a new node into a binary tree, we must first find the appropriate position for the new node. If the tree is a binary search tree, we can insert the node based on its value to maintain the order of the tree.

`Deletion`:  
To delete a node from a binary tree, we must first find the node to be deleted. If the node has no children, we can simply delete it. If the node has one child, we can replace it with its child. If the node has two children, we can replace it with the smallest node in its right subtree, or the largest node in its left subtree.

`Searching`:  
To search for a node in a binary tree, we can perform a traversal of the tree until we find the node with the desired value.

`Finding Height`:  
The height of a binary tree is the maximum number of edges from the root node to any leaf node. To find the height of a binary tree, we can recursively calculate the height of the left and right subtrees, and return the maximum height plus one.

`Checking Balance`:  
A binary tree is balanced if the heights of its left and right subtrees differ by at most one. To check if a binary tree is balanced, we can recursively calculate the height of the left and right subtrees, and check if the difference in heights is at most one.

`Finding Size`:  
The size of a binary tree is the number of nodes in the tree. To find the size of a binary tree, we can recursively calculate the size of the left and right subtrees, and return the sum of the sizes plus one.  


### IMPLEMENTATION  
#### Insertion
##### Algorithm
The very first insertion creates the tree. Afterwards, whenever an element is to be inserted, first locate its proper location. Start searching from the root node, then if the data is less than the key value, search for the empty location in the left subtree and insert the data. Otherwise, search for the empty location in the right subtree and insert the data.

```c
If root is NULL 
   then create root node
return

If root exists then
   compare the data with node.data
   
   while until insertion position is located

      If data is greater than node.data
         goto right subtree
      else
         goto left subtree

   endwhile 
   
   insert data
	
end If      
```  

##### Code

```c
struct node {
   int data;   
   struct node *leftChild;
   struct node *rightChild;
};
```  

```c
void insert(int data) {
   struct node *tempNode = (struct node*) malloc(sizeof(struct node));
   struct node *current;
   struct node *parent;

   tempNode->data = data;
   tempNode->leftChild = NULL;
   tempNode->rightChild = NULL;

   //if tree is empty, create root node
   if(root == NULL) {
      root = tempNode;
   } else {
      current = root;
      parent  = NULL;

      while(1) {                
         parent = current;

         //go to left of the tree
         if(data < parent->data) {
            current = current->leftChild;                
            
            //insert to the left
            if(current == NULL) {
               parent->leftChild = tempNode;
               return;
            }
         }
			
         //go to right of the tree
         else {
            current = current->rightChild;
            
            //insert to the right
            if(current == NULL) {
               parent->rightChild = tempNode;
               return;
            }
         }
      }            
   }
}
```  

#### Search
##### Algorithm
Whenever an element is to be searched, start searching from the root node, then if the data is less than the key value, search for the element in the left subtree. Otherwise, search for the element in the right subtree.   

```c
If root.data is equal to search.data
   return root
else
   while data not found

      If data is greater than node.data
         goto right subtree
      else
         goto left subtree
         
      If data found
         return node
   endwhile 
   
   return data not found
   
end if      
```  

##### Code  

```c
struct node* search(int data) {
   struct node *current = root;
   printf("Visiting elements: ");

   while(current->data != data) {
      if(current != NULL)
      printf("%d ",current->data); 
      
      //go to left tree

      if(current->data > data) {
         current = current->leftChild;
      }
      //else go to right tree
      else {                
         current = current->rightChild;
      }

      //not found
      if(current == NULL) {
         return NULL;
      }
   }
   return current;
}
```  

#### Traversal
##### Pre-order
- Visit root node
- Visit all the nodes in the left subtree
- Visit all the nodes in the right subtree

```c
void pre_order_traversal(struct node* root) {
   if(root != NULL) {
      printf("%d ",root->data);
      pre_order_traversal(root->leftChild);
      pre_order_traversal(root->rightChild);
   }
}
```  

##### In-order
###### Recursion
- First, visit all the nodes in the left subtree
- Then the root node
- Visit all the nodes in the right subtree

```c
void inorder_traversal(struct node* root) {
   if(root != NULL) {
      inorder_traversal(root->leftChild);
      printf("%d ",root->data);          
      inorder_traversal(root->rightChild);
   }
}
```   
###### Using Stack
###### Algorithm
- create an empty stack
- Initialize the current node as root
- Push the current node to stack and update current = current->left 
  until current is NULL
- If current is NULL and stack is not empty
  - pop the top item from stack
  - print the popped item and set current = popped_item->right
  - go to step 3
- If current is NULL and stack is empty, then we are done.   

```c
#include <stdio.h>
#include <stdlib.h>
#define MAX_SIZE 100

struct node {
    int data;
    struct node* leftChild;
    struct node* rightChild;
};

void inorder_traversal(struct node* root) {
    struct node* stack[MAX_SIZE];
    int top = -1;
    struct node* current = root;

    while (current != NULL || top != -1) {
        while (current != NULL) {
            stack[++top] = current;
            current = current->leftChild;
        }

        current = stack[top--];
        printf("%d ", current->data);

        current = current->rightChild;
    }
}
```  


##### Post-order
- Visit all the nodes in the left subtree
- Visit all the nodes in the right subtree
- Visit the root node

```c
void post_order_traversal(struct node* root) {
   if(root != NULL) {
      post_order_traversal(root->leftChild);
      post_order_traversal(root->rightChild);
      printf("%d ", root->data);
   }
}
```  

##### Level-order Traversal
Reading the data of a tree by moving in a level by level fashion.  
###### Algorithm
- create an empty queue
- Initialize a temp_node = root
- Loop as long as temp_node is not NULL
  - print temp_node->data
  - Enqueue temp_node's children starting with left then right
  - Dequeue a node from our queue and assign its value to temp_node  

```

### PYTHON

```Python
# Tree traversal in Python

class Node:
    def __init__(self, item):
        self.left = None
        self.right = None
        self.val = item


def inorder(root):

    if root:
        # Traverse left
        inorder(root.left)
        # Traverse root
        print(str(root.val) + "->", end='')
        # Traverse right
        inorder(root.right)


def postorder(root):

    if root:
        # Traverse left
        postorder(root.left)
        # Traverse right
        postorder(root.right)
        # Traverse root
        print(str(root.val) + "->", end='')


def preorder(root):

    if root:
        # Traverse root
        print(str(root.val) + "->", end='')
        # Traverse left
        preorder(root.left)
        # Traverse right
        preorder(root.right)


root = Node(1)
root.left = Node(2)
root.right = Node(3)
root.left.left = Node(4)
root.left.right = Node(5)

print("Inorder traversal ")
inorder(root)

print("\nPreorder traversal ")
preorder(root)

print("\nPostorder traversal ")
postorder(root)
```  






