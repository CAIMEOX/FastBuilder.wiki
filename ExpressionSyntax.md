# Expression Syntax

The Fast Builder expression parser is supposed to work like JavaScript and related languages.

## Operators

The expression parser uses [JavaScript’s precedence rules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence).

### Binary infix

These operators are put between their two operands.

#### Arithmetic

|  Op  | Name           |
| :--: | -------------- |
|  +   | Addition       |
|  -   | Subtraction    |
|  *   | Multiplication |
|  /   | Division       |
|  %   | Modulo         |
|  ^   | Power          |

#### Bitwise

These operators interpret their operands as 32 bit integers and operate on their bits.

| Op   | Name        |
| ---- | ----------- |
| <<   | Left-Shift  |
| >>   | Right-Shift |

#### Logical

These operators interpret everything greater than zero as true and everything else as false.
They return 1 for true and 0 for false.

| Op   | Name        |
| ---- | ----------- |
| &&   | Logical and |
| \|\| | Logical or  |

#### Comparison

These operators compare their operands and return 1 for true and 0 for false.

| Op   | Name             |
| ---- | ---------------- |
| <    | less than        |
| >    | greater than     |
| <=   | less or equal    |
| >=   | greater or equal |
| ==   | equal            |
| !=   | not equal        |

#### Assignment

These operators require a variable on the left side.
Using the simple assignment operator (``=``) to assign to a non-existant variable creates a temporary variable.

| Op   | Name                      |
| ---- | ------------------------- |
| =    | simple assignment         |
| +=   | addition+assignment       |
| -=   | subtraction+assignment    |
| *=   | multiplication+assignment |
| /=   | division+assignment       |
| %=   | modulo+assignment         |
| ^=   | power+assignment          |

### Prefix

These operators precede the expression they apply to.

#### Prefix Operators

| Op   | Explain                                           |
| ---- | ------------------------------------------------- |
| -x   | (negation)                                        |
| ~x   | Bitwise complement (see bitwise binary operators) |
| !x   | Logical complement (see logical binary operators) |
| ++x  | Pre-increment                                     |
| --x  | Pre-decrement                                     |

### Postfix

These operators succeed the expression they apply to.

| Op   | Explain        |
| ---- | -------------- |
| x++  | Post-increment |
| x--  | Post-decrement |

### Ternary infix

The ternary operator is used to represent a conditional expression in a
compact way:

```js
<condition> ? <true-branch> : <false-branch>
```

It works exactly like the if/else statement, except that the branches can only be single expressions.

### Functions

#### Math Functions

The expression parser provides the following functions from the JavaScript Math library:

| Name  |                           Explain                            |
| ----- | :----------------------------------------------------------: |
| abs   |           Returns the absolute value of a number.            |
| acos  | Returns the arc cosine of a value; the returned angle is in the range 0.0 through pi. |
| asin  | Returns the arc sine of a value; the returned angle is in the range -pi/2 through pi/2. |
| atan2 | Returns the angle theta from the conversion of rectangular coordinates (x |
| atan  | Returns the arc tangent of a value; the returned angle is in the range -pi/2 through pi/2. |
| cbrt  |              Returns the cube root of a value.               |
| ceil  | Returns the smallest (closest to negative infinity) value that is greater than or equal to the argument and is equal to a mathematical integer. |
| cos   |        Returns the trigonometric cosine of an angle.         |
| cosh  |          Returns the hyperbolic cosine of a value.           |
| exp   |   Returns Euler's number e raised to the power of a value.   |
| floor | Returns the largest (closest to positive infinity) value that is less than or equal to the argument and is equal to a mathematical integer. |
| ln    |      Returns the natural logarithm (base e) of a value.      |
| log   |      Returns the natural logarithm (base e) of a value.      |
| log10 |      Returns the base 10 logarithm (base e) of a value.      |
| max   | Returns the greatest of the values. (supports 2 and 3 arguments) |
| min   | Returns the smallest of the values. (supports 2 and 3 arguments) |
| rint  | Returns the number that is closest in value to the argument and is equal to a mathematical integer. |
| round |          Returns the closest number to the argument          |
| sin   |         Returns the trigonometric sine of an angle.          |
| sinh  |           Returns the hyperbolic sine of a value.            |
| sqrt  | Returns the correctly rounded positive square root of a value. |
| tan   |        Returns the trigonometric tangent of an angle.        |
| tanh  |          Returns the hyperbolic tangent of a value.          |

#### Additional Functions

Additionally, it provides the following functions:

| Name                |                           Explain                            |
| ------------------- | :----------------------------------------------------------: |
| rotate(x, y, angle) | Rotates the given coordinate pair by the given angle, in radians. |
| swap(x, y)          |         Swaps the contents of the 2 given variables          |

### Constants

The following constants are always available, and cannot be assigned.

| Name  | Explain                                                      |
| :---: | ------------------------------------------------------------ |
|   e   | 2.718281828459045,The base of the natural logarithm.         |
|  pi   | 3.14159265358979323846,The ratio between circumference and diameter of a circle. |
| true  | 1,for boolean operations.                                    |
| false | 0,for boolean operations.                                    |

### Block Statements

Block statements are groups of statements enclosed in braces:

```js
    { x=5; y=6; }
```

### Control Structures

#### if/else

```js
if (<condition>) <true-branch>
if (<condition>) <true-branch> else <false-branch>
```

- condition : is evaluated to decide which branch to execute.
- Everything greater than zero is interpreted as true and everything else as false.
- true-branch and false-branch : can either be single statements delimited with a semicolon or block statements.

> Note: An else keyword is always associated with the last if.
> This allows else if constructs like these:
>
> ```js
> if (<condition 1>) <true-code 1> else if (<condition 2>) <true-code 2> else <false-code>
> ```

### Loops

#### while

```js
 while (<condition>) <body>
 do <body> while (<condition>);
```

- condition : is evaluated to decide whether to continue looping.
- body : an either be a single statement delimited with a semicolon or a block statement.
- do-while checks the condition after executing the body.

#### JavaScript-style for

```js
for (<init>; <condition>; <increment>) <body>
```

- init, condition and increment are single expressions.
- body can either be a single statement delimited with a semicolon or a block statement.