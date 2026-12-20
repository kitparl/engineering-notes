## What is a linked list?

A linked list is a linear data structure made of nodes. Each node contains a value and a reference to its successor. Nodes do not need to occupy adjacent memory locations.

```text
head
  |
  v
[10 | next] -> [20 | next] -> [30 | null]
```

- **head** references the first node; it is null for an empty list.
- **next** references another Node object, not its data.
- **null** means there is no next node.
- **tail** is an optional reference to the last node, useful for fast append.

In Java, `Node current = head;` copies a reference, not the object. Changing `current.next` changes that shared node. Reassigning `current = current.next` only moves the local reference.

## Array vs linked list

| Operation | Array (fixed-size) | Singly linked list |
|---|---|---|
| Access index i | O(1) | O(n) |
| Search unsorted values | O(n) | O(n) |
| Insert at front | O(n) shifts | O(1) |
| Remove front | O(n) shifts | O(1) |
| Insert after known node | O(n) shifts | O(1) |
| Append | O(1) if spare capacity | O(n), or O(1) with tail |

Arrays offer good locality and lower per-element overhead. Java arrays of objects store references in slots; the referenced objects themselves may be elsewhere. Linked lists have node-object and reference overhead, and poorer locality. Finding where to insert or delete usually takes O(n); only actual pointer changes at a known position are O(1).

## Types

Singly: each node has next. Doubly: next and prev. Circular: the last node links to the first instead of null.

Use linked lists when sequential traversal and local insertion/deletion suit the problem, not automatically whenever insertion is required.