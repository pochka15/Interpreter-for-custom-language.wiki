# Classes, interfaces and objects

All classes are of type **Any**.\
**Any** has two functions: equals() and toString().

## Class declaration

To declare a class we set it's name then we say that it's a class using the keyword **class**.\
Optionally we can write some hints which explain whether it's an abstract class or what classes it inherits or
 what interfaces it implements.\
After the class is declared it's instantiated an object with the name of the class that has a function **new**.

<pre>
Human <b>class</b>:
    <i># class body</i>

<i># Use inheritance</i>
Male <b>class</b> Human:
    <i># class body</i>
</pre>

## Class body

Class body can contain:
- Functions
- Constructors (they are the *new* functions)
- Properties


### Functions

Classes cannot have so called **static** functions as in java. Instead of this it's possible to declare a function
 outside the class declaration and call it as a static function.\
To call a function of an instance, use **dot** notation:

<pre>
<i># <b>class</b> declaration</i>
Person <b>class</b>:
    name str <b>val</b> = "Rob"
    printName(): print(name)

p Person <b>val</b> = new() <i># Or you can call Person.new()</i>
p.printName()
<i># simplified version</i>
Person.new().printName()
</pre>

### Constructors

Constructor is just a **new** function which returns an object, you don't have to write the return statement:

<pre>
Person <b>class</b>:
    name str val
    age int val
    new(name str, age int) Person: <i># "Person" can be omitted</i>
        <b>this</b>.name = name
        <b>this</b>.age = age
</pre>

To call a constructor we call the **new** function:

```txt
passport Passport val = new(name, age)
```

### Object properties

Properties can be declared either as mutable using the **var** keyword, or as read-only using the **val** keyword.\
non-initialized properties must be assigned in the constructor:
<pre>
Person <b>class</b>:
    name str <b>val</b>
    mood str <b>var</b>

    new(name str):
        <b>this</b>.name = name
        <b>this</b>.mood = "Ok"
</pre>

To use a property use *dot* notation:
<pre>
person Person = new("Rob")
print(person.name)
</pre>

### This keyword

**this** keyword refers to the current object of the class in which **this** is used.

<pre>
Rectangle <b>class</b>:
    area() int: <b>return</b> randomInt
    toString() str: <b>return</b> "The rectangle area = " + str(<b>this</b>.area())
</pre>

## Inheritance

To inherit a class a **hint** after the **class** keyword must be provided.\
The hint contains optionally the name of the
 parent class and after the parent class implemented interfaces can be provided.\
A class can inherit only 1 other class as in Java and implement an arbitrary amount of interfaces:

<pre>
<i># Human is a class and Printable and Cloneable are the interfaces</i>
Male <b>class</b> Human, Printable, Cloneable:
    # Male body
</pre>

### Parent property

Much like in java instead of calling *super constructor* there exists a special property for each object, called
 "parent". So if the derived class has a primary constructor, the parent property must be initialized right in the first line
 inside the constructor as in java:

<pre>
Dad <b>class</b>:
    new(name str): <b>this</b>.name = name

Son <b>class</b> Dad
    new(name str, age int):
        <i># Here we must initialize the parent property</i>
        parent = new(name)
        this.age = age
</pre>

## Abstract classes

An abstract class can have abstract methods and properties. A derived class must override the abstract functions. Abstract class means that there cannot be an instance of an abstract class.

<pre>
Polygon <b>class</b> <b>abstract</b>:
    area() int <b>abstract</b>

Rectangle <b>class</b> Polygon:
    area() <b>overridden</b> int:
        <b>return</b> randomInt()
</pre>

## Operators overloading

You can provide implementations for a predefined set of operators on your types.
 These operators have fixed symbolic representation (like + or *) and fixed precedence.
 To implement an operator, we provide a member function with a fixed name,
 for the corresponding type, i.e. left-hand side type for binary operations and argument type for unary ones.
 Functions that overload operators need to a corresponding name.

| Expression | Translated to       |
|------------|---------------------|
| +a         | a.unaryPlus()       |
| -a         | a.unaryMinus()      |
| !a         | a.not()             |
| a + b      | a.plus(b)           |
| a - b      | a.minus(b)          |
| a * b      | a.times(b)          |
| a / b      | a.div(b)            |
| a % b      | a.rem(b)            |
| a in b     | b.contains(a)       |
| a !in b    | !b.contains(a)      |
| a += b     | a.plusAssign(b)     |
| a -= b     | a.minusAssign(b)    |
| a *= b     | a.timesAssign(b)    |
| a /= b     | a.divAssign(b)      |
| a %= b     | a.remAssign(b)      |
| a > b      | a.compareTo(b) > 0  |
| a < b      | a.compareTo(b) < 0  |
| a >= b     | a.compareTo(b) >= 0 |
| a <= b     | a.compareTo(b) <= 0 |

### Indexed access operator

| a[i]                 | a.get(i)                |
|----------------------|-------------------------|
| a[i, j]              | a.get(i, j)             |
| a[i_1, ..., i_n]     | a.get(i_1, ..., i_n)    |
| a[i] = b             | a.set(i, b)             |
| a[i, j] = b          | a.set(i, j, b)          |
| a[i_1, ..., i_n] = b | a.set(i_1, ..., i_n, b) |

## Visibility modifiers

Functions and properties can have visibility modifiers.
 You can use **private**, **public** and **protected** modifiers.
 Visibility modifiers only make sense inside the class declaration and **public** is used by default.\
To set the modifier for the function set it after the function arguments:

<pre>
Person <b>class</b>:
    name str <b>private</b>
    age int <b>protected</b>
    mood str <b>var</b> <b>public</b> = "Ok" <i># <b>public</b> by default</i>

    new (name str, age int):
        <b>this</b>.name = name
        <b>this</b>.age = age

    changeMood(str newMood) <b>protected</b> void:
        <b>this</b>.mood = newMood
</pre>

If you mark something as private it's only visible inside for the class instance. Protected is like private but
 the same time it's visible for the subclasses.

## Interfaces

Interfaces can contain declarations of abstract methods, as well as method implementations.
 What makes them different from abstract classes is that interfaces cannot store state.\
When an interface of some name **X** is declared there's created a global object with the name **X** which has
 with the functions that are implemented.\
An interface is defined using the keyword **interface**:

<pre>
Person <b>interface</b>:
    name() str: <b>return</b> ""
    interfaceFunction() str: return "interface function"
    <i># abstract keyword is optional</i>
    age() <b>abstract</b> int
    stringRepresentation() str:
        <b>return</b> name + str(age)
</pre>

To implement an interface we must provide it's name in *hints* (after the **interface** keyword):

<pre>
Ann <b>interface</b> Person:
    name() <b>overridden</b> str:
        <b>return</b> "Ann" + Person.interfaceFunction()
    age() <b>overridden</b> int:
        <b>return</b> 25
</pre>

### Interface inheritance

An interface can derive from other interfaces and thus both provide implementations for their members and declare new
 functions and properties. Quite naturally, classes implementing such an interface are only required to define
 the missing implementations. If a class *A* implements interfaces *B_with_foo* and *C_with_foo* and both of these
 interfaces have a function **foo**, then *A* instances should override the **foo** function:

<pre>
Named <b>interface</b>:
    name() str

<i># Class that will implement the Person <b>interface</b> must override the firstName and lastName</i>
Person <b>interface</b> Named:
    firstName() str
    lastName() str
    name() <b>overridden</b> str: <b>return</b> firstName() + lastName()
</pre>