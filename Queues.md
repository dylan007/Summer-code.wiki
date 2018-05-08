![](https://www.w3schools.in/wp-content/uploads/2016/09/data-structure-queue-1.png)

**Queue** is a linear data structure which follows a particular order in which operations are performed: **FIFO** (First in First Out) or **LILO** (Last in Last Out). What this means is that the element that is added first to the list will be deleted the first. The main operations performed on a queue are: 

* **Enqueue**: Adds an item to the queue.
* **Dequeue**: Deletes an item from the queue.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d3/Fifo_queue.png/350px-Fifo_queue.png)

Fig: Enqueue and Dequeue

Real life examples of queue can be a traffic jam at a traffic signal where the car that arrived first leaves first or standing in a queue for your meal where the person who arrives first get their meal first.

### Implementation
Queue can be implemented in two different ways:

* Arrays
* Linked List

## Arrays
In this format an array is used to maintain the order of queue. The main components of such a queue are:
* index at which dequeue takes place, **front**
* index at which enqueue takes place, **rear**
* length of the array, **MAX**
* array itself, **queue**

Following is the algorithm to implement a queue (We initialise front and rear as 0):

### Enqueue:

    begin procedure enqueue: queue, data

       if queue is full //if rear equals to MAX
          return null
       endif

       queue[rear] ← data 
       rear ← rear + 1

    end procedure

### Dequeue:
    begin procedure dequeue: queue

        if queue is empty //if rear equals to 0 or front equals to rear
          return null
       endif
   
       data ← queue[front]
       front ← front + 1
       return data

    end procedure

### Example:
 
![](https://www.studytonight.com/data-structures/images/implementation-of-queue.png)

The **head** in above figure is **front** and **tail** is **rear**. 

The main problem with above implementation is that the maximum number of elements a queue can have is equal to the size of the array and even if after deleting elements doesn’t change that. To counter this problem, we have a few solutions: 

* Reset front and rear when the queue gets empty.
* Maintain only rear index and always delete from index 0. This requires shifting of element after every delete which also increases the complexity.
* Use a [circular queue](https://www.geeksforgeeks.org/circular-queue-set-1-introduction-array-implementation/).

However, the array size i.e, the value of MAX itself remains fixed. Therefore, there is a limitation in the maximum amount of element the queue can contain.

## Linked Lists
A linked list is a sequence of data structures which are connected via **links** i.e Pointers. Each element of the list contains the **data** and a pointer/link to the next element, **next**. It can be visualised as a chain of nodes where every node points to the next node. 
 
Unlike a single empty node head in stacks here we make use of **first (front) and last(rear)** nodes which is used to enqueue, dequeue and traverse the entire list.

### Enqueue:

Let’s say the node to be inserted is temp, then the node pointed to by rear is made to point the node temp.

    begin procedure enqueue: front, rear, temp

       if rear is null //underflow i.e stack is empty
           front ← temp
           rear ← temp
           return      
       endif
	
       rear.next ← temp
       rear ← temp

    end procedure

### Dequeue:
The element that front points is to be deleted. Hence a temporary node is created to store that element, front is made to point to the element this temp node is pointing to and then temp is deleted.

    begin procedure dequeue: front, rear

      if front is null // means the queue is empty
         return null
      endif
	
      temp ← front
      front ← temp.next
      delete temp

      if front is null // the queue is empty after the element has been deleted
         rear ← null     
      endif

    end procedure

### Example

![](http://www.pateanu.ca/yorku/ITEC2610/ch16/images/queue_linked_list1.jpg)

![](http://www.pateanu.ca/yorku/ITEC2610/ch16/images/queue_linked_list2.jpg)

The main advantage of using linked list is that the queeue can grow and shrink according to the needs at runtime i.e the queue built will be dynamic.

## Time Complexity Analysis:

If either of the above methods are used to implement the stack both insertion and deletion will take O(1) time. However linked list works faster when the queue size is relatively high (>1000).

## Important Resourcses:

* [https://www.geeksforgeeks.org/queue-data-structure/#intro](https://www.geeksforgeeks.org/queue-data-structure/#intro) 
* [https://www.hackerearth.com/practice/data-structures/queues/basics-of-queues/tutorial/](https://www.hackerearth.com/practice/data-structures/queues/basics-of-queues/tutorial/)
