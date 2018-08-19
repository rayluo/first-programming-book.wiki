The `while` statement
---------------------

Now it is time to teach your program to repeat some work in a loop,
based on some conditions. We use the `while` statement.

Let's learn it from an example. The following program works like a countdown timer.

```python
count = 3
while count > 0:
    print(count)
    count = count - 1
print("Go!")
```

Go test it. And try to understand how it works.

So the syntax of `while` statement looks and works like this:

```python
while condition:  # In this line, Python will check that condition and see if it is True
    # If the condition is True, the following content inside the while loop will be run
    do_something
    # When all contents inside the loop has run once, the flow will go back to the "while";
    # and if the condition is still True, the process above will repeat.
# Until at some time, the condition becomes False, then the loop content will NOT be run,
# and the program goes directly to the next line OUTSIDE of the while loop.
do_this_after_the_loop
```


What could go wrong?
--------------------

When using loops, you could make some mistake and unintentionally program an infinite loop.
Imagine that you incorrectly wrote the condition in previous example as `while count < 10`,
in such case that condition would always be True. So when you run your program,
it would print these on screen:

```
3
2
1
0
-1
-2
-3
...
```

Note that a computer works very fast. It can run hundreds of lines of code in seconds.
Sometimes it works so fast that it would be busy preparing thousands of lines to be showed,
so busy that your computer becomes unresponsive (because you told it to concentrate on the loop),
and during that period you may or may not actually see any output on screen.
In such case, you would probably need forcefully close your program, say,
by closing the browser tab which is busy running your program in the playground.

Another error is that you could accidentally forget the entire `count = count - 1` line,
in such case the variable "count" would always remain 3 thus always meet the condition `count > 0`.
In either case, when you run your program, the output would become:

```
3
3
3
3
3
...
```

Again, this could make your computer become unresponsive and you would have to shut down the tab.

Don't worry though. This kind of infinite loop error itself will not damage your computer.
Here you just need to have a mindset "computers are very fast;
if my program runs for too long without generating output,
I might have an infinite loop error somewhere, and I need to debug".


`while True` and `break`
------------------------
Since the condition part can actually be any boolean expression,
and the boolean value `True` itself can be considered as a boolean expression
whose result is always, well, `True`, so sometimes we can write an "infinite loop"
and only "break" it later inside the loop.
Let's see how we rewrite the previous countdown example in this "infinite loop" style.

```python
count = 3
while True:  # Note this condition is ALWAYS True, so this seems like an infinite loop
    # But we do the real condition check here
    if count <= 0:  # This is the opposite of the `counter > 0` in example 1
        # Well if we are in this line, that means the counter has reached zero
        break  # The "break" command tells Python to exit the current loop
    # Well if we reach this line, that means the previous "if" condition was not met, so
    print(count)
    count = count - 1
# If and only if that "break" inside the loop was run, your program will reach to this line
print("Go!")
```

This example works exactly the same as the first example, because those `if count <= 0: break`
part is also exactly how Python actually handles the `while count > 0` part in the first example.
But obviously the "while True" example becomes longer, even if we remove all the comments.
Not only that, now you have one more potential bug to worry: if you happen to forget the `break` part,
your program becomes an infinite loop. So, "what is the point to use this style?", you may ask.

The answer is sometimes we want the flexibility from the `while True` and `if condition: break` loop.

* You could choose to put the `if condition: break` part at anywhere inside the loop,
  rather than at the beginning.
  That being said, it is better if you can manage to put the condition at the `while` and avoid `break`.

Exercise: "find the smallest x so that 1+2+3+4+...+x >= 100".
In this case, you can not write a loop as `while x < some_big_number` because you don't know that number,
so you may choose to use `while True` and then do your `if condition: break` later within the loop.
On the other hand, you can figure out you could use total as the condition in the `while`.
Go try it by yourself, and then you can compare your 2 solutions. Which one do you like more?

* In some other cases, you really won't know the condition before hand,
  so the `while True` and `if condition: break` pattern may seem inevitable.

Example: Let's write an echo program. It will receive whatever you type, and repeat it,
until you type a secret word to tell it to stop.

Before we actually start to write that program, let's learn a new tool first.
There is a way to let Python to show a message on the screen, wait for you to type something,
and then receive your input (which is treated as a string), and then give that string to your program.

```python
name = input("What is your name?")
print("Hello", name)
```

