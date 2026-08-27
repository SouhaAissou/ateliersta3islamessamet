
An **expression** is a special kind of statement that evaluates to a value. Every expression consists of   
- **Operands:** Represents the data.
- **Operator:** which performs certain operations on operands.
Consider the following expression - **2 / 3**, in the expression, 2 and 3 are operands and the symbol **/** is the operator. 
---
**JavaScript supports the following types of operators:**   
 - [[#Arithmetic Operators]]
 - [[#Relational Operators]]
 - [[#Logical Operators]]
 - [[#Bitwise Operators]]
 - [[#Assignment Operators]]
 - [[#Type Operators]]
 - [[#Miscellaneous Operators]]
---
## Arithmetic Operators:
As we know these are the basic mathematical operators available in JavaScript ES6. 

| Operator          | Function                                     |
| ----------------- | -------------------------------------------- |
| Addition(+)       | Returns sum of the operands.                 |
| Subtraction(-)    | Returns the difference of the values.        |
| Multiplication(*) | Returns the product of the values.           |
| Division(/)       | Performs division and returns the quotient.  |
| Modulus(%)        | Performs division and returns the remainder. |
| Increment(++)     | Increases the value of the variable by one.  |
| Decrement(--)     | Decreases the value of the variable by one.  |
## Relational Operators: 
An operator that compares two values. Relational operators are sometimes called comparison operators.  

|Operator|Function|
|---|---|
|>|Returns true if the left operand is greater than right else, false.|
|<|Returns true if the left operand is lesser than right else, false.|
|>=|Returns true if the left operand is greater than or equal to right else, false.|
|<=|Returns true if the left operand is lesser than or equal to right else, false.|
|==|Returns true if both the operands are same else, false./td>|
|==|Returns true if both the operands are the same else, false.|
|!=|Returns true if both the operands are not same else, false.|
## Logical Operators: 
Logical operators are used to combine two or more relational statements.  

|Operator|Function|
|---|---|
|And(&&)|Return true if all the relational statements combined with && are true, else false.|
|Or(\|)|Return true if at least one of the relational statements combined with \| is true, else false.<|
|Not(!)|Returns the inverse of the relational statement’s result.|
## Bitwise Operators: 
A bitwise operator is an operator used to perform bitwise operations on bit patterns or binary numerals that involve the manipulation of individual bits.   

| Operator       | Function                                                                                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Bitwise AND(&) | Compares each bit of the first operand to the corresponding bit of the second operand. If both bits are 0, the corresponding result bit is set to 0, else 1. |
| Bitwise OR(\|) | Compares each bit of the first operand to the corresponding bit of the second operand. If both bits are 1, the corresponding result bit is set to 1, else 0. |
| Bitwise XOR(^) | Inverts the bits of its corresponding operand                                                                                                                |
## Assignment Operators:
An assignment operator is the operator used to assign a new value to the variable, property, event or indexer element.  

| Operator                    | Function                                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------------------- |
| Simple Assignment(=)        | Assigns the value of the right operand to left operand.                                           |
| Add and Assignment(+=)      | It adds the right operand to the left operand and assigns the result to the left operand.         |
| Subtract and Assignment(-=) | It subtracts the right operand from the left operand and assigns the result to the left operand.  |
| Multiply and Assignment(*=) | It multiplies the right operand with the left operand and assigns the result to the left operand. |
| Divide and Assignment(/=)   | It divides the left operand with the right operand and assigns the result to the left operand.    |
## Type Operators: 
It is a unary operator. This operator returns the data type of the operand.   
**Syntax:**   
```JS
typeof(operand)
```

## Miscellaneous Operators:
These are the operators that, does different operators when used at different types of occasions.  

|Operator|Function|
|---|---|
|Negation operator (-)|Changes the sign of a value.|
|Concatenation operator (+)|+, when applied to strings it appends them.|
|Conditional Operator (?)|It can use as a ternary operator.|

**Example:**   
 ```JS
<script>
    var a = "GeeksforGeeks=>";
    var b = "A Computer science portal.";
    var c = true;
    var d = 9;

    // Concatenation
    document.write("a+b : " + a + b + "<br>");
    // result: a+b : GeeksforGeeks=>A Computer science portal.

    // Ternary Operator
    var c = 2 > 3 ? "yes is 2>3" : "No, It is not."
    document.write("2>3 :" + c + "<br>")
    // result : 2>3 :No, It is not.

    // Negation
    d = -d;
    document.write("d = -d : " + d + "<br>")
    // result: d = -d : -9
</script>
 ```


source: https://www.geeksforgeeks.org/javascript/es6-operators/