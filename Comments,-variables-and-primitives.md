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

| Name    | Description                             | Size (bytes) | Minimum       | Maximum                        |
|---------|-----------------------------------------|--------------|---------------|--------------------------------|
| byte    | Stores a signed integer value           | 1            | -128          | 127                            |
| short   | Stores a signed integer value           | 2            | -32768        | 32767                          |
| int     | Stores a signed integer value           | 4            | -2^31         | 2^31-1                         |
| long    | Stores a signed integer value           | 8            | -2^63         | 2^63-1   
| ubyte   | Stores an unsigned integer value        | 1            | 0             | 2^8-1                         
| ushort  | Stores an unsigned integer value        | 2            | 0             | 2^16-1                         
| uint    | Stores an unsigned integer value        | 4            | 0             | 2^32-1                                               
| ulong   | Stores an unsigned integer value        | 8            | 0             | 2^64-1                         
| float   | Stores a signed floating point value    | 4            | +/- 1.4E^-45  | +/- 3.4028235E^38              |
| double  | Stores a signed floating point value    | 8            | +/- 4.9E^-324 | +/- 1.7976931348623157E^304    |
| char    | Stores a UTF-8 character                | 2            | u0000         | uFFFF                          |
| bool    | Stores a boolean value of true or false | 1            | 0 (false)     | 1 (true)                       |

# Tuples
You can also declare tuples in Ash using square brackets. Initialising a tuple type is done with a tuple expression.

    var person : [String, int] = ["Anthony", 16] // The tuple type is declared
    var person2 = ["Mark", 24] // The tuple type is inferred

The expressions in the tuple expression must be compatible with the tuple's types when you don't use type inference.

    var person3 : [String, int] = [47.5, true] // Illegal as the tuple expression contains the wrong types of expressions

The elements within a tuple can then be retrieved using the letters "a" to "z" (for however many elements there are).

    var personName = person.a // Gets the String element of the tuple
    var personAge = person.b // Gets the int element of the tuple

Tuples can also be named, which means that any tuple expression/s used then have to include the name of the tuple types.

    var person = [name : "Sam", age : 19] // Inferred as [name : String, age : 19]
    var personName = person.name
    var personAge = person.age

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
By default, all variable types are non-optional which means that they cannot be assigned to null (this helps with code safety and eliminates loads of null checks). To allow a variable to be assigned to null, suffix the normal type definition with a question mark (note that primitive types cannot be optional!), you also have to provide an assignment when declaring a variable of a non-optional type.

    var name : String = "Ash!"
    name = null // Illegal, since non-optional types can't be assigned to null!

    var name2 : String? = "Java?"
    name2 = null // Legal, since optional types can be assigned to null

## Constants
Ash also allows you to declare variables whose value can never be changed. You do this by replacing the "var" keyword with "const". Just like non-optional types, you have to provide an assignment when declaring a constant.

    // Speed of light in a vacuum in ms^-1
    const c = 299792458

## Properties
Properties are non-const fields that are bundled with a getter and/or setter. This emulates common behaviour where a private variable is declared along with a getter and setter method.

    public var greeting = "Anthony" -> {
        get -> "Hello " + self
        set -> !new.equals("") ? new : " unnamed person" // "greeting" can now never be ""
    }

Using the property is done just like normal variables.

    println(greeting) // Hello Anthony
    greeting = ""
    println(greeting) // Hello unnamed person
    greeting = "Anne"
    println(greeting) // Hello Anne

In the setter block, the property is assigned to whatever is returned. In the getter block, whatever is returned is returned to whatever accessed the property. The "self" keyword refers directly to the property's value and bypasses the getter and setter (to avoid infinite recursion), and the "new" variable refers to the new value in the setter block. The getter and setter blocks use the same syntax as function blocks, which means they can either use single-line expressions (as above) or blocks enclosed by braces.