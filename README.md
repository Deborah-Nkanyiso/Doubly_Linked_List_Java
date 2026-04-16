# Doubly Linked List (DList) with QuickSort

A generic **Doubly Linked List** implementation in Java with advanced operations and sorting capabilities.

**Author:** DN MBOYI  
**Student Number:** 222019179  
**Assignment:** Doubly Linked List Implementation  
**Course:** CSC03B3 (Data Structures / Java Programming)

---

## Project Description

This project implements a fully functional **generic Doubly Linked List** (`DList<T>`) that supports bidirectional traversal and a wide range of operations. The list implements the `IList<T>` interface and includes efficient merge and QuickSort functionality.

### Key Features

- **Doubly Linked List** with header and trailer sentinel nodes
- Generic type support (`T extends Comparable<T>`)
- Efficient insertion:
  - `addFirst()`, `addLast()`
  - `addBefore()`, `addAfter()`
- Deletion: `remove(Node<T>)`
- Search: `search(T)`
- Utility methods: `head()`, `tail()`, `size()`, `isEmpty()`, `clone()`
- Advanced operations:
  - `splitLess()`, `splitGreater()`, `splitEqual()`
  - `merge(DList<T>)`
  - `quicksort()` (using divide-and-conquer with pivot)
- Conversion to/from arrays: `toArray()`, constructor from array
- Clean `toString()` representation

---

## Files Included

- `DList.java` – Main implementation of the Doubly Linked List
- `Node.java` – Node class for the linked list
- `IList.java` – Interface defining all required operations
- `Test.java` – Comprehensive test class with random data and QuickSort testing
- Compiled `.class` files

---

## Technologies Used

- **Java Generics**
- **Doubly Linked List** with sentinel nodes (header & trailer)
- **Comparable** interface for sorting
- **QuickSort** algorithm (recursive with split & merge)
- **Object-Oriented Design**

---

## How to Run

### Compile and Run
```bash
javac *.java
java Test
