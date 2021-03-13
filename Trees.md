# BST
### insert, lookup
walk the tree

### remove
```
find the node to remove
case1: leaf node - set edge of nodes parent to null
case2: has 1 child - set edge of nodes parent to the child
case3: has both children - replace node with successor data, remove successor node
```

### successor
```
successor(u): // returns u's successor, or NULL if u does not have a successor
    if u.rightChild != NULL:             // Case 1: u has a right child
        current = u.rightChild
        while current.leftChild != NULL: // find the smallest node in u's right subtree
            current = current.leftChild  // right, all the way to left
        return current
    else:                                // Case 2: u does not have a right child
        current = u             
        while current.parent != NULL:    // traverse up until current node is its parent's left child
            if current == current.parent.leftChild:
                return current.parent
            else:
                current = current.parent
        return NULL // we have reached the root and didn't find a successor, so no successor exists
```
### height
height is the longest distance from the root of the tree to a leaf, where we define "distance" in this case as the number of edges (not nodes) in a path. A tree with just a root has a height of 0, a tree with a root and one child has a height of 1, etc. For the sake of consistency, we say that an empty tree has a height of -1.

## balancing 
many (or most) internal nodes have exactly k children and all leaves are roughly equidistant from the root.  
perfectly balanced binary tree with n elements has a height of log₂(n+1)-1. 

# AVL


# Heap
## Array representation
![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.gatevidyalay.com%2Fwp-content%2Fuploads%2F2019%2F11%2FArray-Representation-of-Heap.png&f=1&nofb=1)

for array index i:  
  parent: floor[(i-1)/2]  
  left child: 2i+1  
  right child: 2i+2

for heap with n elements. Heaps next open slot is at index n (using 0-based indexing)

### peek
`return root`
### insert(element)
```
    place element in next open slot (as defined by a "complete tree")
    while element has a parent and element.priority > element.parent.priority:
        swap element and element.parent
```
### remove
```
    replace the root with the rightmost element of the bottom level of the tree (call it "curr")
    while curr is not a leaf and curr has lower priority than any of its children:
        swap curr and its highest-priority child
```