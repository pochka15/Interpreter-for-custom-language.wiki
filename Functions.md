# Functions

## Function declarations

Function declaration has the next syntax:

<pre>
functionName returnType argName1 Arg1Type, argName2 Arg2Type:
    <b>return</b> something
</pre>

Example:

<pre>
sum int value1 int, value2 int:
    <b>return</b> value1 + value2
</pre>

Each parameter must be explicitly typed and parameters must be separated using commas.\
The return type can be omitted in case it's void.

## Function call

When calling a function the arguments must be provided in the proper sequence as they were declared

<pre>
<i># Declare a formattedInformation function</i>
formattedInformation str name str, age int:
    <b>return</b> name + (str age)

<i># Make a function call and assign it to a value</i>
person str val = formattedInformation "Rob", 20
</pre>
