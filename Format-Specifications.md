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

## 1
```json
{
    "key1": "hello",
    "key2": 123,
    "key3": true,
    "key4": {
        "a": "alfa",
        "b": "bravo",
        "c": "charlie"
    },
    "key5": [101,102,103,104]
}
```
becomes
```
16
DV
3
a
alfa
b
bravo
c
charlie
AV
4
101
102
103
104
D
5
key1
V
hello
key2
V
123
key3
V
True
key4
P
2
key5
P
10
```
