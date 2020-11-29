# Generics

## Parametrized classes

Classes may have type parameters:

<pre>
Male <b>class</b> &lt;T&gt; Human:
    value T
    new(T value):
        <b>this</b>.value = value
</pre>

In general, to create an instance of such a class, we need to provide the type arguments:

<pre>
male Male = new&lt;int&gt;(10)
</pre>

But if the parameters may be inferred, e.g. from the constructor arguments or by some other means,
 one is allowed to omit the type arguments:

<pre>
male Male = new(10)
</pre>

## Parametrized functions

Functions can also be parametrized. You should set the function type **before** the arguments

<pre>
capitalized&lt;Type&gt;(person Person&lt;Type&gt;) str:
    <b>return</b> capitalized(person.toString())

<i># Function call</i>
print(capitalized&lt;int&gt;(Person.new&lt;int&gt;()))
</pre>