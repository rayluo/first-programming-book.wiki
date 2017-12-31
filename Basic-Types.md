Basic types: Numbers, Strings
=============================

These are some of the basic types in Python.

Numbers can be integers. Note that long numbers do NOT contain comma in the middle:

    1
    2
    12345
    -1

or decimals (which in the programming world are typically named as a
"floating point number" or simly a "float", because the decimal point can "float",
such as what the
[scientific notation](https://en.wikipedia.org/wiki/Scientific_notation) does):

    0.5
    3.14
    -1.2

Strings are generally any content surrounded by either double-quote or single-quote.
This can be convenient when a string need to contain the other quotes inside.  For example:

    "hello world"
    'this is also a string'
    'I say, "hello".'
    "Let's learn more"

Now it becomes clear that, when we wrote our first program, we already used strings without knowing it:

    print("hello")

So you can also print a number:

    print(12345)
    print(3.14)

Go play it in our [online playground](https://trinket.io/embed/python3/c636463f9a).


Know the Types
==============

Things can get tricky when we consider a number `3.14` and a string `"3.14"`.

    print(3.14)
    print("3.14")

They display exactly same on the screen. But again, their actual types are different.

To prove that, now let's introduce a new friend `type(...)`,
which can tell you what type a thing is.
For example, `type(123)` means "go examine what is the type of a number 123".
And, combine it with our old friend `print(...)`, we can write `print( type(123) )`,
which means "go examine the type of number 123, and then print it on screen to let me know".
Now, try these in the online playground yourself.
Try to predict the results by yourself first, and then compare your prediction with the real result.

    print( type(123) )
    print( type(3.14) )
    print( type("hello") )
    print( type('hello') )
    print( type("123") )
    print( type("3.14") )

Note: in the example above, we added extra space around the `type(...)` part,
only to help you to differentiate them between others. In practice we do not normally do so,
so those lines in real program would look like `print(type(123))` and the result would be the same.

Why you need to be aware of types? Why do they matter?
Because different types have different operations.


Operators and Expressions
=========================

You can use operators to connect suitable types.
It forms an expression, and the result will usually be in the same type, but not always.
You can use `print(...)` and `print(type(...))` to wrap an expression, in our
[online playground](https://trinket.io/embed/python3/c636463f9a),
so that you can see their results.

The following expressions are examples with number types.
Try `print(...)` and `print(type(...))` on them, please.

    1 + 2
    4 - 3
    5 * 6
    10 / 2
    10 / 3

Others should be straightforward. Let's take a close look on the division expressions.
Noticeably, `print(10 / 3)` will give you a `3.3333333333333335` (which is close enough),
and obviously that result's type is a `float`.
Similarly, `print(10 / 2)` gives you a `5.0`,
and that ".0" suffix also hints that it is a float type.

Sometimes, your program wants "the largest integer which is no larger than 10/3",
then you can use a "floor division" operator, `//`. Think "floor" as "lower value".

    print(10 / 3)         # Comment: this line will show a 3.3333333...
    print(type(10 / 3))   # Comment: this line will show the type is float
    print(10 // 3)        # Comment: this line will show a 3
    print(type(10 // 3))  # Comment: this line will show the type is integer

Of course, you can use parentheses to change the calculation order, same as algebra.
It is just that in an expression we use only round brackets `(` and `)`,
but never square or curly brackets `[`, `]`, `{`, `}`.

    1 + 2 * 3
    (1 + 2) * 3
    ((1 + 2) * 3 + 4) * 5

There is another special operator which does not show up in your arithmetic class.
The **modulus** operator works on integers
and yields the remainder when the first operand is divided by the second.
In Python, the modulus operator is a percent sign (%).

    print(10 % 3)  # The result will be 1


For strings, suitable operations are different.
Intuitively, you can still use "+" for strings.
Interestingly, "*" also works in Python language, which can sometimes be useful.
But string does not have "-" substraction nor "/" division.

    "hello" + " " + "world"
    "hello? anybody hear me? " * 3

If you haven't already, please practise all the examples above in the
[online playground](https://trinket.io/embed/python3/c636463f9a).
