# Classes, interfaces and objects

All classes are of type **Any**.\
**Any** has two methods: equals() and toString().\

## Class declaration

To declare a class we set it's name then we say that it's a class using the keyword **class**.\
and optionally we can write some hints which explain what it inherits and if it is an abstract class for example.\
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
<i># class declaration</i>
Person <b>class</b>:
    name str <b>val</b> = "Rob"
    printName: print name

p Person = new <i># Or you can call Person.new</i>
p.printName

<i># simplified version (brackets are necessary since we call printName on object, not on function)</i>
(Person.new).printName

<i># Wrong!!! call printName on function</i>
<i>Person.new.printName</i>
</pre>

### Constructors

Constructor is just a **new** function which returns an object:

<pre>
Person <b>class</b>:
    new Person <i># Person can be omitted</i>
        name str,
        age String:
            <b>this</b>.name = name
            <b>this</b>.age = age
</pre>

To call a constructor we call the **new** function:

```txt
passport Passport = new name age
```

### Object properties

Properties can be declared either as mutable using the **var** keyword, or as read-only using the **val** keyword.\
read-only property must be assigned in the constructor:
<pre>
Person <b>class</b>:
    name str <b>val</b>
    mood str <b>var</b>

    new name str:
        <b>this</b>.name = name
</pre>

To use a property use *dot* notation:
<pre>
person Person = new "Rob"
print person.name
</pre>

### This keyword

**this** keyword refers to the current object of the class in which **this** is used.

<pre>
Rectangle class:
    area int: <b>return</b> randomInt
    toString str: <b>return</b> "The rectangle area = " + (str <b>this</b>.area)
</pre>

## Inheritance

To inherit a class a **hint** after the **class** keyword must be provided.\
The hint contains optionally the name of the
 parent class and after the parent class implemented interfaces can be provided.\
A class can inherit only 1 other class as in Java and implement an arbitrary amount of interfaces:

<pre>
<i># Human is a class and Printable and Cloneable are the interfaces</i>
Male <b>class</b> Human Printable Cloneable:
    # Male body
</pre>

### Parent property

Much like in java instead of calling *super constructor* there exists a special property for each object, called
 "parent". The rule is to have *parent* initialized right before the body of the new method.\
So if the derived class has a primary constructor, the parent property must be initialized right in the first line
 inside the constructor as in java:

<pre>
Dad <b>class</b>:
    new name str:
        <b>this</b>.name = name

Son <b>class</b> Dad
    new name str, age int:
        <i># Here we must initialize the parent property</i>
        parent = new name
        <b>this</b>.age = age
</pre>

## Abstract classes

An abstract class can have abstract methods and properties. A derived class must override the abstract methods

<pre>
Polygon <b>class abstract</b>:
    area int <b>abstract</b>

Rectangle <b>class</b> Polygon:
    area int <b>overridden</b>:
        <b>return</b> randomInt
</pre>

## Interfaces

Interfaces in can contain declarations of abstract methods, as well as method implementations.
 What makes them different from abstract classes is that interfaces cannot store state.
 They can have properties but these need to be abstract or to provide accessor implementations.

An interface is defined using the keyword **interface**

<pre>
Person <b>interface</b>:
    name str:
        <b>return</b> "" <i># by default</i>
    # TODO(@pochka15): should I use abstract for methods without the body?
    age int abstract
    stringRepresentation str:
        <b>return</b> name + (str age)
</pre>

To implement an interface we must provide it's name in *hints* (after the **interface** keyword):

<pre>
Ann <b>interface</b> Person:
    name str <b>overridden</b>:
        <b>return</b> "Ann"
    age int <b>overridden</b>:
        <b>return</b> 25
</pre>

### Interface inheritance

An interface can derive from other interfaces and thus both provide implementations for their members and declare new
 functions and properties. Quite naturally, classes implementing such an interface are only required to define
 the missing implementations:

<pre>
Named interface:
    name str <b>abstract</b>

<i># Class that will implement the Person <b>interface</b> must override the firstName and lastName</i>
Person <b>interface</b> Named:
    firstName str <b>abstract</b>
    lastName str <b>abstract</b>
    name str overridden: <b>return</b> firstName + lastName
</pre>