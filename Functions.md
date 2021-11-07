Function declarations
Function declaration has the next syntax (something in brackets [] means optional):

NAME function_parameters "(" comma_separated_parameters ")" "{" statements_block "}"
Example:

    foo int (a int, b int) {
        ret a + b
    }
Each parameter must be explicitly typed and parameters must be separated using commas.
The return type can be omitted in case it's a void or in case it can be derived from the return expression.

Function call
When calling a function the arguments must be provided in the proper sequence as they were declared

make_pretty (name str, age int) {
    ret name + str(age)
}

# function call
make_pretty("Bob", 10)
Function parameters
Arguments are passed by reference except string, int, bool, float, they are passed by values.

# Function declaration
insert(elements List, el int) {
    return list.add(el)
}

# Pass by reference
c elements = [1, 2, 3]
insert(elements, 4)
# elements = [1, 2, 3, 4]
Each parameter is constant by default.

# Function declaration
foo (param int) {
    param = 10 # BAD, won't work
}