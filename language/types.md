# Helium Types
It is not call Helium type system because there is no system yet;)

## Typedefs
Typedefs is a way to define a type simply by assigning a literal name to a type signature. For
example we can define a new `Point` type like this:
```c
def Point = { x: int, y: int }
```
now, whenever we need a structure with two ints named as `x` and `y` we can simply use this name
instead:
```c
let p: Point;
```
Note though this named type and anonymously defined record type with the same signature are two
different types, so this won't compile:
```c
let a = { x = 10, y = 11 };
let b: Point = a;
```
because the first line creates anonymous record type of two ints with fields `x` and `y` and the
second line creates a type with the same signature but with a already defined name. But there is
a way of course to make it work, as you can see the bit patterns of two variables will be the same
so we could just use type cast(more on type cast later):
```c
let a = { x = 10, y = 11 };
let b: Point = a as Point;
```
this gives compiler a hint that you are OK with assigning a value to a variable of unmatched types,
and if everything is checked out(types sizes and stuff) the code will compile successfully.

Type definitions of course can be nested, for example:
```c
def Point = { x: int, y: int, z: int }
def Triangle = { a: Point, b: Point, c: Point }
def Mesh = [Triangle;1024]
```

## Primitives

### Boolean
tbd

### Floating-point number
tbd

### Integer
The very basic type for every language out there, so far I have implemented only the word(32-bit)
size integer base type

### Pointer

## Structured types
### Array
A fixed-size stack-based array, denoted [T; N], for the element type, T, and the non-negative
compile time constant size, N. The are three ways to create a variable of array type, the first is
to declare array var type explicitly, the second is to use auto type inferring from an array
expression, and the last is to use typedef of array type.

Examples:
---
```c
// explicit declaration
let a: [int;3];
a[0] = 10;
a[1] = 11;
a[2] = 12;

// type inferring
let b = [1, 2, 3];

// array type def
def Arr = [int;3]
let c: Arr;
```
Note, however, that the first and the second variables in the example share the same array type of
3 ints, but the third one defined its another type which is based on array of 3 ints but is not
strictly equal to it.
### Record
Records is the way to define custom types. As with the arrays there are three ways to declare
a variable of record type.

Examples:
---
```
// explicit declaration
let a: { x:int, y: int };
a.x = 10;
a.y = 11;

// type inferring
let b = { x = 10, y = 11 };

// record typedef
def Point = { x:int, y:int }
let c: Point = Point{ x = 10, y = 11 };

// or simply with type infering
let c = Point{ x = 10, y = 11 };
```
Again, note that first two variables share the same anonymous record type of two int fields, but
the third one defined its own custom type Point which is compatible but not strictly equal with
the anonymous type of the first two variables.

Records support partial initialization, meaning you do not have to supply all fields or maintain
the direct order of the type declaration. Missed fields will be initialized with the default value
of the field type, e.g. 0 for integers.

Examples:
---
```
// partial init
let d = Point{ y = 10 };

// complex partial init
def Rectangle = { tl: Point, br: Point }
let e = Rectangle{ br = Point{ y = 10 }};
```
### Union
### Tuple
### String

## Type casts
