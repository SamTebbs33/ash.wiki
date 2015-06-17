# Comments
Single-line comments are written using double slashes (`//`)

`// This is a comment!`

Multi-line comments are written using a slash and asterisks

    /*
    * This is a multi-line comment!
    * Yay!
    */

The asterisks on each new line are optional.

# Primitives
Ash provides a range of primitive types.

| Name    | Description                             | Size (bytes) | Minimum       | Maximum                     |
|---------|-----------------------------------------|--------------|---------------|-----------------------------|
| byte    | Stores a signed integer value           | 1            | -128          | 127                         |
| short   | Stores a signed integer value           | 2            | -32768        | 32767                       |
| int     | Stores a signed integer value           | 4            | -2^31         | 2^31-1                      |
| long    | Stores a signed integer value           | 8            | -2^63         | 2^63-1                      |
| uint    | Stores an unsigned integer value        | 4            | 0             | 2^32-1                      |
| ulong   | Stores an unsigned integer value        | 8            | 0             | 2^64-1                      |
| float   | Stores a signed floating point value    | 4            | +/- 1.4E^-45  | +/- 3.4028235E^38           |
| double  | Stores a signed floating point value    | 8            | +/- 4.9E^-324 | +/- 1.7976931348623157E^304 |
| char    | Stores a UTF-8 character                | 2            | u0000         | uFFFF                       |
| bool    | Stores a boolean value of true or false | 1            | 0 (false)     | 1 (true)                    |

# Tuples
You can also declare tuples in Ash using square brackets. Initialising a tuple type is done with a tuple expression.

    var person : [String, int] = ["Anthony", 16] // The tuple type is declared
    var person2 = ["Mark", "24"] // The tuple type is inferred

The expressions in the tuple expression must be compatible with the tuple's types when you don't use type inference.

    var person3 : [String, int] = [47.5, true] // Illegal as the tuple expression contains the wrong types of expressions

The elements within a tuple can then be retrieved using the letters "a" to "z" (for however many elements there are).

    var personName = person.a // Gets the String element of the tuple
    var personAge = person.b // Gets the int element of the tuple

# Variable declarations
Since ash uses type inference, variable types can be omitted (as long as an assignment is given).

    // int
    var a = 123
    // float64
    var pi = 3.1415
    // float
    var b = 1.234f
    // char
    var newline = '\n'
    // bool
    var ashIsCool = true
    // String
    var name = "Ash"

Any type (interface, enum, class, primitive) can be inferred.

The type can be defined by suffixing the variable identifier with a colon and type. An assignment doesn't need to be provided when an optional type is defined.

    var name : String?

## Optional types
By default, all variable types are non-optional which means that they cannot be assigned to null (this helps with code safety and eliminates loads of null checks). To allow a variable to be assigned to null, suffix the normal type definition with a question mark (note that primitive types cannot be optional!), you also have to provide an assignment when declaring a variable of an optional type.

    var name : String = "Ash!"
    name = null // Illegal, since non-optional types can't be assigned to null!

    var name2 : String? = "Java?"
    name2 = null // Legal, since optional types can be assigned to null

## Constants
Ash also allows you to declare variables whose value can never be changed. You do this by replacing the "var" keyword with "const". Just like non-optional types, you have to provide an assignment when declaring a constant.

    // Speed of light in a vacuum in ms^-1
    const c = 299792458