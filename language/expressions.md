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

## Values
Usually values in program are of two types: `lvalue` or `rvalue`. `lvalue` is something that you
can read from and write to, for example a variable or a memory location specified by pointer:
`rvalue` is something that you can only read from but cannot write to, for example `int` literal:
```rust
let a = 10;
let b = 20;

a = 12;     // valid since a is lvalue and 10 is rvalue
a = a;      // valid since both are lvalue
12 = a;     // invalid since 12 is rvalue
12 = 10;    // same
```

### Initialization and Assignment
Consider this example:
```rust
let a = 10;
let b = { x = 10, y = 20 };
let c = [1,2,3]

a = 10;
b = { x = 10, y = 20 };
c = [1,2,3]
```
First part is variables declaration and initializing them with appropriate literals. The second part
is variable assignment using same literals. Any assignment in Helium is always a copy, so:
```rust
def Point = { x: int, y: int }
let a = Point{ x = 10, y = 11 };
let b = Point{ x = 12, y = 13 };

a = b;
```
When `b` assigned to `a` in this example the whole memory block that belongs to `a` is copied to `b`,
but they are still different memory locations:
```rust
assert! (a.x == b.x);
assert! (a.y == b.y);
assert! (&a <> &b);
```

## Function Calls
Calling function in Helium is the same as in most mainstream languages:
```rust
fn sum(a: int, b: int) { a + b }
fn main
{
    sum (40, 2)
}
```

## Blocks
*(TBD)*<br/>
A block is a section of code surrounded by braces:
```rust
fn main
{
    let a = 10;

    {
        let a = 20;
        assert! (a == 20);
    }
}
```
A block can be either a statement or expression depending on its place in code, the example above is
a statement block, this example is expression block:
```rust
let a = { let a = 10; a };
```
Such a block opens a new variable and function namespace *BUT NOT* type namespace. As with functions
the last expression not terminated by `;` is the result of the block.

## Control Constructions
There are two major types of control constructions: branching statements and loops. (TBD) All control
constructions are extended from the Blocks and follow the same rules.

### If
`if` is a branching statement that is no different from other languages and allows you to execute
code based on some conditions:
```rust
let c1 = 1;
let c2 = 3;
let a: int;
if (c1 == 1)
{
    a = if (c2 == 10) { 10 } else { 20 };
}
else
{
    a = 100;
}
```
In this example there are two possible code blocks to execute depending on the value in parentheses.
In the first code block the variable `a` can be assigned either `10` or `20` depending on condition
value of the `if` expression.

### Loops
There a two loops so far in Helium, they are pretty simple and have equivalents in other languages.
At any point in time of execution a loop if `break` statement encountered the control flow escapes
the most inner loop.

#### For
`for` loop in Helium is the way to iterate over integer range:
```rust
let a = 10;
for (i = 0 to 10)
{
    // do stuff
}
```

#### While
`while` loop allows to execute a block of code until certain condition is met:
```rust
while (1)
{
    // infinite loop
}
```

## Macro
Thus far there is no facility to define a macro in the language, but there are some built in macros,
like `assert` and `println`:
```rust
let str = "Hello, World!";
assert! (str <> nil);
println! (str);
```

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

