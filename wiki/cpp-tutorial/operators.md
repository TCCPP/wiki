# Operators

Operators are symbols that perform operations on numbers, variables, pointers, and even functions with operator
overloading. C++ operators mostly share the same symbols and behavior you already know from elementary mathematics.
Below is a breakdown of the operator groups defined by the C++ standard.

## What Are Operators?

Operators are symbols used to perform operations on variables or values. For example:

```c++
int value = 5 + 10; // value = 15
```

We can also do operations between variables or even variables and values like:

```c++
int a = 5;
int b = 10;
int value = a + b; // value = 15
// OR
int result = 10 + a; // result = 15
```

Operators in C++ can be classified into 6 groups:

1. Arithmetic Operators
2. Assignment Operators
3. Relational Operators
4. Logical Operators
5. Bitwise Operators
6. Other Operators

## Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations. These are the most commonly used operators and work
similarly to basic mathematics.

| Operator | Description    | Example          | Result |
| -------- | -------------- | ---------------- | ------ |
| `+`      | Addition       | `5 + 3`          | `8`    |
| `-`      | Subtraction    | `5 - 3`          | `2`    |
| `*`      | Multiplication | `5 * 3`          | `15`   |
| `/`      | Division       | `10 / 2`         | `5`    |
| `%`      | Reminder       | `10 % 3`         | `1`    |
| `++`     | Increment      | `int a = 5; a++` | `6`    |
| `--`     | Decrement      | `int a = 5; a--` | `4`    |

### Basic Examples for Arithmetic Operators:

```c++
int a = 10;
int b = 3;

int sum = a + b;        // 13
int difference = a - b; // 7
int product = a * b;    // 30
int quotient = a / b;   // 3 (integer division)
int remainder = a % b;  // 1
```

### Division Behavior

Division in C++ behaves differently based on the types of the values or variables involved. Some examples are given
below:

```c++
int x = 7 / 2;      // 3 (integer division, decimal part truncated)
double y = 7.0 / 2; // 3.5 (floating-point division)
double z = 7 / 2.0; // 3.5 (at least one operand is floating-point)
```

### Increment and Decrement

The increment (`++`) and decrement (`--`) operators have two forms: prefix and postfix.

```c++
int a = 5;
int b = ++a; // Prefix: increment a first, then assign. a = 6, b = 6
int c = a++; // Postfix: assign a first, then increment. a = 7, c = 6

int x = 10;
int y = --x; // Prefix: decrement x first, then assign. x = 9, y = 9
int z = x--; // Postfix: assign x first, then decrement. x = 8, z = 9
```

## Assignment Operators

Assignment operators are used to assign values to variables. The basic assignment operator is `=`, but C++ provides
compound assignment operators that combine arithmetic operations with assignment. Assignment is evaluated right to left:
the value on the right-hand side is assigned to the left-hand side, in some cases after an operation.

| Operator | Description            | Example   | Equivalent To |
| -------- | ---------------------- | --------- | ------------- |
| `=`      | Simple assignment      | `a = 5`   | `a = 5`       |
| `+=`     | Add and assign         | `a += 3`  | `a = a + 3`   |
| `-=`     | Subtract and assign    | `a -= 3`  | `a = a - 3`   |
| `*=`     | Multiply and assign    | `a *= 3`  | `a = a * 3`   |
| `/=`     | Divide and assign      | `a /= 3`  | `a = a / 3`   |
| `%=`     | Modulus and assign     | `a %= 3`  | `a = a % 3`   |
| `&=`     | Bitwise AND and assign | `a &= 3`  | `a = a & 3`   |
| `\|=`    | Bitwise OR and assign  | `a \|= 3` | `a = a \| 3`  |
| `^=`     | Bitwise XOR and assign | `a ^= 3`  | `a = a ^ 3`   |
| `<<=`    | Left shift and assign  | `a <<= 2` | `a = a << 2`  |
| `>>=`    | Right shift and assign | `a >>= 2` | `a = a >> 2`  |

### Examples

```c++
int value = 10;
value += 5;  // value = 15
value -= 3;  // value = 12
value *= 2;  // value = 24
value /= 4;  // value = 6
value %= 4;  // value = 2
```

Compound assignment operators are a shorter way to update a variable based on its current value. For some types with
overloaded operators they may also be faster, though compiler optimizations make most equivalent.

## Relational Operators

Relational operators (also called comparison operators) are used to compare two values. They return a boolean result:
`true` or `false`.

