# Functions

## Function declarations

Function declaration has the next syntax (something in brackets [] means optional):

<pre>
function_declaration: NAME "(" function_parameters? ")" function_return_type "{" statements_block "}"
</pre>

Example:

<pre>
    foo (a int, b int) int {
        <b>ret</b> a + b
    }
</pre>

Each parameter must be explicitly typed and parameters must be separated using commas.

## Function call

When calling a function the arguments must be provided in the proper sequence as they were declared

<pre>
make_pretty (name str, age int) str {
    <b>ret</b> name + str(age)
}

<i># function call</i>
make_pretty("Bob", 10)
</pre>

## Function parameters

Arguments are passed by reference except string, int, bool, float, they are passed by values.

<pre>
<i># Function declaration</i>
insert(from IntList, to IntList) IntList {
    for x in from {
        append(x, to)
    }
    ret to
}

<i># Pass by reference</i>
let elements IntList = insert([4, 5, 6], [1, 2, 3])
<i># elements = [1, 2, 3, 4, 5, 6]</i>
</pre>

Each parameter is constant by default.

<pre>
<i># Function declaration</i>
foo (param int) {
    param = 10 <i># BAD, cannot reassign</i>
}
</pre>

## Default functions

- _print(element: AnyType) -> None_ - it prints an element with a newline
- _append(element: AnyType, elements: AnyList) -> AnyList_ - add item to list
- _remove(element: AnyType, elements: AnyList) -> AnyList_ - remove item from list
- _len(elements: AnyList) -> AnyList_ - length of a list
- _range(from: int, to: int) -> Iterable_ - range from:to exclusive 
