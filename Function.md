The evolution of programming
----------------------------

We have written a few programs so far.
Our early programs, such as leap year program, had a year coded inside the program.
Such an approach is also known as we "hard code" the input inside our program.
Whenever we want to try a different year, we'd have to edit our program again.
Needless to say, it is inflexible, our each new edit could introduce a typo/bug.
Also, it is difficult to allow a different human to modify and use our program,
unless that person is also capable to do some programming.

Since then, we learned to use something like `year = input("Type your year?")`
to accept a whatever new input a human user provides.
Our program remains unchanged. And that makes a huge difference.
Because once our program is fully tested and then never got modified,
we can be confident that it would remain correct forever.
And, even non-programmer can run our program and enjoy its functionality.

> Fun facts:
> That is also the same idea of how the warranty of almost every products work.
> The manufactory produces a product, such as a TV, a clock, a smartphone, etc.,
> and is confident of its quality by promising free fix to future error,
> as long as the user would not break a seal covering its screws to open the product.
> You see, the quality of a product is guaranteed when it has not been modified.

Similarly, what if we could somehow pack our program as a reusable mini-program,
which would accept new input from another program (rather than from a human),
do its job, and then return the output back to that whatever program
(rather than printing to screen for a human)?
This way, that mini-program becomes a reusable building block, with reliable quality.

And that is exactly what a *Function* is about.


What does a function look like?
-------------------------------

Actually we have already seen and used some functions before,
without knowing they are named *Function*.
Many of them are combined inside the following short program.

```python
from random import randint
# Note:
# The above line is a slightly different way than we saw it before.
# Now in this program, you'll use randint(...), but NOT random.randint(...)

word = "python"
length = len(word)
answer = input("How many letters are inside the word " + word + "?")
type(answer)  # Its type would be string, although we choose to not print it here
guess = int(answer)
if length == guess:
    times = randint(1, 3)
    print("You are ", "so " * times, "right!")
    print()  # This effectively prints a blank line
    print("I am ", "so " * times, "happy!")
else:
    print("Think again?")
```

For example, `len(...)` is a *function*.
It accepts a string (or a variable which points to a string) as an input.
Such an input is known as a *parameter* or an *argument*.
This function then does its job, which is to count the letters inside its input.
Lastly it returns the result, which in this case is an integer.

`int(...)` is also a function. It happens to also accept one string as parameter,
and also return an integer as the result. But of course its job is different.
(By the way, `int(...)` is special that it can accept an optional second parameter
which is an integer to mean a "base". When such a base is absent,
it would assume you mean base=10, so `int("100")` will return a `100`.
But `int("100", 2)` would return a `4`, because the binary `100` is a decimal `4`.)

`input("...")` is a function that accepts one and only one string as input,
and returns another string as output. Its job happens to be interacting with you,
by showing the given message, waiting for and collecting your feedback.
Most other functions would just do their work silently.

`randint(..., ...)` is another function. It accepts two integer parameters,
does its job, and returns a new integer.
Besides, you may want to store a function's result into a variable, like this,
`times = randint(1, 3)`, so that you can use that result later, again and again,
rather than calling that function every time.
And it is also OK if you choose to not store the result, like the `type("hello")`.
In such case, the function still did its job, it is just the result is discarded.

`print(...)` is still a function, and a very flexible one.
It accepts zero or multiple parameters, regardless of their types.
It then does its job, which is showing content on screen.
Although not obvious, this function still returns a result.
It is just that its result will always be `None`, so we don't bother storing it.
You can confirm this by storing its result into a variable and print it later.

```python
    result = print("hello world")
    print(result)
```

There are many more functions available. We will identify them when we meet them.
Whenever a function is being used, they have the form of a function name,
followed by a pair of parentheses wrapping zero or more parameters.
For example, these are some more functions which you might not have seen before:

```python
    # You can print(...) each of the following example to see the function result
    abs(-2)  # Returns the absolute value of a number
    max([1, 5, 2, 9, 2])  # Accepts a list, and return the maximum item from it
    min([1, 5, 2, 9, 2])  # Accepts a list, and return the minimum item from it
    str(123)  # Convert something else to a string
```


What is a Function?
-------------------