So we can now write our echo program like this:

```python
while True:  # Because we won't know when to stop
    thing = input("Please type something")
    print(thing)  # If you want, you can try print(type(thing)) too
    if thing == "bye":  # So the "bye" is that magic exit word
        break
print("The End")
```

However, there is still a way to avoid using the
`while True` and `if condition: break` style. See the following program.

```python
thing = "any initial content, as long as not the magic exit word"
while thing != "bye":  # So the "bye" is the magic exit word
    thing = input("Please type something")
    print(thing)  # If you want, you can try print(type(thing)) too
print("The End")
```

I would like the second approach better.
Now at least you have learned both styles.


More on input("..."), and learn int("...")
------------------------------------------
Let's try to learn something right from a sample program.

```python
answer = input("What is your age?")
print("Oh you are", answer, "years old now")

# One thing though, even though you type a digit,
# input(...) still treats it as a string and returns it as a string
print(type(answer))

# So what if you want to do some calculation with it?
# The following line won't work. Go try it and see what will happen:
print("So next year you will be", answer + 1, "years old")

# Luckily, there is another new tool, int(a_string),
# which can turn a string into an integer, if possible.
age = int(answer)
print("So next year you will be", age + 1, "years old")

# By the way, attempting int("non-digit letter") will usually give you an error,
# and rightfully so.
int("non-digit letter")
```


random
------
Another fun feature is to generate random numbers.
There are some more concepts here, but for now,
let's just say it requires you to write this line once,
ideally at the very beginning of your program:
When you 
```python
import random
```

And then you can use the following line as many times as you want:

```python
x = random.randint(1, 5)  # It will generate a random number x, such that 1 <= x <= 5
print(x)
# Of course, you can try different range numbers as input and it will do its job
```

Exercise: Guess my number
-------------------------

Now you have learned enough to write a fun program.
Your computer (i.e. your program) will generate a random number between 1 and 100.
You will make a guess, your program will tell you either "too big" or "too small",
until you eventually guess it correctly.

After you get your program working, let's polish it a little bit. Here are some ideas.

* Let your program introduce the game to its player. Print something like
  "Now I have prepared a number between 1 to 100. Go ahead to guess it."
* During each guess, if the user accidentally input a number out of the overall range,
  let your program to remind him/her "The number is within the range 1 to 100".
* If the player failed to identify the number in, say, 10 attempts,
  your program discloses the number and ends the game.


DRY and WET
-----------

Now, imagine a 1st grader is eager to try out your game,
but he is not yet good at numbers with that large range.
Can you modify your program to operate in a smaller range, say, from 1 to 20?

Now pause here, run and test your program.

How many occurrences of `100` are in your program that need to be changed to `20`?
Did/could you accidentally leave out a place or two?
Why caused such problem or risk? How to avoid that in the future?

---

The truth is, if your program contains multiple occurrences of same content,
and later you have a need to adjust all of them, you risk forgetting some of them.
The solution is to organize your program so that it does NOT repeat your code in the first place.
This is a very important rule: **Don't Repeat Yourself (DRY)**.

If your program is not DRY, then it is a WET one, which is bad.
WET stands for either "write everything twice", "we enjoy typing" or "waste everyone's time".

In our Guess-My-Number, the fix to the WET number limit is simple, use a variable will DRY it.
Later you will see other forms of WET program and learn different way to make them DRY.
Nonetheless, the important takeaway today is: WET is bad, let's be DRY.


Exercise 2: Guess Your Number
-----------------------------
Just for fun, now you can write another program to do the other way around:
to guess a number chosen by you.


More Exercises
--------------
* Write a program that asks the user for a number n and prints the sum of the numbers 1 to n.
  (You can try to solve it in 2 different ways, with and without a loop.)
* Modify the previous program such that only multiples of three or five are considered in the sum,
  e.g. 3, 5, 6, 9, 10, 12, 15 for n=17
* Write a program that prints a multiplication table for numbers up to 9
* Write a program to determine the number you input is a prime number or not.
* Write a program that prints the first 100 Fibonacci numbers.
  The first two Fibonacci numbers are 1 and 1.
  The `n+1`-st Fibonacci number can be computed by adding the n-th and the `n-1`-th Fibonacci number.
  The first few are therefore 1, 1, 1+1=2, 1+2=3, 2+3=5, 3+5=8.
