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

The advantage of the "while True" style loop, is when you do not know the exit condition beforehand.
For example:

Exercise: "find the smallest x so that 1+2+3+4+...+x >= 100".
In such case, you can not easily write a loop as "while x < some_big_number:" because you don't know it.
So the proper way is to use the infinite loop, and break it when the running total meets the condition.
