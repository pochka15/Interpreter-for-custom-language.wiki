# Functions

## Function declarations

Function declaration has the next syntax (something in brackets [] means optional):

<pre>
NAME function_parameters "(" comma_separated_parameters ")" "{" statements_block "}"
</pre>

Example:

<pre>
    foo int (a int, b int) {
        <b>ret</b> a + b
    }
</pre>

Each parameter must be explicitly typed and parameters must be separated using commas.\
The return type can be omitted in case it's a void or in case it can be derived from the return expression.

## Function call

When calling a function the arguments must be provided in the proper sequence as they were declared

<pre>
make_pretty (name str, age int) {
    <b>ret</b> name + str(age)
}

<i># function call</i>
make_pretty("Bob", 10)
</pre>

## Function parameters

Arguments are passed by reference except string, int, bool, float, they are passed by values.

<pre>
<i># Function declaration</i>
insert(elements List, el int) {
    return list.add(el)
}

<i># Pass by reference</i>
<b>c</b> elements = [1, 2, 3]
insert(elements, 4)
<i># elements = [1, 2, 3, 4]</i>
</pre>

Each parameter is constant by default.

<pre>
<i># Function declaration</i>
foo (param int) {
    param = 10 <i># BAD, won't work</i>
}
</pre>

## Default functions

- _print(element: AnyType) -> void_ - it prints an element with a newline
