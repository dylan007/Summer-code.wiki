![](https://www.tutorialspoint.com/data_structures_algorithms/images/stack_representation.jpg)
 
**Stack** is a linear data structure which follows a particular order in which operations are performed: **LIFO** (Last in First Out) or **FILO** (First in Last Out). What this means is that the element that is added first to the list will be deleted the last. The main operations performed on a stack are: 

* **Push**: Adds an item to the stack.
* **Pop**: Deletes an item from the stack.

 ![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b4/Lifo_stack.png/350px-Lifo_stack.png)

Fig: Push and Pop

Real life example of stack includes a stack of plates where the bottommost plate (which was added to stack first) is used at the end.

### Implementation
Stack can be implemented in two different ways:

* Arrays
* Linked List

## Arrays

In this format an array is used to maintain the order of stack. The main components of such a stack are:
* top most position, **top**
* length of the array, **MAX**
* array itself, **stack**

Following is the algorithm to implement stack (initialize top as -1):

### Push:

    begin procedure push: stack, data

        if stack is full //if top equals to MAX - 1
           return null
        endif

        top ← top + 1
        stack[top] ← data

    end procedure


### Pop:
    begin procedure pop: stack

       if stack is empty //if top equals to -1
          return null
       endif
   
       data ← stack[top]
       top ← top - 1
       return data

    end procedure


### Example:
 
![](https://lh6.googleusercontent.com/62EvJ5_ieDN0DHFY1XjXm694fSJ5xq0d4FgwxVR529zxAcDd8oP0qBVmjd7KaUnKbFN2G5scPDrD01E64zPoyPR9yaRutLQFwBbdaxlpyhwHTjSBjbjYoVF-DHkbio_YXjrNles)

![](https://lh5.googleusercontent.com/dvt4O0la1auK4WMbYVDjWa1cdFKM1aaFkPqOXUX-2jgW_ZQNPfvsioZD62fmUk5UsAHi5Y4WlGfQlItCevsw3STodYpJxqit6PwUeGRU1-xl144QJQMH-g8E7D4YkMlc7Ghe4A8)

The major problem of using array is that the size of the array is fixed. Therefore, we can easily have stack overflow (i.e the stack is full, and no more elements can be pushed).

## Linked Lists

A linked list is a sequence of data structures which are connected via **links** i.e Pointers. Each element of the list contains the data, **item** and a pointer/link to the next element, **next**. It can be visualised as a chain of nodes where every node points to the next node. 

![](https://www.tutorialspoint.com/data_structures_algorithms/images/linked_list.jpg)

**Head** is the top most element which doesn’t contain any item but is simply used to denote the beginning of a list.

### Push:
Elements are always pushed right after the head element. Hence lets say the new node to be pushed is called temp, then **temp** will be made to point to the node head points to, and head will then point to temp.

    begin procedure push: head, temp

        temp.next ← head
        head ← temp

    end procedure


### Pop:
The element the head points to should be deleted as that is the topmost element. Hence a temporary node is created to store the node that is to be deleted. Head points to the node temp was pointing to and then temp is deleted.

     begin procedure pop: head

        if head is null //underflow i.e stack is empty
           return null
        endif

        temp ← head
        head ← temp.next
        delete temp
 
    end procedure


### Example: 

![](https://agostini.tech/wp-content/uploads/2017/01/LinkedList.png)

![](https://agostini.tech/wp-content/uploads/2017/01/LinkedList-1.png)

Fig: Pushing an element

![](http://slideplayer.com/10393837/35/images/19/Stack+as+Linked+List+example.jpg)

 The main advantage of using linked list is that the stack can grow and shrink according to the needs at runtime i.e the stack built will be dynamic.

## Time Complexity Analysis:

If either of the above methods are used to implement the stack both insertion and deletion will take O(1) time. However linked list works faster when the stack size is relatively high (>1000).

## Important Resourcses:
* [https://www.geeksforgeeks.org/stack-data-structure/](https://www.geeksforgeeks.org/stack-data-structure/) (For Stacks)
* [https://www.geeksforgeeks.org/data-structures/linked-list/](https://www.geeksforgeeks.org/data-structures/linked-list/) (For Linked Lists)
* [https://www.tutorialspoint.com/data_structures_algorithms/linked_list_algorithms.htm](https://www.tutorialspoint.com/data_structures_algorithms/linked_list_algorithms.htm) (For Linked Lists)
