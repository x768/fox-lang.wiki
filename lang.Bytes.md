## Description
Represents a byte array. 

## Inherits
[lang.Sequence](lang.Sequence)

## Ability
* [Comparable](Comparable)
* [Well ordered](Well_ordered)
* [Serializable](Serializable)

## Constructors

### this()
Constructs default value b"".

### this(obj)
* typeof(obj) == Bytes: this = obj
* typeof(obj) == BytesIO: this = obj.data
* Otherwise: this = obj.to_str().to_bytes()

## Methods and Properties

### size:[Int](lang.Int)
Returns length in bytes.

### op_mul(n:[Int](lang.Int)):[Str](lang.Str)
Repeats byte array.

```
puts b"abc" * 3 // abcabcabc
```

### op_index(n:[Int](lang.Int)):[Int](lang.Int)
Returns a byte value at specified index.
```
puts b"abcde"[2]  // 98 (b)
```