So, what is a function? A **function** is a mini-program in itself.
It accepts zero or multiple **parameter** (or **argument**) as input,
does some work, and then returns the result which is known as a **return value**.

The idea is to implement some commonly or repeatedly needed task as a function.
After that, instead of repeatedly writing the same code with slight variations,
we can then use such well-tested, proven, reliable function with different inputs.

The user of a function is also known as a **caller**.
A caller **calls** a function, and receives its returned value.


How to define your own function?
--------------------------------

You can define your own function too. It is better explained by an example.
Let's build a function `divide()`,
and understand what is a function's **signature** and **body**.

```python
# The following things, in this exact order:
#
# * The keyword def,
# * the function name,
# * a pair of round parentheses enclosing zero or multiple parameters,
#   which are represented by their variable names,
# * and then a colon,
#
# together they define a function's "user manual" to the user.
# Such a definition is also known as a function's "signature".

def divide(divident, divisor):

    # Actual code of a function is known as a function's "body".
    # It is a code block, indented by one level.

    # The outside program which uses this function, will NOT know these part.
    # And they don't need to, as long as this funtion will do its job as planned.
    # The whole point of being a function, is to hide its implementation detail,
    # and only provide its meaningful signature and useful result to outside.
    # The content inside a function's body is considered as a function's
    # "implementation detail".

    # Here comes the actual implementation of this function.

    quotient = divident / divisor
        # Parameters defined in signature would automatically become variables,
        # with a value provided by the function caller.

    return quotient  # Keyword "return" exits this function,
        # and returns the content of whatever expression you asked it to return.
        # In this case, it returns the content of variable "quotient".

    print("You would NOT see this, because it will never be reached")
    # This means, you could put a return command in the middle of your function,
    # to make it exit early, skipping every program code after the "return".

    # You could also write a "return" without an explicit value,
    # then the return value will be None.
    # In particular, if your function ends without a return command at all,
    # it will still have a return value, which is None.
```

Run the program above, and you will see - nothing.
That is because you just define a function, but you haven't started using it.
Add the following lines into your program AFTER your function's definition,
and run the program again to see the effect.
(You may try to move the function usage lines BEFORE the function's definition,
and see what would happen.)

```python
    result = divide(12, 2)
    print(result)
    print(divide(9, 3))
    print(divide(result, 3))
```


Exercises A: Define functions
-----------------------------

* Can you write a function to accept a number as degree Celsius,
  and return a number as degree Fahrenheit? And another function for F-to-C?
  I can give you their conversion formula as below:

      F = (C × 9/5) + 32
      C = (F − 32) x 5/9

  Your first function would look something like this:

    ```python
        def celsius_to_fahrenheit(celsius):
            # You complete this part
            ...

        print(celsius_to_fahrenheit(0))  # Water freezes
        print(celsius_to_fahrenheit(100))  # Water boils

        # And you finish the other way of the conversion.
    ```

* Previously we wrote a program for this, this time let's write a function
  `is_leap_year(year)` to accept a year, and return a boolean accordingly.

  Note: This was one of the very first program you wrote in earlier chapter.
  At that time you probably use some `elif` inside your code. Now using function,
  you could use normal `if` and then terminate them with early return.

* Write a function `sum_to_n(n)` that accepts a number n as input parameter,
  and return the sum of the numbers 1+2+3+...+n.

* Write a function `total(sequence)` to return the sum of a given list.

* Write a function `average(sequence)` to return the average of a given list.
  Is its implementation much more straightforward,
  when we already have a `total(...)` function around?
  (Note: In fact, calculating the sum is such a popular need,
  that Python already provides a function for that: `sum(...)`.
  So you did not have to come up with a `total(...)`. :-) )

* Write a function `olympic_scores(sequence)` to accept an N-item integer list,
  which represents the score for an athlete given by N referees.
  The function would return the sum of each score,
  excluding the highest one and the lowest one.
  (For now, let's assume N won't be smaller than 3.)

* Write a function `is_prime(number)` to accept an integer as input,
  and returns a boolean of whether the input number is a prime number or not.


Exercise B: Write a program based on existing function
------------------------------------------------------

* We already have a `is_leap_year(year)` function.
  Write a program to find all leap years between 1599 to 2020.

