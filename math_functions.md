## Functions

### abs(n:[Int](lang.Int)):[Int](lang.Int)
### abs(n:[Float](lang.Float)):[Float](lang.Float)
### abs(n:[Frac](lang.Frac)):[Frac](lang.Frac)
### abs(n:[Complex](math.Complex)):[Float](lang.Float)
```
puts abs(-10) // 10
puts abs(Complex(3.0, -4.0)) // 5.0
```
### atan2(x:[Float](lang.Float), y:[Float](lang.Float)):[Float](lang.Float)
```
// see <math.h>
puts atan2(1.0, 0.0) // 0
puts atan2(0.0, 1.0) // PI/2
```

### pow(n:[Int](lang.Int), e:[Int](lang.Int)):[Int](lang.Int)
### pow(n:[Float](lang.Float), e:[Float](lang.Float)):[Float](lang.Float)
### pow(n:[Frac](lang.Frac), e:[Frac](lang.Frac)):[Frac](lang.Frac)
### pow(n:[Complex](math.Complex), e:[Complex](math.Complex)):[Complex](math.Complex)
```
puts pow(2, 10) // 1024
```

### sin(n:[Float](lang.Float)):[Float](lang.Float)
### sin(n:[Complex](math.Complex)):[Complex](math.Complex)
### cos(n:[Float](lang.Float)):[Float](lang.Float)
### cos(n:[Complex](math.Complex)):[Complex](math.Complex)
### tan(n:[Float](lang.Float)):[Float](lang.Float)
### tan(n:[Complex](math.Complex)):[Complex](math.Complex)
### asin(n:[Float](lang.Float)):[Float](lang.Float)
### asin(n:[Complex](math.Complex)):[Complex](math.Complex)
### acos(n:[Float](lang.Float)):[Float](lang.Float)
### acos(n:[Complex](math.Complex)):[Complex](math.Complex)
### atan(n:[Float](lang.Float)):[Float](lang.Float)
### atan(n:[Complex](math.Complex)):[Complex](math.Complex)
### sinh(n:[Float](lang.Float)):[Float](lang.Float)
### sinh(n:[Complex](math.Complex)):[Complex](math.Complex)
### cosh(n:[Float](lang.Float)):[Float](lang.Float)
### cosh(n:[Complex](math.Complex)):[Complex](math.Complex)
### tanh(n:[Float](lang.Float)):[Float](lang.Float)
### tanh(n:[Complex](math.Complex)):[Complex](math.Complex)
### exp(n:[Float](lang.Float)):[Float](lang.Float)
### exp(n:[Complex](math.Complex)):[Complex](math.Complex)
### log(n:[Float](lang.Float)):[Float](lang.Float)
### log(n:[Complex](math.Complex)):[Complex](math.Complex)

```
// see <math.h>
puts sin(M_PI / 2.0) // 1
puts cos(M_PI)       // -1
```

### round_down(n:[Frac](lang.Frac), d:[Int](lang.Int)):[Frac](lang.Frac)
### round_up(n:[Frac](lang.Frac), d:[Int](lang.Int)):[Frac](lang.Frac)
### round_floor(n:[Frac](lang.Frac), d:[Int](lang.Int)):[Frac](lang.Frac)
### round_ceiling(n:[Frac](lang.Frac), d:[Int](lang.Int)):[Frac](lang.Frac)
### round_half_down(n:[Frac](lang.Frac), d:[Int](lang.Int)):[Frac](lang.Frac)
### round_half_up(n:[Frac](lang.Frac), d:[Int](lang.Int)):[Frac](lang.Frac)
### round_half_even(n:[Frac](lang.Frac), d:[Int](lang.Int)):[Frac](lang.Frac)
```
// see test/math/round.fox

puts round_down(12.345d)     // 12d
puts round_down(12.345d, 1)  // 12.3d
puts round_down(12.345d, -1) // 10d
```

## Constants

### M_PI:[Float](lang.Float)

### M_E:[Float](lang.Float)
