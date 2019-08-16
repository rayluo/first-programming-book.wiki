What is a Function?
-------------------

Actually we have already seen and used some functions before,
without knowing they are named *Function*.
Here I put them all inside the following short program.

```python
    from random import randint  # This is a slightly different way than we saw before

    word = "function"
    length = len(word)
    answer = input('How many letters are inside the word ' + word + '?')
    type(answer)  # Its type would be string, do you still remember?
    guess = int(answer)
    if length == guess:
        times = randint(1, 3)
        print("You are ", "so " * times, "smart!")
    else:
        print("Think again?")
```

For example, `len(...)` is a *function*.
It accepts a string (or a variable which stores a string) as its own input.
Such an input is known as a *parameter* or an *argument*.
It then does its job, which is to count the letters of its input.
Lastly it returns the result.

You will usually store the result in a variable, like this, `length = len("hello")`,
so that you can use it later.
But it is totally fine if you choose to not store the result, like  `type("hello")`.
In such case, the function still did its job, it is just that you might waste its effort.

`int(...)` is another function which also accepts one parameter as input,
does its job, and returns the result (which will be, in this case, an integer).

`randint(1, 3)` is yet another function which accepts two parameters, does its job,
and return a new integer.

`input("...")` is also a function that accepts an input, does something,
and returns an output. Its job happens to be interacting with you,
by showing the given message, waiting for and collecting your feedback.
Most other functions would just do their work silently.

`print(...)` is still a function. It accepts one or multiple parameters.
It does its job, which is the behavior of showing content on screen.
Although not obvious, this function still returns a result.
It is just that the result will always be `None`, so we don't bother storing it.
You can confirm this by storing its result into a variable and print it later.

```python
    result = print("hello world")
    print(result)
```

There are many more functions available. We will identify them when we meet them.
When a function is being used, they have the form of a function name,
followed by a pair of parentheses wrapping zero or more parameters. For example:

```python
    abs(-2)  # Returns the absolute of a number
    max(1, 5, 2, 9, 2)  # Accepts one or many parameters, and return the maximum
    min(1, 5, 2, 9, 2)  # Accepts one or many parameters, and return the minimum
    str(123)  # Convert something else to a string
```

So, what is a function? A function is a mini-program in itself.
It accepts zero or multiple parameter as input, it will do some work,
it will then return the result as output.

The idea is to put some commonly or repeatedly done task together and make a function,
so that instead of writing the same code again and again with slight variations,
we can call the function with different inputs.


How to define a function?
-------------------------

You can define your own function too.

Python does not have a function named `add()`. Let's build one.

```python
    # The keyword def, followed by the function name, parameters in parentheses,
    # and a colon, together they define a function.
    def add(i, j):
        # Actual code of a function starts at next line, indented by one level
        total = i + j  # The actual job of this function
        return total  # Use keyword "return" exits this function, and return a value
                      # In particular, if your function ends without a return,
                      # the return value will be None
```

Putting those lines at the beginning of your program, and run it,
and you will see - nothing.
Because you just define a function, but you haven't use it.
Add the following lines into your program and run it again to see the effect.

```python
    result = add(5, 3)
    print(result)
    print(add(4, 6))
    print(add(result, 7))
```
Exercise: Can you write a function to accept a number as degree Celsius,
and return a number as degree Fahrenheit? And another function for F-to-C?
I can give you their conversion formula as below:

    F = (C × 9/5) + 32
    C = (F − 32) x 5/9


Scope of Variables
------------------


Variables that are defined inside a function body have a local scope, and those defined outside have a global scope.

This means that local variables can be accessed only inside the function in which they are declared, whereas global variables can be accessed throughout the program body by all functions. When you call a function, the variables declared inside it are brought into scope. Following is a simple example −
Live Demo

#!/usr/bin/python

total = 0; # This is global variable.
# Function definition is here
def sum( arg1, arg2 ):
   # Add both the parameters and return them."
   total = arg1 + arg2; # Here total is local variable.
   print "Inside the function local total : ", total
   return total;

# Now you can call sum function
sum( 10, 20 );
print "Outside the function global total : ", total

When the above code is executed, it produces the following result −

Inside the function local total :  30
Outside the function global total :  0


Write a function without side effect
------------------------------------


Pass by Reference
-----------------

All parameters (arguments) in the Python language are passed by reference. It means if you change what a parameter refers to within a function, the change also reflects back in the calling function.


# https://www.geeksforgeeks.org/functions-in-python/

When we pass a reference and change the received reference to something else, the connection between passed and received parameter is broken.

def myFun(x):

   # After below line link of x with previous
   # object gets broken. A new object is assigned
   # to x.
   x = 20

# Driver Code (Note that lst is not modified
# after function call.
x = 10
myFun(x);
print(x)


Exercise: Try to guess the output of following code.

def swap(x, y):
    temp = x;
    x = y;
    y = temp;

# Driver code
x = 2
y = 3
swap(x, y)
print(x)
print(y)




Why
---


LEGO building blocks.

And, when each function does its job, it becomes the building blocks for bigger program.
This way, you can write your program to use as many different functions as you need,
so that you can have their function, without needing to spend your effort to re-implement them.

Smaller blocks can also be combined together to form a larger block.


It is just like LEGO blocks. The more different shapes of blocks you have,




How to test it?
---------------


Called by keyword parameters
----------------------------

```python
def trapezoid_area(top, bottom, height):
    return (top + bottom) * height / 2

foo(b=2, a=1)
```

Default parameters
------------------
```python
def circle_area(radius, pi=3.14):
    return (radius**2) * pi

print(circle_area(5))
print(circle_area(5, pi=3.1415927))
```

Recursion
---------

Fibonacci

fib

