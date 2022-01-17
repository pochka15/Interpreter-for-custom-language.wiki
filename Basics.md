# Basic Types: Numbers, strings, operators

## Numbers

There are 2 built-in types representing numbers: **int**, **float**.

all the casts must be explicit:

<pre>
<b>let</b> money <b>int</b> = 10
<b>let</b> amount <b>float</b> = float(money)
</pre>

## Boolean

Boolean values are of type: **bool**. They can have either **true** or **false** values.

## Literal constants

Decimals: *123*\
Floating point numbers: *123.456*

## Operations

- It's supported the standard set of arithmetical operations over numbers (+ - * / %)
- Comparison end equality operators are
    - Equality checks: a == b and a != b
    - Comparison operators: a < b, a > b, a <= b, a >= b
- Built-in operations on booleans include
    - **or** keyword – lazy disjunction
    - **and** keyword – lazy conjunction
    - ! - negation

## Strings

The type of strings is **str**. Strings can be concatenated and used in the for loop to iterate through the characters.\
String literals are written in double quotes.

<pre>
<i># Simple string literal</i>
<b>let</b> helloWorld <b>str</b> = "Hello" + " world"

<i># Iteration over a string value</i>
<b>for</b> character <b>in</b> helloWorld { print(character)}
</pre>

## Control Flow: if, for, while

### If Expression

if is an expression, i.e. it returns a value. To return a value use **ret** keyword
<pre>
<i># Traditional usage</i>
<b>var</b> age int = 10
<b>if</b> nextYear { age = 11 }

<i># With <b>else</b></i>
<b>if</b> age < 10 {
    <b>ret</b> "Young"
} <b>else if</b> age > 10 and age < 18 {
    <b>ret</b> "Teenager"
} <b>else</b> {
    <b>ret</b> "Adult"
}

<i># As expression </i>
<b>let</b> isYoung bool = <b>if</b> age < 10 { <b>ret</b> true } <b>else</b> { <b>ret</b> false}
</pre>

### For loop

For loop iterates through lists.

<pre>
<i># same as for (int i = 1; i <= 10; i++) </i>
<b>for</b> value in range(1, 10) { print(value) }

<b>for</b> value in [1, 2, 3]  print(value) 
</pre>

### While Loop

Just a usual while loop:

<pre>
<b>var</b> x int = 5
<b>while</b> x > 0 {
    print(x)
    x -= 1
}
</pre>

### Break

It's possible to use <b>break</b> keyword to stop the inner loop.

<pre>
    <b>for</b> i <b>in</b> range(1, 10) {
        if i == 2 { <b>break</b> }
    }
</pre>

## Variables

It's possible to declare a variable using the **var** keyword. If you want to declare a constant (read-only variable)
use **let** keyword.

<pre>
<i># variable</i>
<b>var</b> name str = "Name"
name = "Edited name"

<i># constant</i>
<b>let</b> hello str = "Hello"
</pre>

## Lists

Lists are created by using the bracket notation e.x. [1, 2, 3]. Elements must have 1 common type like integers or
strings. It's not possible to have such a list: ["hello", 10].

Lists can be of type: IntList, StrList, FloatList, BoolList

There exist default method on lists:

<pre>
<i># Create a list</i>
<b>let</b> numbers IntList = [1, 2, 3]

<i># Get element by index</i>
<b>let</b> first_element int = numbers[0] <i># Indexation starts from 0</i>
<i># first_element = 1</i>

<i># Append element</i>
append(4, numbers)

<i># Remove element</i>
remove(4, numbers)

<b>let</b> last_element = numbers[numbers.size() - 1] <i># last_element = 4</i>
</pre>
