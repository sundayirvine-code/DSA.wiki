## DEFINITION

A binary tree is a type of tree data structure where each node in the tree has at most two children, which are referred to as the left child and the right child.   
The topmost node in a binary tree is called the root node, and it is the starting point for traversing the tree.  
The nodes in a binary tree are organized into levels, where the root node is at level 0 and its children are at level 1, their children are at level 2, and so on.  
 They can be used to represent hierarchical relationships, such as the file system of a computer or the structure of a family tree.  

## TERMS
- `Node`: A single element of a binary tree which contains a value and pointers to its left and right children (or null if it has no children).
- `Root`: The topmost node of a binary tree.
- `Leaf`: A node that has no children.
- `Parent`: A node that has at least one child.
- `Child`: A node that is directly below and connected to another node (its parent).
- `Sibling`: Nodes that have the same parent.
- `Depth`: The depth of a node is the number of edges from the root to that node.
- `Height`: The height of a node is the number of edges on the longest path from that node to a leaf. The height of a binary tree is the height of the 
   root node.
- `Traversal`: The process of visiting every node in a binary tree exactly once. Common traversal methods include in-order, pre-order, and post-order.
- `Path`: refers to the sequence of nodes along the edges of a tree.
- `Subtree`: represents the descendants of a node.
- `Visiting`: refers to checking the value of a node when control is on the node.
- `Key`: represents a value of a node based on which a search operation is to be carried out for a node.  

