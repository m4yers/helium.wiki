# Helium Types
It is not call Helium type system because there is no system yet;)

## Type definitions
Typedefs is a way to define a type simply by assigning a literal name to a type signature. For
example we can define a new `Point` type like this:
```swift
def Point = { x: int, y: int }
```
now, whenever we need a structure with two ints named as `x` and `y` we can simply use this name
instead:
```swift
let p: Point;
```
Note though this named type and anonymously defined record type with the same signature are two
different types, so this won't compile:
```swift
let a = { x = 10, y = 11 };
let b: Point = a;
```
because the first line creates anonymous record type of two ints with fields `x` and `y` and the
second line creates a type with the same signature but with a already defined name. But there is
a way of course to make it work, as you can see the bit patterns of two variables will be the same
so we could just use type cast(more on type cast later):
```swift
let a = { x = 10, y = 11 };
let b: Point = a as Point;
```
this gives compiler a hint that you are OK with assigning a value to a variable of unmatched types,
and if everything is checked out(types sizes and stuff) the code will compile successfully.

Type definitions of course can be nested, for example:
```swift
def Point = { x: int, y: int, z: int }
def Triangle = { a: Point, b: Point, c: Point }
def Mesh = [Triangle;1024]
```

## Type inferring
Helium supports basic type inferring, meaning you do not have to declare a variable or function
type as long as it clear from the following expression(initialization for variable or body of a
function) what type it is gonna be, for example:
```swift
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
```swift
let a: int = 10;
let b = -123;
let c = a + b;
```

### Pointer
Though pointer is placed into the primitives group it is tricky as usual. In this part pointers
are explained generally, structured types have additional means working with pointer values.

#### Data
Helium data pointer is pretty much like pointer in any other system language: it is a word size
value that can be interpreted as an address to a memory location. When you take an address of
a variable the type of the value is a pointer type:
```swift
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
```swift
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
There is basic pointer math in helium, when you add or subtract a pointer value compiler will
scale the actual value by the type size that pointer points to:
```swift
let a = [Point{x = 10, y = 11}, Point{x = 12, y = 13}];
let b = a as &int;

assert! (&a == b);
assert! (*b == a[0].x);

b = b + 1;
assert! (*b == a[0].y);

b = b + 1;
assert! (*b == a[1].x);

b = b + 1;
assert! (*b == a[1].y);

b = b - 1;
assert! (*b == a[1].x);

b = b - 1;
assert! (*b == a[0].y);

b = b - 1;
assert! (*b == a[0].x);
```
here we define an array `a` of two record types of two ints and then typecast it to `&int`, every
time we do math on `b` the right operand(always an `int` expression) is scaled by the size of `int`
which is 4 bytes on x32 arch and 8 bytes on x64.

## Structured types
These types as opposed to primitives have a certain internal structure and usually span multiple
bytes, thus require additional means to reference its parts. The values of these types are always
passed by the actual value, and do not downgrade to pointers like arrays in C. So, for example you
have two records, assigning one to another will copy the whole byte blob assigned to it:
```swift
let a = Point{ x = 10, y = 11 };
let b = a; //copy
```
after running this snippet `a` and `b` are completely separate record variables that store the same
values, no additional space is allocated except these two records, the values from `a` to `b` are
just copied word-by-word.

tbd:
BUT, there is a trick to avoid copying you should not use;) called aliasing:
```swift
let a = Point{ x = 10, y = 11 };
let b: @Point = a;
```
More on aliasing read in the corresponding part of the wiki.

tbd:<br/>
The copying of structured values works also across function borders when you pass an array or
a record it will be copied into new stack frame and when you return a structured value from
a function call the value will be copied into the current frame stack:
```swift
fn toPoint(a:[int;2]) { a as Point }
let p = toPoint([10,11]);
```
though a very stupid example but it shows that you can easily pass an array to a function call
by value and get back an structured `Point` object by value.

### Arrays
There are two ways to declare a variable of type array, either using explicit typed variable or
through type inferring of array expression.

#### Array Type
Array type is denoted as `[T; N]`, for the element type, `T`, and the non-negative compile time
constant size, `N`, for example:
```swift
let a: [int;3];
a[0] = 10;
a[1] = 11;
a[2] = 12;
```
Helium does not initialize arrays with default values, it is up to you.

#### Array Expression
Array expression is denoted as `[e0, e1, ..., eN]` where all elements `e` are of the same type:
```swift
let a = [1, 2, 3];
let b = [Point{}, Point{}, Point{}];
let c = [1, "surprise, motherfucker"] // ERROR
```
using array expression allows you not to declare variable type explicitly.

### Record
Records is the way to define custom types. As with arrays there are two ways to declare a record
variable, either through explicit typed declaration or through record expression

#### Record Type
Record type is denoted as `{ f0: T0, f1: T1, ..., fN: TN }` where each field `f` has a type `T`:
```swift
let a: { x:int, y: int };
a.x = 10;
a.y = 11;
```

#### Record Expression
Record expression is denoted as `{ f0 = v0, f1 = v1, ..., fN = vN }` where each field `f` has an
assigned to it value `v`:
```swift
let a = { x = 10, y = 11 };
let b = { a = "hello", b = "world" };
let c = { p = a, n = b };
```
Note that the type of value is *always* inferred and there is no way to define it except using
record typedefs. All these three record expressions declare anonymous record types which are
defined by their field names and types.

#### Record Type Definitions
Using anonymous record types is not very convenient so you can assign a name to a record type:
```swift
def Vector3D = { x: int, y: int, z: int};
let a: Vector3D = Vector3D{ x = 10, y = 11, z = 12 };
```
It is not necessary in case of named record types to pass all the fields or even maintain right
order, compiler will figure out what you meant based on the type and fill out missed fields with
default values:
```swift
let a = Vector3D{ z = 10, x = 12 };
let b = Vector3D{};
```
this is also true for nested types:
```swift
def Triangle = { a: Vector3D, b: Vector3D, c: Vector3D }
let a = Triangle{};
```
this will recursively initialize every field and subfield of variable `a` to `0`.

#### Record Type Pointers
When you take an address of a record you still can access its fields using a special `jump` operator:
```swift
let a = Point{ x = 10, y = 11 };
let p = &a;
p:x = 13;
```
this operator allows you to jump across multiple pointers like this:
```swift
let a = Point{};
let b = &a;
let c = &b;
let d = &c;

