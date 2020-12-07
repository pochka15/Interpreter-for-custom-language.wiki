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
Longs are tagged by a capital L: *123L*\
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

It's possible to make operators overloading for classes (Read the wiki about classes).

## Strings

The type of strings is **str**. Strings can be concatenated and iterated.\
String literals are writen in double quotes.

<pre>
<i># Simple string literal</i>
helloWorld str <b>val</b> = "Hello" + " world"

<i># Iteration over a string value</i>
for character <b>in</b> helloWorld { print(character)}
</pre>

## Control Flow: if, for, while

### If Expression

if is an expression, i.e. it returns a value. The last expression is the value of the if expression.

<pre>
<i># Traditional usage</i>
age int <b>var</b> = 10
if nextYear {age = 11}

<i># With <b>else</b></i>
if age < 10 {
    "Young"
}
<b>else</b> if age > 10 && age < 18 {
    "Teenager"
}
<b>else</b> {
    "Adult"
}

<i># As expression </i>
isYoung bool <b>val</b> = if age < 10 {true} <b>else</b> {false}
</pre>

### For loop

For loop iterates through anything that provides an iterator.\
Iterator must have:

- function *iterator()*, whose return type is Iterator<YourClass>
    - has a member function *next()*, and
    - has a member function *hasNext()* that returns bool.

After the **for** keyword you can declare all the variables that will correspond to the iterated values. E.x. When you iterate through some objects that overload the [] operator then you can declare 2 variables that will correspond to the value[0] and value[1]

<pre>
<i># Here values of the enumerate function will be of type List, containing 2 elements</i>
<b>for</b> index, value in enumerate(range(1, 10)): print(index, value)
</pre>

### While Loop

Just a usual while loop:

<pre>
x int val = 5
<b>while</b> x > 0:
    print(x)
    x -= 1
</pre>

### Break

It's possible to use <b>break</b> keyword to stop the inner loop.\
To stop some outer loop <b>labels</b> are used. Any loop (for or while) may be marked with a label.
Labels have the form of an identifier followed by the @ sign, for example: abc@, fooBar@ are valid labels.
To label an expression, we just put a label in front of it:

<pre>
<i>outer@</i> for i in range(1, 10):
    <i>inner@</i> for j in range(1, 5):
        if i == 5: break <i>outer@</i>
        print(i, j)
</pre>

### Continue

To continue the loop use the keyword **continue**. Continue also works with labels.

<pre>
<i>@outer</i> <b>for</b> index in range(1, 10):
    <b>if</b> index == 5: <b>continue</b> <i>outer@</i>
    print(index)
</pre>

## Variables

It's possible to declare a variable using the **var** keyword. If you want to declare a read-only variable use **val**
 keyword. By default a variable is declared as read-only.

<pre>
<i># <b>var</b></i>
name str <b>var</b> = "Name"
name = "Edited name"

<i># <b>val</b></i>
hello str <b>val</b> = "Hello"
<i># Without explicit <b>val</b></i>
hello2 str = "Hello"
</pre>

Variables have to be assigned in place or in constructor:

# good
name str var = ""

name str var
age int val
name = "Hello" # Bad!

## Lists

All the lists are of type List<SomeType>.

To create a list use the notation from python:

<pre>
names List<str> <b>val</b> = ["Rob", "Bob", "Ann"] 

<i># It's the same as</i>
names List<str> <b>val</b> = new(["Rob", "Bob", "Ann"])
</pre>