| Operator | Description              | Example  | Result  |
| -------- | ------------------------ | -------- | ------- |
| `==`     | Equal to                 | `5 == 5` | `true`  |
| `!=`     | Not equal to             | `5 != 3` | `true`  |
| `>`      | Greater than             | `5 > 3`  | `true`  |
| `<`      | Less than                | `5 < 3`  | `false` |
| `>=`     | Greater than or equal to | `5 >= 5` | `true`  |
| `<=`     | Less than or equal to    | `5 <= 3` | `false` |

### Examples

```c++
int a = 10;
int b = 20;

bool is_equal = (a == b);        // false
bool is_not_equal = (a != b);    // true
bool is_greater = (a > b);       // false
bool is_less = (a < b);          // true
bool is_greater_equal = (a >= 10); // true
bool is_less_equal = (b <= 20);  // true
```

These operators are commonly used in conditional statements:

```c++
int age = 18;

if (age >= 18) {
    std::cout << "You are an adult.\n";
}
```

> [!WARNING]
>
> Be careful not to confuse `=` (assignment) with `==` (comparison). Using `=` in a conditional statement is a common
> mistake that can lead to unexpected behavior.

## Logical Operators

Logical operators are used to combine multiple boolean expressions or to invert boolean values. They are essential for
creating complex conditional statements.

| Operator | Description | Example           | Result  |
| -------- | ----------- | ----------------- | ------- |
| `&&`     | Logical AND | `true && false`   | `false` |
| `\|\|`   | Logical OR  | `true \|\| false` | `true`  |
| `!`      | Logical NOT | `!true`           | `false` |

### Logical AND (`&&`)

Returns `true` only if both operands are `true`.

```c++
int age = 25;
bool has_license = true;

if (age >= 18 && has_license) {
    std::cout << "You can drive.\n";
}
```

### Logical OR (`||`)

Returns `true` if at least one operand is `true`.

```c++
bool is_weekend = false;
bool is_holiday = true;

if (is_weekend || is_holiday) {
    std::cout << "Time to relax!\n";
}
```

### Logical NOT (`!`)

Inverts the boolean value.

```c++
bool is_raining = false;

if (!is_raining) {
    std::cout << "It's a nice day!\n";
}
```

### Short-Circuit Evaluation

C++ uses short-circuit evaluation for logical operators:

- For `&&`, if the left operand is `false`, the right operand is not evaluated
- For `||`, if the left operand is `true`, the right operand is not evaluated

```c++
int x = 5;
// The second condition is never checked because the first is false
if (x > 10 && ++x > 0) {
    // This won't execute
}
// x is still 5, not 6
```

This behavior can be useful for avoiding errors:

```c++
int* ptr = nullptr;
// Check if ptr is valid before dereferencing
if (ptr != nullptr && *ptr > 0) {
    // Safe to use *ptr here
}
```

## Bitwise Operators

Bitwise operators perform operations on individual bits of integer types. They are useful for low-level programming,
working with binary data, flags, and performance-critical code.

| Operator | Description | Example  | Result (binary)             |
| -------- | ----------- | -------- | --------------------------- |
| `&`      | Bitwise AND | `5 & 3`  | `1` (`0101 & 0011 = 0001`)  |
| `\|`     | Bitwise OR  | `5 \| 3` | `7` (`0101 \| 0011 = 0111`) |
| `^`      | Bitwise XOR | `5 ^ 3`  | `6` (`0101 ^ 0011 = 0110`)  |
| `~`      | Bitwise NOT | `~5`     | `-6` (inverts all bits)     |
| `<<`     | Left shift  | `5 << 1` | `10` (`0101 -> 1010`)       |
| `>>`     | Right shift | `5 >> 1` | `2` (`0101 -> 0010`)        |

### Bitwise AND (`&`)

Sets each bit to 1 if both corresponding bits are 1. Otherwise sets the bit to 0.

```c++
unsigned int a = 12; // 1100 in binary
unsigned int b = 10; // 1010 in binary
unsigned int result = a & b; // 1000 in binary = 8
```

Common use: checking if specific bits are set (masking).

```c++
const unsigned int READ_PERMISSION = 0b100;
unsigned int permissions = 0b110;

if (permissions & READ_PERMISSION) {
    std::cout << "Has read permission\n";
}
```

### Bitwise OR (`|`)

Sets each bit to 1 if at least one corresponding bit is 1.

```c++
unsigned int a = 12; // 1100 in binary
unsigned int b = 10; // 1010 in binary
unsigned int result = a | b; // 1110 in binary = 14
```

Common use: setting specific bits (flags).

```c++
const unsigned int READ = 0b100;
const unsigned int WRITE = 0b010;
unsigned int permissions = READ | WRITE; // 0b110
```

### Bitwise XOR (`^`)

