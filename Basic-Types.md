Basic types: Numbers, Strings
=============================

These are some of the basic types in Python.

Numbers can be integers. Note that long numbers do NOT contain comma in the middle:

    1
    2
    12345
    -1

or decimals (in programming world it is typically named a float):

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

Interestingly, the next two examples are a string containing a space,
and a string contains nothing but still considered as a string, an empty string:

    " "
    ""

Try print them. They print the same nothing on the screen, while they are actually different.

    print(" ")
    print("")

In order to actually prove that to you, let's do this in the playground:

    print(" ", "tada")
    print("", "tada")

Compare the 2 lines of output. Can you explain why?


Know the Types
==============

Things can get tricky when we consider a number `3.14` and a string `"3.14"`.

    print(3.14)
    print("3.14")

They really display in the exact same way. But again, their actual types are different.

To prove that, now let's introduce a new friend `type(...)`,
which can tell you what type a "thing" is.
For example, `type(123)` means "go examine what is the type of a number 123".
And, combine it with our old friend `print(...)`, we can write `print( type(123) )`,
which means "go examine the type of number 123, and then print it on screen to let me know".
Now, try these in the online playground yourself.

    print( type(123) )
    print( type(3.14) )
    print( type("hello") )
    print( type(" ") )
    print( type("") )
    print( type("123") )
    print( type("3.14") )

Try to predict the results by yourself first, and then compare your prediction with the real result.

Note: in the example above, we added extra space around the `type(...)` part, 
only to help you to differentiate them between others. In practice we do not normally do so,
so those lines in real program would look like `print(type(123))` and the result would be the same.
