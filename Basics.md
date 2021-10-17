# Basic Types: Numbers, strings, operators

## Numbers

There are 3 built-in types representing numbers:

| Type  | Size (bits) |
|-------|-------------|
| int   | 32          |
| long  | 64          |
| float | 64          |

## Boolean

Boolean values are of type: **bool**. They can have either **true** or **false** values.

## Literal constants

Decimals: *123*\
Floating point numbers: *123.456*

## Operations

- It's supported the standard set of arithmetical operations over numbers (+ - * // %)
- Yeah, division symbol is: // because we use slash for the slashed keywords
- Comparison end equality operators are
    - Equality checks: a == b and a != b
    - Comparison operators: a < b, a > b, a <= b, a >= b
- Built-in operations on booleans include
    - || – lazy disjunction
    - && – lazy conjunction
    - ! - negation

## Strings

The type of strings is **str**. Strings can be concatenated and iterated.\
String literals are written in double quotes.

<pre>
<i># Simple string literal</i>
/c helloWorld str = "Hello" + " world"

<i># Iteration over a string value</i>
/f character <b>in</b> helloWorld { print(character)}
</pre>

## Control Flow: if, for, while

### If Expression

if is an expression, i.e. it returns a value. The last expression is the value of the if expression.
<pre>
<i># Traditional usage</i>
/v age int = 10
<b>if</b> nextYear {age = 11}

<i># With <b>else</b></i>
<b>if</b> age < 10 {
    "Young"
} <b>else if</b> age > 10 && age < 18 {
    "Teenager"
} <b>else</b> {
    "Adult"
}

<i># As expression </i>
/c isYoung bool = <b>if</b> age < 10 {true} <b>else</b> {false}
</pre>

### For loop

For loop iterates through anything that provides an iterator.\
Iterator must have:

- function *iterator()*, whose return type can be any type like e.x. int
    - has a member function *next()*, and
    - has a member function *hasNext()* that returns bool.

<pre>
<i># same as for (int i = 1; i <= 10; i++) </i>
<b>for</b> value in range(1, 10): print(value)
</pre>

### While Loop

Just a usual while loop:

<pre>
/v x int = 5
<b>while</b> x > 0 {
    print(x)
    x -= 1
}
</pre>

### Break

It's possible to use <b>break</b> keyword to stop the inner loop.\
To stop some outer loop <b>labels</b> are used. Any loop (for or while) may be marked with a label.
Labels have the form of an identifier followed by the @ sign, for example: abc@, fooBar@ are valid labels.
To label an expression, we just put a label in front of it:

<pre>
outer@ <b>for</b> i <b>in</b> range(1, 10) {
    inner@ <b>for</b> j <b>in</b> range(1, 5) {
        if i == 5 { <b>break</b>@ outer }
        print(i, j)
    }
}
</pre>

### Continue

To continue the loop use the keyword **continue**. Continue also works with labels.

<pre>
outer@
<b>for</b> index <b>in</b> range(1, 10) {
    <b>if</b> index == 5 { <b>continue</b>@ outer }
    print(index)
}</pre>

## Variables

It's possible to declare a variable using the slashed **/v** keyword. If you want to declare a constant (read-only variable) use **/c**
keyword.

<pre>
<i># variable</i>
/v name str = "Name"
name = "Edited name"

<i># constant</i>
/c hello str = "Hello"
</pre>

## Lists

All the lists are of type List<SomeType>.

To create a list use the notation from python:

<pre>
/c names List = ["Rob", "Bob", "Ann"]
</pre>