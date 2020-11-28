# Control Flow: if, for, while

## If Expression

if is an expression, i.e. it returns a value. The last expression is the value of the if expression.

<pre>
<i># Traditional usage</i>
age (int var) = 10
<b>if</b> nextYear: age = 11

<i># With else</i>
<b>if</b> age < 10:
    "Young"
<b>elif</b> age > 10 and age < 18:
    "Teenager"
<b>else</b>:
    "Adult"

<i># As expression </i>
isYoung (bool val) = <b>if</b> age < 10 True <b>else</b> False
</pre>

## For loop

For loop iterates through anything that provides an iterator

<pre>
<b>for</b> index, value in enumerate (range 1 10): print index value
</pre>

## While Loop

Just a usual while loop:

<pre>
x (int val) = 5
<b>while</b> x > 0:
    print x
    x -= 1
</pre>

## Break

It's possible to use <b>break</b> keyword to stop the inner loop.\
To stop some outer loop <b>labels</b> are used. Any loop (for or while) may be marked with a label.
Labels have the form of an identifier followed by the @ sign, for example: abc@, fooBar@ are valid labels.
To label an expression, we just put a label in front of it:

<pre>
outer@ for i in range 1 10:
    inner@ for j in range 1 5:
        if i == 5: break outer@
        print i j

</pre>

## Continue

To continue the loop use the keyword <b>continue</b>

<pre>
<b>for</b> index in range 1 10:
    <b>if</b> index == 5: <b>continue</b>
    print index
</pre>
