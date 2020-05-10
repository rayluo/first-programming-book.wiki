How parameter in Python works
-----------------------------

<!--
Author's note:
This section was planned to be about "pass by reference (vs pass by value)".
But then, it seems this topic is much more complicated than one might think:
https://stackoverflow.com/questions/373419/whats-the-difference-between-passing-by-reference-vs-passing-by-value

Now I decide to downplay that term, and only describe the actual behavior in Python.
-->

> Back then when we learn [Variable And Assignment](Variable-And-Assignment),
we said "variable is like a named bucket, and it can be filled with anything".
That analogy was easy for beginner, but gave you an inaccurate perception that
"a value is *filled into* (i.e. assigned), thus *fully contained inside* a bucket".
Now the first 2 paragraphs of that section has been rewritten. Please read them.

The way Python handles function parameter is very close to handling variables.
A variable is a sticky-note with a name, such as `yellow`, `green`, `blue`, etc..
The variable's value is the content you write onto that sticky-note,
for example "basketball" or "Piano practice book, page 3".
Such content (e.g. "basketball") is not the actual thing (i.e. a real basketball),
but just a **reference** to that real thing which exists elsewhere.

Now, imagine a function (`play(...)`) who declares
"I can play something. Just let me know what you want me to play".
That *function signature* means this function needs one parameter for it to work.
When I (the caller) tell you (the function) "go play this please",
and show you my `yellow` sticky-note which was written with "basketball",
you copy that info into your to-do list which happens to be a `green` sticky-note.

Now we both have a sticky-note written with same content, but they are 2 copies.
Later, you may decide to rewrite the content on your `green` note to be "soccer",
but it does not mean you turn our home's real basketball into a real soccer ball.
You won't even affect my note. I can still follow my note and go play "basketball".
At the end, after we eventually finish playing and throw away our sticky-notes,
the basketball remains as a basketball, the soccer ball remains as a soccer ball,
which we say "balls are immutable, they remain what they are".
Now our home still has a basketball and a soccer ball, same as before.

```python
yellow = "basketball"

def play(green):
    print("This function is supposed to play", green)
    green = "soccer"
    print("But it decides to play", green)

play(yellow)
print("The main program still plan to play", yellow)
```

Exercise: With such understanding, guess and test the output of following program.

```python
def swap(x, y):
    temp = x
    x = y
    y = temp
    print("Inside function, x =", x, "y =", y)

x = 2
y = 3
swap(x, y)
print("In main program, x =", x, "y =", y)
```


Mutable parameter types
-----------------------

Things become interesting, if a parameter's content refers to a mutable object.
Imagine the content of my `yellow` note is "Piano practice book, page 3",
and you copy that on your `green` note, without changing it to something else.
If you later decide to draw a doodle in that book, that doodle remains there.
Later when I follow my note to read that page of the same book,
I will also see that doodle.
You did not change either of our notes,
but you did change that mutable object - the book - which there is only one copy,
shared by us.
Now our home still has only one piano practice book, but it has been changed.

```python
yellow = [1, 2, 3, 4, 5]

def play(green):
    print("This function is supposed to play", green)
    green[3] = "doodle"
    print("And it decides to modify it to become", green)

play(yellow)
print(
    "Main program's yellow variable still points to the same list.",
    "However its content becomes", yellow)
```

Run this example which combines the last two sections to give you a better idea.

```python
def swap(x, y):
    temp = x
    x = y
    y = temp
    x[3] = "doodle"
    print("Inside function, x =", x, "y =", y)

x = ["x"] * 5
y = ["y"] * 5
swap(x, y)
print("In main program, x =", x, "y =", y)
```


Called by keyword parameters
----------------------------
<!-- Editor's note: As of today, our playground still uses Python 3.6,
     which does not support special parameters / and *
-->

So far, in all our function samples, when multiple parameters are needed,
the caller provides equal amounts of values, without needing to mention their names.
The function receives these values, maps them into parameters defined in signature,
one by one, with exact order.
This approach is known as **called by position**, or **positional parameters**.

But sometimes, when a function has many parameters,
it may not be easy for the caller to remember the order of those parameters.
Python also allows function parameters to be **called by keyword**,
so that their calling order no longer matter.
These parameters are also known as **keyword parameters**.