Sets each bit to 1 if the corresponding bits are different. If they are the same, set them to 0.

```c++
unsigned int a = 12; // 1100 in binary
unsigned int b = 10; // 1010 in binary
unsigned int result = a ^ b; // 0110 in binary = 6
```

Common use: toggling specific bits.

```c++
unsigned int flags = 0b101;
flags ^= 0b001; // 0b100 (bit 0 turned off)
flags ^= 0b001; // 0b101 (bit 0 turned back on)
```

### Bitwise NOT (`~`)

Inverts all bits (1 becomes 0, 0 becomes 1).

```c++
uint8_t a = 12; // 00001100 in binary
uint8_t result = ~a; // 11110011 in binary
```

### Left Shift (`<<`)

Shifts bits to the left, filling with zeros. Each shift left multiplies the value by 2.

```c++
unsigned int a = 5;  // 0101 in binary
unsigned int result = a << 2; // 10100 in binary = 20
```

### Right Shift (`>>`)

Shifts bits to the right. Each shift right divides the value by 2 (integer division).

```c++
unsigned int a = 20; // 10100 in binary
unsigned int result = a >> 2; // 00101 in binary = 5
```

> [!NOTE]
>
> For signed integers, right shift performs an arithmetic shift, which preserves the sign bit. For unsigned integers,
> right shift fills with zeros.
>
> Shifting by a negative amount, or by an amount greater than or equal to the bit width of the type, is undefined
> behavior.

## Other Operators

C++ provides several other operators that don't fit into the previous groups but are essential for various programming
tasks. These become more useful as you write more C++, so feel free to explore them as you go.

### Conditional Operator (`? :`)

The conditional operator (informally called the "ternary operator") is a shorthand for `if-else` statements. It takes
three operands.

**Syntax:** `condition ? value_if_true : value_if_false`

```c++
int a = 10;
int b = 20;
int max = (a > b) ? a : b; // max = 20
```

This is equivalent to:

```c++
int max;
if (a > b) {
    max = a;
} else {
    max = b;
}
```

### Comma Operator (`,`)

The comma operator evaluates multiple expressions from left to right and returns the value of the rightmost expression.

```c++
int a = (5, 10, 15); // a = 15

int x = 1;
int y = 2;
int result = (++x, ++y); // x = 2, y = 3, result = 3
```

It's most commonly seen in the increment section of `for` loops:

```c++
int i = 0;
int j = 10;
for (; i < j; ++i, --j) {
    // Multiple operations in the increment section
}
```

> [!WARNING]
>
> The comma operator is a clever trick that is rarely the clearest choice and separate statements should be preferred.

### Sizeof Operator

The `sizeof` operator returns the size (in bytes) of a type or variable.

```c++
int size_of_int = sizeof(int);        // Usually 4
int size_of_double = sizeof(double);  // Usually 8
```

### Member Access Operators

These operators are used to access members of structures, classes, and pointers.

```c++
struct Point {
    int x;
    int y;
};

Point p;
p.x = 10;     // Dot operator for direct access
p.y = 20;

Point* ptr = &p;
ptr->x = 30;  // Arrow operator for pointer access
ptr->y = 40;

// ptr->x is equivalent to (*ptr).x
```

### Address-Of and Dereference Operators

The address-of operator (`&`) returns the memory address of a variable, while the dereference operator (`*`) accesses
the value at a given address.

```c++
int value = 42;
int* ptr = &value;  // ptr holds the address of value
int result = *ptr;  // result = 42 (dereference ptr)

*ptr = 100;         // Changes value to 100
```

> [!NOTE]
>
> Only dereference a pointer that points to a valid object. Dereferencing a null pointer (`nullptr`) is undefined
> behavior and often crashes the program. Pointers are covered in more detail later in the tutorial.

### Scope Resolution Operator (`::`)

The scope resolution operator is used to access global variables, static members, and namespace members.

```c++
int value = 10; // Global variable

struct Limits {
    static constexpr int max_size = 100;
};

int main() {
    int value = 20; // Local variable
    std::cout << value << '\n';            // 20 (local)
    std::cout << ::value << '\n';          // 10 (global)
    std::cout << Limits::max_size << '\n'; // 100 (static member)
}
```

### Cast Operators

Cast operators convert a value from one type to another.

```c++
double pi = 3.14159;
int truncated1 = (int)pi;              // 3, C-style cast
int truncated2 = static_cast<int>(pi); // 3, C++-style cast (preferred)
```

C++ has four named casts: `static_cast`, `dynamic_cast`, `const_cast`, and `reinterpret_cast`. `static_cast` is the one
you'll use most. You may also see C-style casts like `(int)pi` in older code. Prefer the named casts because they make
the kind of conversion explicit.

