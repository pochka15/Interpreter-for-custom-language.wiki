# Functions

## Function declarations

Function declaration has the next syntax:

<pre>
<i>something in brackets [] mean optional</i>
functionName[&lt;Type parameters&gt;](argName1 Arg1Type, argName2 Arg2Type)
[visibility modifiers] returnType [abstract or overriden]:
    <b>return</b> something
</pre>

Example:

<pre>
sum(value1 int, value2 int) int:
    <b>return</b> value1 + value2
</pre>

Each parameter must be explicitly typed and parameters must be separated using commas.\
The return type can be omitted in case it's void or in case it can be derived from the return expression.

## Function call

When calling a function the arguments must be provided in the proper sequence as they were declared

<pre>
<i># Declare a formattedInformation function</i>
formattedInformation(name str, age int) str:
    <b>return</b> name + str(age)

<i># Make a function call and assign it to a value</i>
person str <b>val</b> = formattedInformation("Rob", 20)
</pre>

## Pass a function into another function

To declare *function* parameter use Func<Type1, Type2, Type3, ..., TypeN> object. The sequence of types means the type of the
 function parameters and the last type is the return type. In this case it's typeN.

<pre>
intToStr(value int) str:
    <b>return</b> "Hello, " + value

howAreYou(converter Func&lt;int, str&gt;) str:
    <b>return</b> converter(10) + ", howAreYou"
</pre>