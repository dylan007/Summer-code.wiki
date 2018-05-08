A heap is a [tree](https://www.hackerearth.com/practice/data-structures/trees/binary-and-nary-trees/tutorial/)-based data structure in which a special relationship exists between each parent and child node pair.

We will be dealing with only binary heaps(henceforth, all heap refers to binary heap) over our summer project. A binary heap can be defined as a binary tree with keys assigned to its nodes, one per node, provided the following two conditions are met:
1. The **Shape Property** - the binary tree is **essentially complete** (or simply complete), i.e., all its levels are full except possibly the last level, where only some rightmost leaves may be missing.
2. The **heap property** - the key in each node has a special relationship with the keys in its children. For example, key<sub>parent</sub> >= each key<sub>child</sub> or key<sub>parent</sub> <= each key<sub>child</sub>.

Consider the 3 trees depicted below:<br>
![Binary trees](https://i.imgur.com/XHpqeHl.png)

The leftmost tree is a heap as it satisfies both the shape as well as the heap properties.
The middle tree is not a heap as it violates the shape property(node with key 5 has no left child).
The rightmost tree is not a heap as it violates the heap property(there is no special relation which is consistent across all parent child node pairs).

An array can be used to simulate a tree in the following way. If we are storing one element at index ***i*** in array ***Arr***, then its parent will be stored at index **[i/2]** (unless its a root, as root has no parent) and can be accessed by **Arr[i/2]** , its left child can be accessed by **Arr[2\*i]** and its right child can be accessed by **Arr[2\*i+1]**. Index of root will be **1** in an array. We consider 1 based indexing for the array. 

![Heap array indexing](https://he-s3.s3.amazonaws.com/media/uploads/2270b0f.jpg)

When talking about Heaps, we consider 2 main kinds:
1. Min Heap : In this the value of the key of each parental node is **less** than all of it's children nodes.
2. Max Heap : In this the value of the key of each parental node is **greater** than all of it's children nodes.

We will discuss Max Heap in detail. After this discussion, Min heap should be pretty intuitive.

#### Construction of Max Heap for a given list of numbers
```
ALGORITHM HeapBottomUp(H [1..n])
//Constructs a heap from elements of a given array
// by the bottom-up algorithm
//Input: An array H [1..n] of orderable items
//Output: A heap H [1..n]
for i ← floor(n/2) downto 1 do
    k ← i; v ← H [k]
    heap ← false
    while not heap and 2 ∗ k ≤ n do
        j ← 2 ∗ k
        if j < n //there are two children
            if H [j ] < H [j + 1] j ← j + 1
        if v ≥ H [j ]
            heap ← true
        else H [k] ← H [j ]; k ← j
    H [k] ← v
```

This algorithm constructs a heap from a given list of elements. The application of this algorithm on the list [2,9,7,6,5,8] is illustrated below.

![Bottom up illustration](https://i.imgur.com/xfysQYX.png)

For a list of N elements, the complexity of constructing a heap out of it will be [**O(N)**](https://www.geeksforgeeks.org/time-complexity-of-building-a-heap/).

#### Heapifying

Let’s assume that we have a heap having some elements which are stored in array ***Arr***. Suppose we want to check and correct that if at a particular index as parent, the **heap property** is maintained, we can use the heapify procedure. The heapify procedure at a particular index can be applied only if both the subtrees at that index have been heapified.

In the heapify process we compare the key value of the node with the keys at all it's child nodes. If the maximum value among all these keys is not the one at the given index, we swap the values at the index and the node with the maximum value and then heapify the node which used to contain the maximum value. Consider the algorithm below which demonstrates the hepification process.

```
ALGORITHM MaxHeapify(Arr[1..N], idx)
// Heapifies the given array at the given index assuming that both the left
// and right subtrees of the given subtrees are perfect max heaps.
// Input: An array Arr[1..N] representing a heap of size N and
// the index idx at which we need to heapify.
// Output: We modify Arr[1..N] so that it represents the max heap

leftchild ← 2 * idx   //left child
rightchild ← 2 * idx + 1      //right child
largest ← idx
if leftchild <= N and Arr[leftchild] > Arr[largest] then
    largest ← leftchild
if rightchild <= N and Arr[rightchild] > Arr[largest] then
    largest ← rightchild
if largest != idx then
    swap the values at Arr[idx] and Arr[largest]
    MaxHeapify(Arr[1..N],largest)
```
See the below illustration for better understanding of the heapification procedure. We call the heapification at the root node. The time complexity of the Heapification algorithm is **O(log n)**.

![Heapification procedure](https://he-s3.s3.amazonaws.com/media/uploads/bb77134.jpg)

#### Inserting a new value

To insert a new key **K** into a heap, we first attach a new node with key K in it after the last leaf of the existing heap. Then shift K up to its appropriate place in the new heap as follows. Compare K with its parent’s key: if the latter is greater than or equal to K, stop (the structure is a heap); otherwise, swap these two keys and compare K with its new parent. This swapping continues until K is not greater than its last parent or it reaches the root.
See the below illustration of this process as we insert a key **10** into a heap with elements **[9,6,8,2,5,7]**.

![img](https://i.imgur.com/k7AGqee.png)

#### Deleting the maximum(root) element

To delete the root or maximum element from a max heap, we swap the root with the last leaf node of the heap. Then we decrease the size of the heap by 1 and then call the heapify process on the modified heap at the root node (*idx = 1*). The time complexity for both insertion and deletion is **O(log n)**

We illustrate the process by deleting the maximum value from a heap with elements **[9,8,6,2,5,1]** below.
![img](https://i.imgur.com/Qm8IySm.png)


Additional Links:
* [Link 1](https://www.geeksforgeeks.org/binary-heap/)
* [Link 2](https://www.hackerearth.com/practice/data-structures/trees/heapspriority-queues/tutorial/)
* [Link 3](https://www.youtube.com/watch?v=t0Cq6tVNRBA)
* [Link 4](https://www.youtube.com/watch?v=B7hVxCmfPtM)