## Operator Precedence and Associativity

When an expression has more than one operator, operator precedence dictates how expressions are grouped. For example,
`1 + 2 * 3` evaluates to `7` instead of `9` because `*` has higher precedence than `+` so the expression is evaluated as
`1 + (2 * 3)` instead of `(1 + 2) * 3`, just like in math. Same as math, parentheses let you choose a different
grouping:

```c++
int a = 2 + 3 * 4;   // 2 + (3 * 4) = 14
int b = (2 + 3) * 4; // 20
```

When operators have the same precedence, associativity decides the grouping. Left to right means the leftmost operator
is grouped first and right to left means the rightmost operator is grouped first.

Most operators group left to right. For example:

```c++
int c = 10 - 4 - 3;   // (10 - 4) - 3 = 3, not 10 - (4 - 3) = 9
int d = 100 / 10 / 2; // (100 / 10) / 2 = 5, not 100 / (10 / 2) = 20
```

Assignment operators, the ternary operator, and prefix unary operators group right to left. This is why chained
assignment works. `y = 5` is grouped first, and its result is then assigned to `x`:

```c++
int x;
int y;
x = y = 5; // x = (y = 5), both are now 5
```

The table below lists the C++ operators covered in this tutorial from highest precedence to lowest. You don't need to
memorize it since it is easily referenced by searching online or visiting
[cppreference](https://en.cppreference.com/cpp/language/operator_precedence). C++ operators mostly follow the same rules
math uses and you can always add parentheses when you aren't sure.

| Precedence | Operators                                                      | Associativity |
| ---------- | -------------------------------------------------------------- | ------------- |
| 1          | `::`                                                           | Left to right |
| 2          | `a++` `a--` `f()` `a[i]` `.` `->`                              | Left to right |
| 3          | `++a` `--a` `+a` `-a` `!` `~` `(type)` `*a` `&a` `sizeof`      | Right to left |
| 4          | `*` `/` `%`                                                    | Left to right |
| 5          | `+` `-`                                                        | Left to right |
| 6          | `<<` `>>`                                                      | Left to right |
| 7          | `<` `<=` `>` `>=`                                              | Left to right |
| 8          | `==` `!=`                                                      | Left to right |
| 9          | `&`                                                            | Left to right |
| 10         | `^`                                                            | Left to right |
| 11         | `\|`                                                           | Left to right |
| 12         | `&&`                                                           | Left to right |
| 13         | `\|\|`                                                         | Left to right |
| 14         | `? :` `=` `+=` `-=` `*=` `/=` `%=` `<<=` `>>=` `&=` `^=` `\|=` | Right to left |
| 15         | `,`                                                            | Left to right |

> [!WARNING]
>
> Precedence decides how an expression is grouped, not the order its parts run in. In `f() + g() * h()`, the
> multiplication is grouped first, but the three functions can be called in any order. This is called
> [order of evaluation](https://en.cppreference.com/cpp/language/eval_order).

### Common Pitfalls

A few precedence rules don't match what most people expect. Comparisons have higher precedence than bitwise operators
(`&`, `^`, and `|`) so a bitwise check needs parentheses:

```c++
if (flags & MASK == 0) {   // Means flags & (MASK == 0) // [!code error]
    // ...
}
if ((flags & MASK) == 0) { // [!code ++]
    // ...
}
```

Comparisons also can't be chained like in math. `1 < x < 3` first computes `1 < x`, which is `true` or `false`, and then
compares that against `3`. Since `true` converts to `1` and `false` converts to `0`, the result is always `true`:

```c++
if (1 < x < 3) {      // Always true // [!code error]
    // ...
}
if (1 < x && x < 3) { // [!code ++]
    // ...
}
```

Postfix operators have higher precedence than prefix ones, so `*ptr++` means `*(ptr++)`. It moves the pointer forward
instead of incrementing the value it points to. To fix this use `(*ptr)++` or `*ptr += 1` to increment the value.

Other pitfalls exist, but these are some of the most common. When in doubt, we recommend you use parentheses to make
expressions clear.

## Experimenting with Operators

As you continue learning C++, you'll discover that operators can be used in creative and powerful ways. Some of these
areas are operator overloading, combining operators, bitwise tricks, etc.

The best way to master operators is through practice. Try:

- Writing programs that use different combinations of operators
- Experimenting with operator precedence and associativity
- Implementing algorithms that leverage bitwise operations
- Creating your own classes with overloaded operators

We highly recommend writing code that is clear and readable to others (and your future self) and avoid clever tricks
that can make code harder to read.
