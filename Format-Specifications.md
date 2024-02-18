The format is structured as a list, with each element given an `address` (an index) starting from 1. This makes it possible to represent in Scratch lists as well as in text files with an element per line.

The first element is always an address to where the root object is located. 

## Objects
Object Type | Name | Purpose
--- | --- | ---
V | Value | Store a single value, for example a number or string.
P | Pointer | A memory address.
A | Array | An array of Pointers and/or Values. Contains the number of elements, followed by groups of 2 elements being the contained object type and the object value. 
AV | Array of Values | An array containing only values. Contains the number of elements, followed by the values of each element. 
D | Dictionary | An array of key-value pairs. Can only contain Pointers and/or Values. Contains the number of elements followed by groups of 3 elements being the key name, object type, and value.
DV | Dictionary of Values | An array of key-value pairs. Contains the number of elements followed by groups of 2 elements being the key name and value.
