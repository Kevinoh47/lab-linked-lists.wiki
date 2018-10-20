Welcome to the lab-linked-lists wiki!

Linked lists are similar to arrays, at least superficially. Underneath the hood, however, there are significant differences.

Although we treat arrays as if we can manipulate their size by pushing new elements on and off of them, JavaScript masks much of their complexity. Just as in other languages, arrays in js require contiguous space in memory, so are sized in advance. Changing their size means copying out the array to a new set of contiguous memory.

By contrast, linked lists do not require contiguous memory, as they use a pointer from one node to the next. The first node of a linked list is designated the head. The final node, the tail, has a null pointer. All the other nodes point forward to the next node.

That is the case for singly linked list. Another flavor is doubly linked lists, which point forward and backward.

Whereas an array value can be read instantly via the element index, to find a particular value in a linked list, we must search from the head, one at a time.

We traverse the linked list via a while loop, commonly checking for while list.next is not null.

Whereas in arrays we push values onto an array, for a linked list we append. And to put an element into the middle of a linked list, we find the previous element, grab its next value, change its next value to the new node, and set the new node's next value to the previous element's old next value.
