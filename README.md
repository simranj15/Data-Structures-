## Overview

This repository contains bare-handed implementations of two foundational data structures in Java:

Stack2<T>: a generic stack implemented using a singly linked list

Set3a<T extends Comparable<T>>: a generic set implemented using a Binary Search Tree (BST)

These implementations emphasize correctness, representation invariants, and core algorithmic operations without relying on Java’s built-in collection classes for internal storage.

## Included Implementations
Stack2<T> — Stack via Singly Linked List

Stack2 represents a stack using a custom Node structure containing stored data and a reference to the next node.

## Supported operations:

push(T x): pushes an element onto the stack in O(1) time

pop(): removes and returns the top element in O(1) time

length(): returns the number of elements

clear(): resets the stack

transferFrom(Stack<T> source): transfers representation from another stack

iterator(): iterates through the stack nodes

## Design notes:

Maintains a top pointer and a length counter

Uses assertion-based checks to enforce representation invariants such as:

length ≥ 0

top is null if and only if the stack is empty

the linked list contains exactly length nodes

Set3a<T extends Comparable<T>> — Set via Binary Search Tree

Set3a represents a set using a binary tree maintained as a Binary Search Tree. All elements are ordered using compareTo, and duplicates are not allowed.

## Supported operations:

add(T x): inserts an element into the set

remove(T x): removes a specified element

removeAny(): removes the smallest (left-most) element

contains(T x): checks whether an element exists in the set

size(): returns the number of elements

clear(): resets the set

transferFrom(Set<T> source): transfers representation from another set

iterator(): iterates over the elements in the BST

Core recursive helper methods:

isInTree: checks for membership using BST traversal

insertInTree: inserts elements while maintaining BST properties

removeSmallest: removes the smallest element in the tree

removeFromTree: removes a specific element and repairs the BST structure

## Key Concepts Demonstrated

Generic programming with type constraints

Linked list manipulation and stack operations

Recursive binary search tree traversal and modification

Representation invariants enforced with assertions

Awareness of time complexity (O(1) stack operations; BST operations dependent on tree height)

## Java

Custom component interfaces (StackSecondary, SetSecondary, BinaryTree)

## Project Context

This project was developed as part of an academic coursework assignment focused on implementing core data structures from scratch. The code emphasizes recursion, correctness, modular design, and maintaining strict representation conventions.

Include the source files in a Java project that provides the required component interfaces.

Instantiate Stack2 or Set3a objects and use their kernel methods such as push, pop, add, remove, and contains.
