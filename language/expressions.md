# Expressions

## Literals
There four literal types so far: integer and string, array and record. Integer literal has a type
that occupies natural word size of a machine(which is 32bit for now) and called `int`:
```rust
let a: int = 10;
```
`10` is a `int` literal thus we can omit the explicit variable type and let compiler to infer it
from the literal value:
```rust
let a = 10;
```
These two code snippets are equal. String literal yields a pointer to a `.data` segment location that
is of type `str`. String type is a compound type first 4 bytes(or rather of natural word) of it is
the length of the string the rest is a sequance of bytes representing ASCII encoded characters:
```rust
let s: &str = "Hello, world!";
```
Again, you do not have to type in the exact literal type to use it:
```rust
let s = "Hellow, world!";
```
Because the string is stored in the `.data` segment it would be a waste of space to store equal
string literals several times at different locations, thus equal string literals will yield the
same pointer to the `.data` segment location and this assertion stands:
```rust
assert! ("aabb" == "aabb");
```

## Operators
Operands in Helium are split into four major groups: arithmetic, logic, comparison operators, pointer
arithmetic operators.

### Arithmetic
These operators are meant to do simple math: addition, subtraction, multiplication and division.
The result of these operators largely depends on operands. Thus far Helium supports only word size
integers and the arithmetic operators are limited to this type only. Addition and subtraction are
relatively simple operations and done in one machine cycle:
```rust
assert! ( (40 + 2) == 42 );
assert! ( (44 - 2) == 42 );
```

Multiplication is a bit more complex thing and can take several cycles to complete:
```rust
assert! ( (21 * 2) == 42 );
```

Division is even more complexer thing to achieve especially with integer values. When two positive
integer values are divided the result is quotient of this operation and the remainder is dropped,
so this assertion stands:
```rust
assert! ((5/2) == 2);
```
Division of negative number is a tricky one and usually result is machine implementation dependent,
so do not do negative division if you can.

### Logic
These operators produce a boolean result, since there is no such type in Helium now two integer
values are used: `0` as `false` and `1` as `true`. These are all logical operators:
```rust
// and
assert! ((1 && 1) == 1);
assert! ((0 && 1) == 0);
assert! ((1 && 0) == 0);
assert! ((0 && 0) == 0);

// or
assert! ((1 || 1) == 1);
assert! ((0 || 1) == 1);
assert! ((1 || 0) == 1);
assert! ((0 || 0) == 0);
```

### Comparison
These operators are similar to logical and yield a boolean result that tells some relation between
operands.

```rust
// equal
assert! (( 1 == 1) ==  1);
assert! (( 1 == 2) ==  0);
assert! (( 2 == 1) ==  0);

// not equal
assert! (( 1 <> 1) ==  0);
assert! (( 1 <> 2) ==  1);
assert! (( 2 <> 1) ==  1);

// greater than
assert! (( 1  > 2) ==  0);
assert! (( 2  > 1) ==  1);

// less than
assert! (( 1  < 2) ==  1);
assert! (( 2  < 1) ==  0);

// greater or equal
assert! (( 1 >= 1) ==  1);
assert! (( 1 >= 2) ==  0);
assert! (( 2 >= 1) ==  1);

// less than or equal
assert! (( 1 <= 1) ==  1);
assert! (( 1 <= 2) ==  1);
assert! (( 2 <= 1) ==  0);
```

### Pointers
Some arithmetic operators are overloaded to be used with pointer values, these are plus and minus.
When performing these operations the value of integer operand is scaled by the size of the type
the pointer points to:
```rust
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

## Variables
### lvalue and rvalue
### Initialization Expressions

## Functions

## Loops

## Macro

## Precedence and Association
I am lazy to draw a table here an exert from helium bison file: 
```perl
%precedence   LOWEST

%precedence   EMARK
%precedence   ASM

%precedence   AS TYPE

%precedence   THEN
%precedence   ELSE DO OF
%precedence   EQ
%left         OR
%left         AND
%nonassoc     GE LE EQEQ NEQ LT GT
%left         MINUS PLUS
%left         STAR DIVIDE
%left         UMINUS
%left         DOT COLON
%precedence   ID
%precedence   LBRACK
%precedence   LBRACE
%precedence   LPAREN RPAREN

%precedence   HIGHEST
```

