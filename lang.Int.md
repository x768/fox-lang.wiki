## Description
Represents an arbitrary-length integer value. 

## Inherits
[lang.Number](lang.Number)

## Ability
* [Comparable](Comparable)
* [Well ordered](Well_ordered)
* [Serializable](Serializable)

## Constructors

### this()
Constructs default value 0.

### this(obj)
Converts obj to Int.
If failed, returns 0.

### parse(src:[Str](lang.Str), radix:[Int](lang.Int))
Converts src to string strictly.
If failed, raises ParseError.
```
puts Int()          // 0
puts Int(3.14)      // 3
puts Int("-12")     // -12
puts Int("foobar")  // 0

puts Int.parse("FF", 16) // 255
puts Int.parse("foo")    // ParseError
```

## Methods and Properties

### op_plus():[Int](lang.Int)
### op_minus():[Int](lang.Int)
Arithmetic operators.

```
puts 1.op_minus()  // -1
puts -1
```

### op_add(r:[Int](lang.Int)):[Int](lang.Int)
### op_sub(r:[Int](lang.Int)):[Int](lang.Int)
### op_mul(r:[Int](lang.Int)):[Int](lang.Int)
### op_div(r:[Int](lang.Int)):[Int](lang.Int)
### op_mod(r:[Int](lang.Int)):[Int](lang.Int)
Arithmetic operators.

```
puts 1.op_and(1)  // same as 1+1
puts 1 + 1
```

### op_and(r:[Int](lang.Int)):[Int](lang.Int)
### op_or(r:[Int](lang.Int)):[Int](lang.Int)
### op_xor(r:[Int](lang.Int)):[Int](lang.Int)
### op_lsh(r:[Int](lang.Int)):[Int](lang.Int)
### op_rsh(r:[Int](lang.Int)):[Int](lang.Int)
Bitwise operators.

```
puts 0x01 | 0x04  // 5
puts 0x07 & 0x09  // 1
puts 1 << 8       // 256
```

### to_char():[Char](lang.Char)
Converts integer value to a Unicode codepage.

```
puts 65.to_char()  // A
```