* We already have a `is_prime(number)` function.
  Write a program (rather than a function) to find all prime numbers between 1 to 100.

  Comparing to how you would have to do it without a function, is it much easier,
  when we already have a reusable building block `is_prime(number)` this time?

  And, you may choose to organize such a new program to be yet another function,
  `find_all_prime(begin, end)`, in case you would need to reuse it at a later time.


When do we design a function in our program?
--------------------------------------------

We do not use function for the sake of using function.
We use function to help us organize our programs in a way to achieve better quality.
That is important because we will need bigger and bigger programs,
to solve bigger and bigger puzzles.

The following situations are strong signs to use functions to improve your program.


* DRY - Don't Repeat Yourself

You should still remember we once talked about an important DRY vs WET topic.
Function is a very effective tool to achieve DRY.

When you are writing bigger and bigger programs,
chances are you will sometimes realize that you need a similar behavior,
which you happened to already implement at elsewhere in the same program.
In such case, you should NOT copy-and-paste your existing code,
even though it is easier in the short-term.
Instead, you should rewrite that similar part into a function,
and then use and reuse that function in the 2 places.

This way, if there would be a bug in that function,
it would show up in every places that function is being used,
thus much easier to be noticed and triggered your investigation.
And then your investigation would locate the right place of such bug,
because there would be only one occurrence of that (due to DRY).
And your fix will also be automatically used by all callers using that function.
DRY won't end up in a situation that "I fixed it here but my program is still buggy,
turns out I forget to also fix it there".
Similarly, when you need to improve that function to add more behaviors,
you would also need to only do it once, and all your function's caller would benefit.


* A function is a layer separates WHAT and HOW

The signature of a function represents WHAT task it is designed to do,
and with WHAT input parameters the caller can adjust.
The body of such function contains HOW it would actually perform that task.
The HOW part is usually much more complicated than the WHAT part.
Therefore, by wrapping and hiding the complicated HOW part inside its body,
and only exposing the WHAT part in its signature,
a function expresses its intention in a concise way.

For this reason,
even if a behavior is not being used more than once (thus not about DRY),
we may still choose to write that HOW part as a function and put it elsewhere,
and then our main program can just call that function. Let's have an example.
Imagine we are writing a planner program, we may choose to start like this:

```python
year = input("Choose a year?")
if is_leap_year(year):
    days_in_year = 366
else:
    days_in_year = 365
display_a_full_year_calendar(days_in_year)

display_jan_calendar(31)
display_feb_calendar(28)
display_mar_calendar(31)
```

Did you see?
By NOT putting a dozen lines of the actual content of `is_leap_year(...)` at line #2,
the intention of this program becomes more clear, therefore it is easier to maintain.
We could even easily spot a bug at the second last line.


* Functions become building blocks to form a multi-layer system

When each function does its job, it becomes a building block for the bigger program.
This way, you can write your program to use as many different functions as you need,
so that you can enjoy their functionality, without needing to re-implement them.

And you should also aim to organize your entire program as a function,
so that it would become a bigger building block for its future callers.

Small blocks can also be combined together to form a larger block.
It is just like LEGO blocks. The more different shapes of small blocks you have,
the easier for you to assemble them to form a big project.

![LEGO blocks as a stacked pyramid](https://cdn.pixabay.com/photo/2015/03/22/17/58/brick-685015_960_720.jpg)


Exercise: 100 rooms
-------------------
> There are 100 rooms in your school building. Each room has a light turned on.
>
> * The 1st security guard patrols every room, and flips the light switch in it.
> * The 2nd security guard patrols every second room, and flips the light switch in it.
> * The 3rd security guard patrols every third room, and flips the light switch in it.
> * ...
> * The 100th security guard patrols every 100th room, and flips the light switch in it.
>
> Now, which rooms would still have its light remains on?

We solved this problem before, in the list chapter.
It was not easy, wasn't it? You can go back to check how you implemented it.

This time, let's see if we can do it with the help of function.
What if we organize our program in the following way? Will it be easier?

```python
rooms = [True] * 100
for guard in range(1, 100+1):
    patrol(rooms, guard)  # This function will flip rooms this guard visits
print(rooms)

def patrol(rooms, guard):
    pass  # This is a placeholder. You will need to implement this.
```

