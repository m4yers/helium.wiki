# Helium Types
It is not call Helium type system because there is no system yet;)

## Type definitions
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

## Type inferring
Helium supports basic type inferring, meaning you do not have to declare a variable or function
type as long as it clear from the following expression(initialization for variable or body of a
function) what type it is gonna be, for example:
```c
// variable type inferring
let a = 10;                      // let a: int = 10;
let b = Point{ x = 10, y = 11 }; // let b: Point = Point{ x = 10, y = 11 };

// function type inferring
fn sum(a: int, y: int)           // fn sum(a: int, y: int): int
{
    a + b;
}

// variable type inferred from function call
let c = sum(1,2);                // let c: int = sum(1,2);
```
Note to myself: the fn definition above should have type void since the single line in function
body is actually a statement because it is terminated by semicolon.

## Primitives

### Boolean
tbd

### Floating-point number
tbd

### Integer
So far I have implemented only the word(32-bit) size signed integer base type:
```c
let a: int = 10;
let b = -123;
let c = a + b;
```

### Pointer
Though pointer is placed into the primitives group it is tricky as usual.

#### Data
Helium data pointer is pretty much like pointer in any other system language: it is a word size
value that can be interpreted as an address to a memory location. When you take an address of
a variable the type of the value is a pointer type:
```c
let a = 10;
let b: &int = &a;

// or with type inferring
let b = &a;

// dereferencing
let c = *c;
```
As expected the pointer dereferencing is generally unsafe operation and it is up to you to make
sure the value pointer points to is a valid typed block, compiler does not provide any checks
whatsoever. There is a default pointer value called `nil`, please do not assume it is equal to `0`,
since for development and debugging purposes I use different value.
```c
let a: &int = nil;
let b = *a;         // bad idea
```
note that to declare a variable initialized to `nil` you need to provide its type explicitly
because `nil` yields a typeless pointer value which makes it impossible to derive a correct type.

Limitations:
> currently it is only possible to take address of a variable directly, some time later i will
generalize it to lvalue.

#### Function
tbd

#### Pointer math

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
