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
becomes... (addresses have been added at the start of each line for readability)
```
01: 16
02: DV
03: 3
04: a
05: alfa
06: b
07: bravo
08: c
09: charlie
10: AV
11: 4
12: 101
13: 102
14: 103
15: 104
16: D
17: 5
18: key1
19: V
20: hello
21: key2
22: V
23: 123
24: key3
25: V
26: True
27: key4
28: P
29: 2
30: key5
31: P
32: 10
```
