## Description
Represents an array, collection of ordered values. 

## Inherits
[lang.Iterable](lang.Iterable)

## Ability
* [Comparable](Comparable)
* [Well ordered](Well_ordered)
* [Serializable](Serializable)

## Constructors

### this(values..)
Constructs initialized list.
```
puts List(3)      // [3]
puts List(1, "a") // [1, "a"]

// Recommended
puts [1, true, ["a", null]]
```

### this.sized(size:[Int](lang.Int)..)
Constructs a list, which elements are initialized null.
```
puts List.sized(3)    // [null, null, null]
puts List.sized(2, 3) // [[null, null, null], [null, null, null]]
```

### this.cat(list:[List](lang.List))
Concat given lists.
```
puts List.cat([1, 2], [3, 4, 5])  // [1, 2, 3, 4, 5]
```

## Methods and Properties

### op_index(idx:[Int](lang.Int))
### op_index=(idx:[Int](lang.Int), value)

```
let a = [1, 2, 3]
puts a[1]  // 2
puts a[-1] // 3
puts a[3]  // IndexError

a[0] = 100
puts a     // [100, 2, 3]
```

### size:[Int](lang.Int)
Returns count of elements.
