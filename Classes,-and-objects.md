# Classes and objects

All classes are of type **Any**.\
**Any** has two functions: equals() and toString().

In the first implementation of language class can have one parent.

## Class declaration

To declare a class we say: "class" NAME optional_parent "{" class_body "}"\
After the class is declared it's instantiated an object with the name of the class that has a function **new**.

<pre>
<b>class</b> Human {
    <i># class body</i>
}

<i># Use inheritance</i>
<b>class</b> Male Human {
    <i># class body</i>
}
</pre>

## Class body

Class body can contain:
- Functions
- Constructors (they are the *new* functions)
- Properties

### Functions

Classes cannot have so called **static** functions as in java.\
To call a function of an instance, use **dot** notation:

todo: check
<pre>
<i># <b>class</b> declaration</i>
<b>class</b> Person {
    /c name str = "Rob"
    /c age int = 20

    /f pretty_info() { ret name + str(age) }
}

/c p Person = new() <i># Or you can call Person.new()</i>
print(p.pretty_info())

<i># simplified version</i>
print(Person.new().pretty_info())
</pre>

### Constructors

Constructor is just a **new** function which returns an object, you don't have to write the return statement:

<pre>
<b>class</b> Person:
    /c name str
    /c age int

    /f new(name str, age int) Person: <i># "Person" can be omitted</i>
        <b>this</b>.name = name
        <b>this</b>.age = age
</pre>

To call a constructor we can call the **new** function:

```txt
/c passport Passport = new(name, age) # no need for Passport.new()
```

### Object properties

Properties can be declared either as mutable using the **/v** keyword, or as constants using the **/c** keyword.\
Properties are all public by default.\
Non-initialized properties must be assigned in the constructor:
<pre>
Person <b>class</b>:
    /c name str
    /v mood str

    /f new(name str):
        <b>this</b>.name = name
        <b>this</b>.mood = "Ok"
</pre>

To use a property use *dot* notation:
<pre>
/c person Person = new("Rob")
print(person.name)
</pre>

### This keyword

**this** keyword refers to the current object of the class in which **this** is used.

<pre>
<b>class</b> Rectangle:
    /f area() int { <b>ret</b> randomInt }
    /f toString() str { <b>ret</b> "The rectangle area = " + str(<b>this</b>.area()) }
</pre>

## Inheritance

To inherit a class we set it's parent.\

<pre>
<i># Human is a class and Printable</i>
<b>class</b> Male Human {
    # Male body
}
</pre>

### Parent property

Much like in java instead of calling *super constructor* there exists a special property for each object, called
"parent". So if the derived class has a primary constructor, the parent property must be initialized right in the first line
inside the constructor as in java:

<pre>
<b>class</b> Human:
    /f new(name str) { <b>this</b>.name = name }

<b>class</b> Male Human
    /c age int
    /f new(name str, age int) {
        <i># Here we must initialize the parent property</i>
        parent = new(name)
        this.age = age
    }
</pre>

## Operators overloading

You can provide implementations for a predefined set of operators on your types.
These operators have fixed symbolic representation (like + or *) and fixed precedence.
To implement an operator, we provide a member function with a fixed name,
for the corresponding type, i.e. left-hand side type for binary operations and argument type for unary ones.
Functions that overload operators need to a corresponding name.

todo: check
| Expression | Translated to       |
|------------|---------------------|
| a + b      | a.plus(b)           |
| a - b      | a.minus(b)          |
| a * b      | a.times(b)          |
| a // b     | a.div(b)            |

### Indexed access operator

| Expression | Translated to       |
|------------|---------------------|
| a[i]       | a.get(i)            |
