## Description
Represents an UTF-8 string. 

## Inherits
[lang.Sequence](lang.Sequence)

## Ability
* [Comparable](Comparable)
* [Well ordered](Well_ordered)
* [Serializable](Serializable)

## Constructors

### this()
Constructs default value "".

### this(obj)
Converts obj to Str.

## Methods and Properties

### size:[Int](lang.Int)
Returns string length in Unicode codepoint.

### op_mul(n:[Int](lang.Int)):[Str](lang.Str)
Repeats string.

```
puts "abc" * 3 // abcabcabc
```

### op_index(n:[Int](lang.Int)):[Char](lang.Char)
Returns a character at specified index.
```
puts "abcde"[2]  // b
```