Basic types: Integer, Float, String
-----------------------------------

These are some of the basic types in Python.

Let's start with integers. Note that long numbers do NOT contain comma in the middle:

    1
    2
    12345
    -1

There are also decimals, which in the programming world are named as a
"floating point number" or simply a "float", because the decimal point can "float",
such as what the
[scientific notation](https://en.wikipedia.org/wiki/Scientific_notation) does:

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

```python
print("hello")
```

So you can also print a number:

```python
print(12345)
print(3.14)
```

Go play it in our [online playground](https://trinket.io/embed/python3/c636463f9a).


Know the Types
--------------

Things can get tricky when we consider a number `3.14` and a string `"3.14"`.

```python
print(3.14)
print("3.14")
```

They display exactly same on the screen. But again, their actual types are different.

To prove that, now let's introduce a new friend `type(...)`,
which can tell you what type a thing is.
For example, `type(123)` means "go examine what is the type of a number 123".
And, combine it with our old friend `print(...)`, we can write `print( type(123) )`,
which means "go examine the type of number 123, and then print it on screen to let me know".
Now, try these in the online playground yourself.
Try to predict the results by yourself first, and then compare your prediction with the real result.

```python
print( type(123) )
print( type(3.14) )
print( type("hello") )
print( type('hello') )
print( type("123") )
print( type("3.14") )
```

Note: in the example above, we added extra space around the `type(...)` part,
only to help you to differentiate them between others. In practice we do not normally do so,
so those lines in real program would look like `print(type(123))` and the result would be the same.

Why you need to be aware of types? Why do they matter?
Because different types have different operations.
We will soon see that in next chapter.