d:::x = 10;
```
the pointer `d` is dereferenced 3 times(technically 2 due to record implementation details but who
cares) and then accesses field `x` of variable(or rather location it references) `a`. This will
work as long all the times along the dereference route are correct and inferred properly.

### Union
tbd

### Tuple
tbd

### String
Helium has a notion of strings as a length prefixed series of bytes, thus at the moment it supports
ASCII characters only. You cannot use `str` type directly, instead you will use `&str`:
```swift
let a = "Hello, world!";
let s: &str = "My name is Boris. London is the capital of Great Britain";
```
if you try to dereference this pointer Sun will collapse and all the stars will go supernova,
seriously don't, i have not decided how to handle this yet;)

Using length-prefixed strings is way superior to the nul-terminated strings in two major features:
 - getting a string length is a `O(1)` operation
 - whenever you pass or copy a string its length will always be there and you do not have to worry
 about appending `\0` char.

Strings declared such as one above are all statically allocated, meaning they located in `.data`
segment and it would be very stupid to try change this kind of strings.

## Type casts
For example, you have an object of one type and for some reason you want to `view` it as another,
to do so Helium provides a very simple typecast keyword `as`:
```swift
let a = [10, 12];
let b = a as Point;
a.x // 10
a.y // 12
```
the second line above casts and array of two `int` to a similar structure of record `Point` which
also contains two `int` values.

In order to type successfully the types must be of the same type, so the following won't work:
```swift
let a = { x = 10, y = 11, z = 12 };
let b = a as Point;
```
because `a` points to a record of 3 `int` values and type `Point` expects two.

Or should scale properly in case of structured types:
```swift
let a = [Point{x = 10, y = 11}, Point{x = 12, y = 13}];
let b = a as [int;4];
b[0] // 10
b[1] // 11 and so on
```
note though this kind of casting DOES copy the whole thing into a new location. To prevent copying
you can use aliasing.

Same scaling rules applies for pointer casts:
```swift
let a = [Point{x = 10, y = 11}, Point{x = 12, y = 13}];
let b = &a;
let c = b as &int;
*c     // 10
*(c+1) // 11
```

The example above can be one line shorter due to the record(and array) implementation details,
so, getting pointer of a record is basically a matter of type casting anyway and you can write the
same example like this:
```swift
let a = [Point{x = 10, y = 11}, Point{x = 12, y = 13}];
let b = a as &int;
*b     // 10
*(b+1) // 11
```

## Aliasing
Also you can call it referencing
