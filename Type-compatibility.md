These are the rules that govern compatibility between types and expressions, and therefore govern the rules of assignments from one type to another.

Consider the declaration and assignment <code>var obj : Type = expr</code>

<code>obj</code> can be assigned to <expr> if one of the following is true:

* The types of <code>obj</code> and <code>expr</code> are exactly the same.
* The number of array dimensions of both types are exactly the same, and all of the below are true
    * Either both or neither of the types are optional, or the type of <code>obj</code> is optional.
    * Both types are numeric primitives
    * The type of <code>expr</code> is a sub-type of the type of <code>obj</code>, or the names of the types are equal
    * If one is a tuple, the other must also be a tuple, and then the elements of <code>obj</code> tuple must be assignable to the elements of the <code>expr</code> tuple.

These rules also govern compatibility between function return types and returned expressions.