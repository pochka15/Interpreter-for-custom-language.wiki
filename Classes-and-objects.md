# Classes and objects

All classes are of type **Any**.\
**Any** has two methods: equals() and toString().


## Declaration

To declare a class we set it's name then we say that it's a class using the keyword **class**.\
and optionally we can write some hints which explain what it inherits and if it is an abstract class for example:

<pre>
Human <b>class</b>:
    <i># class body</i>

<i># Use inheritance</i>
Male <b>class</b> Human:
    <i># class body</i>
</pre>

## Class body

Class body can contain:
- Constructors (they are functions)
- Functions
- Properties

### Constructors

Constructor is just a **new** function which returns an object:

<pre>
Person <b>class</b>:
    new Person # (Person) can be omitted
        name str,
        age String:
            this.name = name
            this.age = age
</pre>

To call a constructor we call the **new** function:

```txt
passport Passport = new name age
```

### Properties

Properties can be declared either as mutable using the **var** keyword, or as read-only using the **val** keyword.\
read-only property must be assigned in the constructor:
<pre>
Person <b>class</b>:
    name str <b>val</b>
    mood str <b>var</b>

    new name str:
        this.name = name
</pre>

To use a property use *dot* notation:
<pre>
person Person = new "Rob"
print person.name
</pre>

## Inheritance

To inherit a class there must be provided a **hint** after the **class** keyword.\
The hint contains optionally the name of the
 parent class and after the parent class there can be declared some implemented interfaces.\
A class can inherit only 1 other class as in Java and implement an arbitrary amount of interfaces:

<pre>
<i># Human is a class and Printable and Cloneable are the interfaces</i>
Male <b>class</b> Human Printable Cloneable:
    # Male body
</pre>

### Parent property

Much like in java instead of calling *super constructor* there exists a special property for each object, called
 "parent". The rule is to have *parent* initialized right before the main body of the "new" function.\
So if the derived class has a primary constructor, the parent property must be initialized right in the first line
 inside *new* as in java:

<pre>
Dad <b>class</b>:
    new name str:
        this.name = name

Son <b>class</b> Dad
    new name str, age int:
        <i># Here we must initialize the parent property</i>
        parent = new name
        this.age = age
</pre>