```python
def trapezoid_area(top, bottom, height):
    """Calculate the area of a trapezoid.

    The 3 parameters are top, bottom, and height.
    """
    # Note:
    # By the way, it is a good practice
    # to write a multi-line string
    # at the very beginning of your function,
    # to describe what it will do.
    # It becomes a document of your function.
    # Such a string is known as a docstring.

    return (top + bottom) * height / 2

t = 3
b = 5
h = 10

# Positions of parameters must match their order defined in function
# otherwise it will go wrong.
# Such a calling pattern is known as "positional parameters".
area = trapezoid_area(h, t, b)
if area != 40:
    print("Something went wrong. It is supposed to be 40")

# Python allows a function to be called with keyword parameters,
# so that their calling order no longer matter.
area = trapezoid_area(height=h, top=t, bottom=b)
if area != 40:
    print("Something went wrong. It is supposed to be 40")
```


Optional Parameter
------------------

Functions in Python support **Optional Parameter**,
as known as parameter with **default value**.

In our analogy of sticky notes, optional parameter with default value is like
"if the caller does not show me something for me to copy onto my `green` note,
I will reuse a `green` note I wrote long time ago, written with 'soccer' on it."

That is very convenient.  Let's feel it from an example.
In case you don't already know, a circle's area is `PI x radius x radius`,
where PI is a special number `3.14159265758979...`.
In practice, we usually use a good-enough approximate `PI = 3.14`
but you can choose different precision to suit your need.

```python
def circle_area(radius, pi=3.14):
    """Calculate and return the area of a circle.

    You only need to provide the radius.
    The pi has a default value of 3.14
    """
    print("My 2 parameters are", radius, pi)

    return (radius**2) * pi

# Normal caller just conveniently omits the pi parameter
normal_result = circle_area(5)
print(normal_result)

# Only when caller has special need, he specifies a different pi
rough_estimation = circle_area(5, pi=3)
print(rough_estimation)

more_precise_result = circle_area(5, pi=3.14159)
print(more_precise_result)

# This technically works,
# but we do not recommend using positional pattern on optional parameters.
result = circle_area(5, 3)
```

**Important note**:
* Non-optional parameters can be called by either positional or keyword pattern,
  but we **recommend to use positional pattern for non-optional parameter**,
  unless there are too many of them, and remembering their order becomes difficult.
* Optional parameters can technically still be called by positional pattern,
  but we **strongly recommend to always call optional parameters by keyword pattern**,
  because, by definition, it would be weird to give optional parameter an order,
  and it would also be very difficult to use in practice. It would cause bugs.
* Newer versions of Python (3.8 or newer) even provides a way
  to specify how a parameter must be called in a certain pattern.
  (As of this writing, our playground still uses an older Python 3.6,
  that's partially why we do not describe that knowledge here.)
  But as long as you stick with the 2 rules above, you will be fine.


### Not recommend to use mutable object as default value

**Important warning**:
The default value is defined only once, when the function is being defined;
rather than being re-defined each time when the function is being called.
This makes a difference when the default is a mutable object such as a list.

In our analogy of sticky notes, this is like
"if the caller does not show me something for me to copy onto my `green` note,
I will reuse a `green` note I wrote long time ago, written with 'my doodle book'."
So the effect would be, you add more and more doodles into your same book.

For example,
the following function accumulates the arguments passed to it on subsequent calls:

```python
def f(a, L=[]):
    L.append(a)
    return L

print(f(1))
print(f(2))
print(f(3))
```

This will print

```
[1]
[1, 2]
[1, 2, 3]
```

This can still be useful sometimes, if you really know what you are doing,
i.e. you are sure that such accumulation effect is what you mean and what you want.

However, most times you do not really mean to, nor do you want, such effect.
It can almost be as bad as a function with side effect,
such that each time you call it, you don't really know what it would return.
(PS: In programming world,
a function generating different output even with same input,
is said to be **non-deterministic**, and that is usually a bad thing,
because it wouldn't be easy to test.)

The solution is to let your default `green` note to simply record ... nothing.
And then you build your own habit of "each time I see an empty note,
I grab a NEW piece of paper to draw my doodle on, and THROW IT AWAY when I'm done".

If you don’t want the default to be shared between subsequent calls,
you can write the function like this instead:

```python
def f(a, L=None):
    if L is None:
        L = []  # It creates a new list, every time this function being run
    L.append(a)
    return L

print(f(1))
print(f(2))
print(f(3))
```

This will print

```
[1]
[2]
[3]
```


<!-- Editor's note: We leave recursion to a future time.

Recursion
---------

Fibonacci

-->

