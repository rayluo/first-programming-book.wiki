<!--
Author's note:

In this chapter, I feel the need, the need for color,
to render different section of sample program, written in GFM,
hosted (currently) in Github's Wiki.

There are suboptimal
[workarounds](https://stackoverflow.com/questions/11509830/how-to-add-color-to-githubs-readme-md-file)

* full text colored by svg,
  which is troublesome to write program into, and won't be able to do copy-and-paste;
* little color icons hosted by 3rd-party service, thus not reliable
* The "diff" language is close enough, but does not support overlapping color.

I ended up using raw html table, with colored-Unicode symbols in the first 2 columns:

&#x1F493  Beating heart, usually rendered in red
&#x1F499  Blue heart
&#x1F49A  Green heart
&#x1F49B  YELLOW HEART
&#x1F49C  Purple HEART

I'll use blue to represent global scope, yellow for local, and green for their overlap.

More Unicode symbols can be found here. https://apps.timwhitlock.info/emoji/tables/unicode
-->


Global scope
------------

You already know how to define and use variables in your program.

```python
print(thing)  # It will generate a NameError
thing = "python"  # Now the variable `thing` becomes available
print(thing)  # It will print "python"
```

Intuitively, a variable becomes available in your program after you define them.
Since this example uses no function, we say this variable is a *global* variable.
Or, we may say the scope of this variable `thing` is **global**.
*Global* roughly means "available for the entire program (after being defined)".


Local scope
-----------

Similarly, we can define and use variables inside a function.

Variables defined inside a function are *local* variables,
or we say the scope of such variables are **local**.
*Local* means "only available inside this function (after being defined),
but it will NOT be available after your program leaves this function".

In particular, all parameters of a function automatically become its *local* variables,
available from this function's very beginning, until this function ends.

In the table below, the blue heart part is global,
the yellow and red heart parts are local.

<table>
<tr>
    <th>Can this part of program access Global variables? (A heart means "yes")</th>
    <th>Can this part of program access Local variables? (A heart means "yes")</th>
    <th>Program</th>
</tr>
<tr><td>&#x1F499</td> <td></td>
<td><!-- A blank line turns out to be necessary for the program code to be rendered -->

```python
greeting = "Hello"

def divide(divident, divisor):
```
</td>
</tr>

<tr><td>&#x1F499</td> <td>&#x1F49B</td>
<td>

```python
    print(sum_up)  # You will get a NameError
    quotient = divident / divisor
    return quotient  # The value of quotient is being returned,
                     # but the local variable named "quotient" is not.
```
</td>
</tr>

<tr><td>&#x1F499</td> <td></td>
<td><!-- A blank line turns out to be necessary for the program code to be rendered -->

```python
def add(x, y):
```
</td>
</tr>

<tr><td>&#x1F499</td> <td>&#x1F493</td>
<td>

```python
    print(quotient)  # You will get a NameError
    sum_up = x + y
    return sum_up
```
</td>
</tr>

<tr><td>&#x1F499</td> <td></td>
<td>

```python
print("Your name is", name)  # Undefined variable results in NameError

name = input("Your name please?")
print(greeting, name, "I'm in the main program")  # You will see this

result = divide(12, 2)
print(result)  # You will get a 6

print(quotient)  # You will get a NameError
print(divident)  # After you remove the previous line, try this one
print(divisor)  # After you remove the previous line, try this one
```
</td>
</tr>
</table>

Copy and paste this program to try it, even if you already understand it.
The content below would require you to modify such program to learn more.


One-way traffic
---------------
What do the example above, and its color hearts, tell us?

```
                           \
   Global   === ONE WAY === }   Local
                           /
```

* **Each function has its own local scope. Variables in local scope do not leak to outside.**
  The yellow and red part do not overlap.
  Indeed, those `print(sum_up)` or `print(quotient)` won't work.

* If you haven't already noticed from our coloring pattern above,
  the blue heart part overlap with yellow and red, respectively. That's right.
  **Variables in global scope are automatically available in local scope too.**
  That means, codes running in local scope can access anything in global scope.
  Go add a line `print(greeting)` inside both functions, and see it work.

Question:
That `print("Your name is", name)` did not work in main program,
because it was not defined yet.
If you add `print(greeting, name)` inside both functions. Will it also fail?
Note that the global variable `name` is defined AFTER the two functions being defined.
Pause here, come up with your guess, and go try it by yourself.

Answer:
This is seemingly different than the simple situation of accessing SAME scope variables.
When two layers of scopes exist in your program,
all global variables, even those defined after a function's definition,
are still accessible when that function runs.
That is because, when a function is being defined, Python does not immediately run it.
Python only runs such function when it is actually being called. At that time,
Python will do this, "oh this line of code asks me to use a variable `xyz`.
Is it a local variable? If yes, I'll use it, but nope there is no such local variable.
Is it a global variable? If yes, I'll use it, otherwise I'll have to give up."
So, as long as a global variable is defined BEFORE a function is being CALLED,
Python will be able to find and use it.


Stop!
-----

```
                   __
                 /    \
                | STOP |
                 \ __ /
                   ||
                   ||
                   ||
                   ||
                   ||
                 ~~~~~~~
```

However, the one-way effect is described above, only for you to understand it exists.
But you SHOULD NOT write your function in a way that it relies on a global variable to work.

For example:

```python
def subtract():
    return x - y

x = 5
y = 3
print(subtract())

x = 8
y = 2
print(subtract())
```

The program above is functionally correct. Some people might even prefer this style,
because of its convenience:

* All variables are global, so they are always available to any new function,
  whenever you happen to want to use them.
* Each function call requires less typing,
  such as `subtract()` instead of `subtract(x, y)`.

But it is actually difficult for the next programmer (or a future you) to use:

* That programmer would not know what variable names a function requires,
  when reading its signature.
  They are forced to read the function's (potentially long) implementation.
* Another programmer's program might already use variables named "total = 9", "used = 1".
  They can not use your `subtract()` function, unless:
  + They either change all their more meaningful `total` & `used` to your vague `x` & `y`,
    which is undesirable and tedius.
  + Or they have to modify your function, but then, by definition,
    your function is not reusable,
    and loses all the benefits that we invent functions for,
    described in the Function chapter.

And it is difficult to maintain:

* Someday the next programmer might change his program's variable names,
  without realizing/remembering that a name defined in their program,
  is actually determined by a function somewhere.

All these do not fit into the mindset we described a lot in our previous chapter,
that **a function should be a stand-alone, self-contained, reusable building block,
which should work no matter what, as long as the caller provides all the parameters.**

We recommend to define each of your function in a way that,
its signature will define all parameters it needs,
and **let your function consumes data from and only from its signature.**

In other words, a function's signature should define all the input it needs,
and (although somewhat implicitly) define the output it will generate.
Such a signature becomes an agreement between the function designer and caller.
An *agreement* is also known as a **contract** in business world.
Therefore, this recommended approach is also known as **programming by contract**.


Same name variables in global and local scopes
----------------------------------------------

We learn how not to design your function to use or rely on a global variable.
Sometimes, a function's parameter or local variable happens to have same name
as a global variable.
That is fine, as long as your function does NOT use global variable.

```python
def bad_function():
    print(" Bad: I read global x. Its value is", x)

def good_function():
    x = 7
    print(" Good: my local x is", x)
    x = x + 1
    print(" Good: my local x becomes", x)
    return x

def also_good_function(x):
    print(" Also: my parameter x is", x)
    x = x + 1
    print(" Also: my parameter x becomes", x)
    return x


x = 5
print("my global x is", x)

bad_function()
print("my global x is still", x)

result = good_function()
print("good_function() returns", result)
print("my global x is still", x)

result = also_good_function(x)
print("also_good_function() returns", result)
print("my global x is still", x)
```

Run this program. And understand this explanation.

* From the perspective of `good_function()`,
  it simply does not know or care whether there is a global variable *x*.
  You redefine a same-name variable, and then you use the new variable since then.
* Everything happens inside a function, is wrapped inside the function,
  they will not affect anything outside of that local scope. And that is good!
  So, from the perspective of the global program, nothing happened on `x`.
  Its value remains same, as expected.
* All these are exactly what we want:
  the global and the `good_function()` both behave expectedly,
  with or without each other exists. That's what we mean by
  "a stand-alone, self-contained, reusable building block".

Things become tricky, if `good_function()` becomes naughty to access global `x`.

```python
def naughty_function():
    print("I read global X, its value is", x)
    x = 9  # I define my own local x, too
    print("My local x is", x)

x = 5
print("my global x is", x)
naughty_function()
```

What would be its output? Pause, guess, and run your test.

You may notice that, the `x` inside `naughty_function()` is initially a global x,
but later being redefined as a local x. Sneaky, right? Then the output could be:

```
my global x is 5
I read global X, its value is 5
My local x is 9
```

However, it would just be too tricky to allow a local variable to change its meaning!
So, Python decides to simply emit an error `UnboundLocalError` instead,
which roughly means such ambiguous usage of mixing global and local, is not allowed.

Note:
In fact, there is a way to let your function to explicitly tell Python
"OK, OK, I promise I will not define my own same-name local x later,
I will just read the global x, but then I will also want to modify it,
so that when I exit (even without returning a value),
the value of global x will already be changed by me."
This way, there will be no ambiguity. So, yes, it can be done.

```python
def naughty_function():
    global x  # So, all x in this function is the global x
    print("  I read global X, its value is", x)
    x = 9  # I'm actually changing the global x
    print("  I modified global x to", x)

x = 5
print("my global x is", x)

result = naughty_function()
print("naughty_function() returns nothing", result)

print("Hey, who changed my global x to", x)
```

However, the `global x` can work but it is recommend to NOT use it.
**A function should only provide output via its return value**,
so that the caller can expect it by using `result = good_function()`.
If a function modifies any global variables during it run,
rather than via the return value, this is called a *side effect*.
We do NOT want a function to have side effect,
because it would be hard to use, and tricky to debug.


Summary
-------

To summarize what we learned so far:

* Variables defined at the outermost level of your program have a **global scope**.
* Variables which are defined inside a function body have a **local scope**.
* Local variables will not leak to outside of the function it is being defined.
* Global variables are available to a local scope, but we should NOT rely on that.
* Good functions should not have side effect.

