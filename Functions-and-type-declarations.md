# Type declarations
In Ash, you can declare enums, interfaces and classes. All of which can be prefixed with several modifiers.

## Classes
Classes are defined with an identifier and a block.

    public class MyClass {
        ...
    }

You can also make the class extend other classes and implement interfaces.

    public class MyClass : OtherClass, SomeInterface ... {
        ...
    }

Note that a class can only extend on other class, but can implement from up to 255 interfaces.
A class block can contain variable declarations and function declarations.

### Data classes
Data classes are classes that only define states (fields), rather than states and their associated behaviour (functions).

    class Person(name : String, age : int) // Braces are ommitted
    
    var me = Person("Sam", 19)
    var myAge = me.age

## Enum declarations
Enums are declared in the same way as classes, but cannot extend other enums, classes or interfaces. In addition, enums must contain at least one instance, which can then be followed by variable declarations and functions, like in a class.

## Interface declarations
Interfaces are declared in the same way as classes, but can only extend other interfaces.

## Default constructors
You may provide a default constructor to enums, interfaces and classes.

    public class Person(name : String, age : int) {
        ...
    }

The above code performs the exact same as the below code.

    public class Person {

        public var name : String
        public var age : int

        public Person(name : String, age : int){
            this.name = name;
            this.age = age;
        }

        ...

    }

The default constructor even declares and assigns the variables for you!

# Function declarations
Functions (a.k.a methods) are declared like the following,

    func add(a : int, b : int) : int {
        ...
    }

If the return type is omitted, the return type is inferred to be "void".

    func foo(a : int, b : int) {
        ...
    }

You can also specify exception(s) that the function may throw by prefixing them with an arrow.

    func foo(a : int, b : int) => NoSuchFooException {
        ...
    }

In every case, a return type and throws type is optional.

## Single-line functions
Ash also provides a quick way of declaring functions with a single line, where the expression after the lamda arrow is returned.

    func add(a : int, b : int) : int -> a + b

Which is identical to

    func add(a : int, b : int) : int {
        return a + b
    }

You can also use type inference to infer the function's return type.

    func add(a : int, b : int) -> a + b

You may have noticed that a colon is the universal way of specifying that x is of type y, in the form `x : y`. When declaring variables, this means that x's type is defined as y, in function declarations this means that the function's return type is y and in type declarations this means that the type x inherits from y.

## Mutator functions
Mutator functions are functions that implicitly return the object from which they were called. They are declared using the "mut" keyword and a return type is omitted.

    mut foo() {
      ...
    } 

An example use area would be in chaining method calls:

    class ListHolder {
       var list = LinkedList<String>()
       mut add(val : String) { // The return type is assumed to be ListHolder
         list.add(val)
       } // This object is implicitly returned at the end of the function
    }

    class Test {
       var holder = ListHolder()
       func test() {
          holder.add("Hello ").add("there") // The mutator function returns the object so function calls can be chained
       }
    }

The above `add()` function would be equivalent to the following code:

    func add(val : String) : ListHolder {
        list.add(val)
        return this
    }

## Default overriding of Object.toString()
In each type, a default overridden version of Object.toString() is provided which returns the names and values of each public field within a type.

    public class Person(name : String, age : int)

    var me = Person("Sam", 19)
    println(me) // Person [name = Sam, age = 19]