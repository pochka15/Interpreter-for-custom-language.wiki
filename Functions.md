# Functions

## Function declarations

Function declaration has the next syntax (something in brackets [] mean optional):

<pre>
"/f" NAME function_parameters "(" comma_separated_parameters ")" "{" statements_block "}"
</pre>

Example:

<pre>
    /f foo int (a int, b int) {
        <b>ret</b> a + b
    }
</pre>

Each parameter must be explicitly typed and parameters must be separated using commas.\
The return type can be omitted in case it's a void or in case it can be derived from the return expression.

## Function call

When calling a function the arguments must be provided in the proper sequence as they were declared

todo: check
<pre>
/f make_pretty (name str, age int) {
    ret name + str(age)
}

<i># function call</i>
make_pretty("Bob", 10)
</pre>