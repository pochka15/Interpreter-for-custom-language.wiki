# Basic Types: Numbers, strings, operators

## Numbers

There are 2 built-in types representing numbers: **int**, **float**.

int can be implicitly casted to float:

<pre>
<b>c</b> money <b>int</b> = 10
<b>c</b> amount <b>float</b> = money

<i># Iteration over a string value</i>
<b>for</b> character <b>in</b> helloWorld { print(character)}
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
    - || – lazy disjunction
    - && – lazy conjunction
    - ! - negation

## Strings

The type of strings is **str**. Strings can be concatenated and used in the for loop to iterate through the characters.\
String literals are written in double quotes.

<pre>
<i># Simple string literal</i>
c helloWorld <b>str</b> = "Hello" + " world"

<i># Iteration over a string value</i>
for character <b>in</b> helloWorld { print(character)}
</pre>

## Control Flow: if, for, while

### If Expression

if is an expression, i.e. it returns a value. The last expression is the value of the if expression.
<pre>
<i># Traditional usage</i>
<b>v</b> age int = 10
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
<b>c</b> isYoung bool = <b>if</b> age < 10 {true} <b>else</b> {false}
</pre>

### For loop

For loop iterates through lists.

<pre>
<i># same as for (int i = 1; i <= 10; i++) </i>
<b>for</b> value in range(1, 10): print(value)

<b>for</b> value in [1, 2, 3]: print(value)
</pre>

### While Loop

Just a usual while loop:

<pre>
<b>v</b> x int = 5
<b>while</b> x > 0 {
    print(x)
    x -= 1
}
</pre>

### Break

It's possible to use <b>break</b> keyword to stop the inner loop.\

<pre>
    <b>for</b> i <b>in</b> range(1, 10) {
        if i == 2 { <b>break</b> }
    }
</pre>

## Variables

It's possible to declare a variable using the **v** keyword. If you want to declare a constant (read-only variable)
use **c** keyword.

<pre>
<i># variable</i>
<b>v</b> name str = "Name"
name = "Edited name"

<i># constant</i>
<b>c</b> hello str = "Hello"
</pre>

## Lists

Lists are created by using the bracket notation e.x. [1, 2, 3]. Elements must have 1 common type like integers or
strings. It's not possible to have such a list: ["hello", 10].

Lists have default methods and can return element at index:

<pre>
<i># Create a list</i>
<b>c</b> numbers List = [1, 2, 3]

<i># Get element by index</i>
<b>c</b> first_element int = numbers[0] <i># Indexation starts from 0</i>
<i># first_element = 1</i>

<i># Add element to the end</i>
numbers.add(4)

<b>c</b> last_element = numbers[numbers.size() - 1] <i># last_element = 4</i>
</pre>