![TREE](https://user-images.githubusercontent.com/86722164/221502214-5ccb68ba-7c22-476d-aa0e-0e674e0ba63b.PNG)

## TYPES OF BINARY TREES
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


## PROPERTIES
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

## STORAGE METHODS
`Array-based representation`:  
In this method, the nodes of the binary tree are stored in an array in level order traversal. If a node has index `i`, its left child has index `2i+1`, and its right child has index `2i+2`. This method has the advantage of being very space-efficient, but it is difficult to perform operations such as inserting or deleting nodes.

### `Linked list-based representation`:  
In this method, each node of the binary tree is represented as a struct with three fields: a data field, a left child pointer, and a right child pointer. This method is easy to implement and allows for efficient insertion and deletion of nodes, but it requires more memory than the array-based representation.  

```python
class TreeNode:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None
```

### `Parent pointer-based representation`:  
In this method, each node of the binary tree is represented as a struct with three fields: a data field, a left child pointer, and a parent pointer. The parent pointer points to the node's parent. This method allows for efficient traversal of the tree in both directions, but it requires more memory than the linked list-based representation.

### `Implicit tree representation`:  
In this method, the binary tree is represented as a linear array, where the left child of a node at index `i` is at index `2i+1`, and the right child is at index `2i+2`. Nodes that do not exist in the binary tree are represented as null values. This method is similar to the array-based representation but uses less memory by not storing null nodes.

### `Heap-based representation`:  
In this method, the binary tree is represented as a complete binary tree, where each node contains a value greater than or equal to its children. This method is often used for implementing priority queues and allows for efficient insertion and deletion of nodes.  

## BASIC OPERATIONS
### `Insertion`:    
The very first insertion creates the tree. Afterwards, whenever an element is to be inserted, first locate its proper location. Start searching from the root node, then if the data is less than the key value, search for the empty location in the left subtree and insert the data. Otherwise, search for the empty location in the right subtree and insert the data.    

### `Searching`:  
Whenever an element is to be searched, start searching from the root node, then if the data is less than the key value, search for the element in the left subtree. Otherwise, search for the element in the right subtree.     
Both the search and insert use an iterative approach.  

```python
class TreeNode:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

class BinarySearchTree:
    def __init__(self):
        self.root = None

    def insert(self, data):
        new_node = TreeNode(data)
        if self.root is None:
            self.root = new_node
        else:
            current = self.root
            while True:
                if data < current.data:
                    if current.left is None:
                        current.left = new_node
                        break
                    current = current.left
                elif data > current.data:
                    if current.right is None:
                        current.right = new_node
                        break
                    current = current.right

    def search(self, data):
        current = self.root
        while current is not None:
            if data == current.data:
                return True
            elif data < current.data:
                current = current.left
            else:
                current = current.right
        return False

# Usage
bst = BinarySearchTree()
bst.insert(5)
bst.insert(3)
bst.insert(7)
bst.insert(2)
bst.insert(4)
bst.insert(6)
bst.insert(8)

print(bst.search(4))  # True
print(bst.search(9))  # False
    
```  

`Deletion`:  
To delete a node from a binary tree, we must first find the node to be deleted. If the node has no children, we can simply delete it. If the node has one child, we can replace it with its child. If the node has two children, we can replace it with the smallest node in its right subtree, or the largest node in its left subtree.

`Finding Height`:  
The height of a binary tree is the maximum number of edges from the root node to any leaf node. To find the height of a binary tree, we can recursively calculate the height of the left and right subtrees, and return the maximum height plus one.

`Checking Balance`:  
A binary tree is balanced if the heights of its left and right subtrees differ by at most one. To check if a binary tree is balanced, we can recursively calculate the height of the left and right subtrees, and check if the difference in heights is at most one.

`Finding Size`:  
The size of a binary tree is the number of nodes in the tree. To find the size of a binary tree, we can recursively calculate the size of the left and right subtrees, and return the sum of the sizes plus one.  
 

## `Traversal`:  
Traversal is the process of visiting each node in the binary tree once in a specific order. There are three main types of tree traversal: in-order, pre-order, and post-order.  

### Pre-order
- Visit root node
- Visit all the nodes in the left subtree
- Visit all the nodes in the right subtree

recursive:  
```python
def preorder_traversal(node):
    if node is not None:
        print(node.data, end=' ')
        preorder_traversal(node.left)
        preorder_traversal(node.right)
```    

iterative:  
```python
def preorder_traversal(root):
    if root is None:
        return

    stack = [root]

    while stack:
        node = stack.pop()
        print(node.data, end=' ')

        # Push the right child first (since we want to visit the left child first)
        if node.right:
            stack.append(node.right)

        # Push the left child (so it will be popped after the right child)
        if node.left:
            stack.append(node.left)
``` 

### In-order
- First, visit all the nodes in the left subtree
- Then the root node
- Visit all the nodes in the right subtree

```python
# Recursive approach
def inorder_traversal(node):
    if node is not None:
        inorder_traversal(node.left)
        print(node.data, end=' ')
        inorder_traversal(node.right)
```  

```python
# Inorder Traversal (Iterative)
def inorder_traversal(root):
    if root is None:
        return

    stack = []  # Create an empty stack
    current = root  # Start from the root

    while stack or current:
        while current:
            stack.append(current)  # Traverse as far left as possible
            current = current.left

        current = stack.pop()  # Pop the top node from the stack
        print(current.data, end=' ')  # Process the node
        current = current.right  # Move to the right subtree
```    
   

### Post-order
- Visit all the nodes in the left subtree
- Visit all the nodes in the right subtree
- Visit the root node

```python
def postorder_traversal(node):
    if node is not None:
        postorder_traversal(node.left)
        postorder_traversal(node.right)
        print(node.data, end=' ')
```    

```python
# Postorder Traversal (Iterative)
def postorder_traversal(root):
    if root is None:
        return

    stack1 = [root]  # Create a stack for the first pass
    stack2 = []  # Create a second stack to reverse the results

    while stack1:
        node = stack1.pop()  # Pop the top node from stack1
        stack2.append(node)  # Push it to stack2

        if node.left:
            stack1.append(node.left)  # Push the left child (if any) to stack1
        if node.right:
            stack1.append(node.right)  # Push the right child (if any) to stack1

    while stack2:
        node = stack2.pop()  # Pop nodes from stack2 to get the postorder sequence
        print(node.data, end=' ')
```  

### Level-order Traversal
Reading the data of a tree by moving in a level by level fashion.   
Breadth-First Search is an algorithm to traverse or search in data structures like a tree or a graph. The algorithm starts with a root node and visit the node itself first. Then traverse its neighbors, traverse its second level neighbors, traverse its third level neighbors, so on and so forth.    
Typically, we use a queue to help us to do BFS.     

```python
def level_order_traversal(root):
    if root is None:
        return

    queue = [root]

    while queue:
        node = queue.pop(0)
        print(node.data, end=' ')

        if node.left:
            queue.append(node.left)
        if node.right:
            queue.append(node.right)
```    

## Top-down Solution  
The "top-down" approach involves visiting each node first, using its information to compute values, and passing these values down to its children when making recursive calls. Think of it as a preorder traversal  
For example, consider finding the maximum depth of a binary tree using a "top-down" approach:  

```python
# Top-down approach
def maximum_depth_top_down(root, depth=1):
    if root is None:
        return 0
    if root.left is None and root.right is None:
        return depth
    left_depth = maximum_depth_top_down(root.left, depth + 1)
    right_depth = maximum_depth_top_down(root.right, depth + 1)
    return max(left_depth, right_depth)
```  

## Bottom-up Solution:  
The "bottom-up" approach, on the other hand, involves making recursive calls to children nodes first and then using their returned values to compute the answer for the current node. Think of it as a postorder traversal  
For instance, when finding the maximum depth of a binary tree using a "bottom-up" approach:  

```python
# Bottom-up approach
def maximum_depth_bottom_up(root):
    if root is None:
        return 0
    left_depth = maximum_depth_bottom_up(root.left)
    right_depth = maximum_depth_bottom_up(root.right)
    return max(left_depth, right_depth) + 1
```   

Recursion can be challenging to grasp, but it's a powerful tool for tree problem-solving. When faced with a tree problem, consider two questions:
* Can you define parameters to help nodes determine their answers?
* Can you use these parameters and the node's value to derive parameters for its children?
If both questions have affirmative answers, the "top-down" approach is suitable. Alternatively, if you can compute the node's answer based on its children's answers, the "bottom-up" approach may be the way to go.  
Practice is essential to become proficient in solving tree problems recursively.
 






