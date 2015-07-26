There are multitudes of different expressions in Ash.

# Numbers

## Integers
32-bit integers can be in hexadecimal, binary, octal or normal decimal integers. These are inferred as the `int` primitive.
```
0xAB // Hexadecimal
0o12 // Octal
0b1101 // Binary
123 // Decimal
```

There is also 64-bit integers that take the form of decimal integers suffixed by an `L` or `l` character. This is inferred as the `long` type

```
123L
123l
```

## Floating-point numbers
The two types of floating-point numbers in Ash are the `float` and `double`.

Floats take the form of decimal integers (with an optional decimal point) with the `f` suffix.

```
123f
123.0f
```

Doubles take the form of decimal numbers with an optional `d` suffix, or decimal integers with a required `d` suffix.

```
123d
123.0
123.0d
```

# Null, variables and function calls
The `null` keyword can be used as an expression, and infers the `Object?` type.
Variables and function calls can also be used as expressions.

# "this" and "self"
The `this` keyword refers to the current type and can only be used in a non-static context within type declarations.
The `self` keyword refers to the current property and can only be used within a property's get or set block. It bypasses the variable's set and get block to prevent potential infinite recursion.

# Unary operator expressions
Any expression (except for `this`) can be prefixed or suffixed (not in the case of the `!` operator) with a unary operator (`++`, `--`, `!`). Note that only the numeric primitives (and `bool` for the `!` operator) have built-in overloads for these operators, and reference types must overload these manually.

# Binary operator expressions
Any expression can be on either side of a binary operator, but only the primitives have built-in overloads for these operators, and reference types must overload these manually.

# List and HashMap literals
Lists can be instantiated through a list literal. These take the form of a `{` character, a list of one or more expressions separated by commas and then a `}` character. This literal is inferred as a `LinkedList<T>` where `T` is the most precedent type of the literal's expressions.

```
var list = {"Hello", "there", "friend!"} // Inferred as LinkedList<String>
```

HashMaps can be instantiated through a `HashMap` literal. These take the form of a `{` character, a list of one or more key-value pairs separated by commas and then a `}` character. A key-value pair consists of an expression (denoting the key), a colon (`:`) and then an additional expression (denoting the value mapped to the key). This literal is inferred as a `HashMap<K, V>` where `K` is the most precedent type of the literal's keys and `V` is the most precedent type of the literal's values.

```
var map = {"key1" : 10, "key2" : 20, "key3" : 54} // Inferred as HashMap<String, Integer>
```

# Array literals
Arrays can be instantiated through array literals, which take the form of a `[` character, a list of expressions separated by commas and then a `]` character. The literal is inferred as a `T[]`, where `T` is the most precedent type of the literal's expressions.

```
var array = [true, false, true, true] // Inferred as boolean[]
```

# List and array size initialisation
Lists and arrays can be instantiated without providing initial values.

Lists are initialised with the `new` keyword, followed by a `{` character and a type. A size can then be provided after a comma, which is then used as the list's initial size. The expression is then finished with a `}` character. If a size is provided, the expression is inferred as `ArrayList<T>`, otherwise is it is inferred as `LinkedList<T>`. `T` is the type provided in the expression.

```
var linkedList = new {String} // LinkedList<String>
var arrayList = new {String, 10} // ArrayList<String> with an initial size of 10
```

Arrays are initialised with the `new` keyword, followed by a `[`character and a type. 1 or more expressions are then provided (separated by commas) which specify the length of each desired dimension of the array. The expression is terminated by a `}` character.

```
var 1DArray = new [String, 10] // String[10]
var 2DArray = new [String, 10, 10] // String[10][10]
```

# Tuples
Tuples are instantiated with tuple literals, which consist of a `(` character, followed by 2 or more expressions separated by commas and then a `)` character. The type inferred by the literal depends on the type of the expressions used. Tuple literals do not allow just one expression in order to not clash with bracketed expressions (tuples with just one element are totally pointless anyway).

```
var tuple1 = ("London", 8630000) // (String, int)
var tuple2 = ("London", 8630000, "United Kingdom") // (String, int, String)
```

# Strings
Strings are in the form of a `"` character, 0 or more unicode characters (including escape characters) and a final `"` character. They are inferred as the `String` type.

# Characters and bools
Character literals are in the form of a `'` character, followed by any unicode character and then a final `'` character. A bool literal can either be `true` or `false`.

# Ranges
A range is instantiated through range expression, which consists of an expression (`a`), followed by an ellipsis (`..`) and then followed by another expression (`b`). They are inferred as `Range<T>(a, b)` where `T` is the type of the expressions given.

```
var range = 0..9 // Range<Integer> with start value 0 and end value 9
```

# Casting and "instance of" expressions
A cast expression is in the form of an expression, the keyword `as` and then a type (class, enum, interface et.c).
An "instance of" expression is in the form of an expression, the keyword `is` and then a type (class, enum, interface et.c). Cast expressions are inferred as the type given after the keyword and "instance of" expressions are inferred as the `bool` type.

```
var strIsObj = "some string" is Object // bool
var strAsObj = "some string" as Object // Object
```

# Ternary (conditional) expressions
Ternary expressions (a.k.a conditional expressions) come in the form of an expression (must be of type `bool`), a `?` character, another expression, the `:` character and then another expression. The expression is inferred to the precedent type of the last two expressions given.

```
var myName = useSurname ? "Twain" : "Mark" // String
```

# Not-null (elvis) expressions
Not-null expressions (a.k.a elvis expressions) come in the form of an expression (must be of an optional type), the `?` and `:` characters and then another expression (cannot be of an optional type). The expression is inferred to be the precedent type (non-optional) of the two expressions.

```
var nullObj = null
var notNullObj = nullObj ?: Object() // Object
```

# Bracketed expressions
Any expression can be surrounded by a parenthesis