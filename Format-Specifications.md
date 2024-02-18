The format is structured as a list, with each element given an `address` (an index) starting from 1. All content should be printable text. This makes it possible to represent in Scratch lists as well as in text files. If stored in a text file, separate the list elements with newlines or another separating character.

The first element is always an address to where the root object is located. 

# Objects
Object Type | Name | Purpose
--- | --- | ---
V | Value | Store a single value, for example a number or string. Note that it will be stored as a string, the user must convert it if they need to.
P | Pointer | An address to an object stored elsewhere in the list.
A | Array | An array of Pointers and/or Values. Contains the count, followed by groups of 2 elements being the contained object type and the object value. 
AV | Array of Values | An array containing only values. Contains the count, followed by the values of each element. 
D | Dictionary | An array of key-value pairs. Can only contain Pointers and/or Values. Contains the count followed by groups of 3 elements being the key name, object type, and value.
DV | Dictionary of Values | An array of key-value pairs. Contains the count followed by groups of 2 elements being the key name and value.


# Examples
[Examples](https://github.com/awesome-llama/scratch-object-format/tree/main/examples/encoded)

## Array
```json
["alfa","bravo","charlie","delta","echo"]
```
becomes
```
2
AV
5
alfa
bravo
charlie
delta
echo
```

## Dictionary
```json
{"a": "alfa","b": "bravo","c": "charlie","d": "delta","e": "echo"}
```
becomes
```
2
DV
5
a
alfa
b
bravo
c
charlie
d
delta
e
echo
```