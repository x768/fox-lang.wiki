Comparable is an ability of class.
```
let a = 1   // Int class has Comparable ability
let b = 2
puts a == b // false
puts a != b // true

let h = {}
h[a] = 1
h[b] = 2
```

## Requirement
Requires to implement following methods.

### op_eq(r):[Bool](lang.Bool)
Returns true if objects are equival.

```
let a = [1, 2, 3]
let b = [1, 2, 3]
let c = b
puts a == b // true
puts b == c // true
```

### hash:[Int](lang.Int)
Returns hash value [0 - 2^31).

```
let a = [1, 2, 3]
let b = [1, 2, 3]
let c = [1, 3, 4]
puts a.hash == b.hash // true
puts b.hash == c.hash // ???
```
