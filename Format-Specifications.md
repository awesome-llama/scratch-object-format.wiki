The format is structured as a list, with each element given an `address` (an index) starting from 1. All content should be printable text. This makes it possible to represent in Scratch lists as well as in text files. If stored in a text file, separate the list elements with newlines or another separating character.

The first element is always an address to the root object. 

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
01: D
02: 5
03: key1
04: V
05: hello
06: key2
07: V
08: 123
09: key3
10: V
11: TRUE
12: key4
13: P
14: 18
15: key5
16: P
17: 26
18: DV
19: 3
20: a
21: alfa
22: b
23: bravo
24: c
25: charlie
26: AV
27: 4
28: 101
29: 102
30: 103
31: 104
```
