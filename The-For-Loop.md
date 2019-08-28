The `for ... in ...` loop
-------------------------

Previously we already learned [[The While Loop]]. It usually looks like this:

```python
while condition:
    do_something
```

or this:

```python
while True:
    do_something
    if condition:
        break
```

It is very flexible because the condition can really be anything,
and you can put your own `break` at anywhere you like.

But sometimes we just need a convenient way to loop through an existing sequence,
then this while loop pattern is too long to write, and prone to off-by-1 error:
```python
pointer = 0
length = 12
while pointer < length:
    do_something
    pointer = pointer + 1

# You should feel nervous about this kind of program, because it is error-prone.
```

See a real example here. Can you debug it?

```python
# We want to count how many "e" are inside a given sentence
sentence = "the quick brown fox jumps over a lazy dog"
length = len(sentence)
e_counter = 0
i = 1
while i <= length + 1:
    # print(sentence[i])  # You could add this to debug
    if sentence[i] == "e":
        e_counter = e_counter + 1
print(e_counter)
```

Pause here, and debug it.

Hint for debug: check the ending condition i.e. the length,
the pointer starting value, and the loop repeater.

Introducing the `for ... in ...` loop.

```python
# We want to count how many "e" are inside a given sentence
sentence = "the quick brown fox jumps over a lazy dog"
e_counter = 0
for letter in sentence:
    # print(letter)  # You could add this to better understand what is going on
    if letter == "e":
        e_counter = e_counter + 1
print(e_counter)

# Appreciate how the previous 3 bugs are not even possible in the new For loop!
```


The `break` and `continue`
--------------------------
In a for loop, we can still have a `break` statement, which exits the entire loop.
That is same as what it does in a while loop.

This can be handy if our previous example is to
"find whether there is at least one E inside a sentence".
Can you modify the previous program to do that?

There is also a `continue` statement.
It will skip the rest of the current round and begin the next round of the loop.
(The while loop also has a `continue`, by the way).

Let's say we want to count how matter letters are inside a sentence,
and also how many "e".

```python
# We want to count how many letters and "e" are inside a given sentence
sentence = "the quick brown fox jumps over a lazy dog"
letters = 0
e = 0
for letter in sentence:
    if letter == " ":
        continue  # Skip the following part of this round, continue with next letter
    letters += 1  # This is a shorter way to write letters = letters + 1
    if letter == "e":
        e += 1
print(letters, e)
```


The `range(...)` tool
---------------------
Sometimes we are not looping through an existing string, we just want to loop 5 times.
There is still a way to use `for ... in ...` loop rather than `while ...` loop.

A new tool `range(N)` can be used to represent "I want a counter to count N times".

```python
for i in range(5):
    print("Hooray!")  # You said 5 times, so you will have 5 hooray.
    print(i)  # If you look into the counter, it is actually from 0 to 4.
```

You can also use a different form, `range(start, stop)`,
which gives you a counter ranging from `start <= counter < stop`.

```python
for i in range(2, 5):
    print(i)  # You will have 2, 3, 4
    print("Hooray!")  # So you will have 5-2=3 times of hooray
```

There is even a 3rd way, `range(start, stop, step)`,
which gives you a counter ranging from `start <= counter < stop`,
but count by `step`.

```python
for i in range(1, 10, 2):
    print(i)  # You will see all single digit odd numbers
```

`step` can also be negative, and `stop` would be smaller than `start`.


Your change to looping variable won't affect a `for` loop
---------------------------------------------------------

There is another subtle difference between a `for` loop and a `while` loop.
In a `for` loop, your change to looping variable won't affect how the loop performs.

Let's take a closer look into how a `for` loop compares to a `while` loop, and what it actually does.

| A `while` loop              | A `for` loop          | What the `for` loop does, described in plain-English |
| ---------------             | ------------          | ---------------------------------------------------- |
| `i = 0`                     | `for i in range(10):` | Let `i` starts with the FIRST item in this range |
| `while i < 10:              |                       | And loop until we finish ALL items in that range |
| <pre>    do_something</pre> | <pre>    do_something</pre> | Do something |
| <pre>    i = i + 1</pre>    |                       | Ignore `i`'s current value, and let it be THE NEXT item in the range |

The difference becomes obvious when the `do_something` part happens to attemp to change the looping variable `i` itself.
You can run and compare the following 2 programs. This one:

```python
i = 0
while i < 10:
    # Let's say the do_something part was actually programmed this way
    i = i * 2
    print(i)

    i = i + 1

# Is it clear in a glance that how many times this program will loop?
# What will its outcome be?
```

And this one:

```python
for i in range(10):
    # Let's say the do_something part was actually programmed this way
    i = i * 2
    print(i)
# It is much easier to understand this program,
# it prints 10 sequential even numbers starting from zero.
```

To summarize, the `while` loop is more flexible and can be needed at times,
but in most usual cases, we want our program to be more understandable,
more predictable, less magic, and less bug. So, go with `for` loop whenever you can.


Exercise
--------

* With such a clean structure, you can now write one `for` loop inside another
  (which is also known as "nested loops") in a cleaner way than nested `while` loop.
  Write a program that prints a multiplication table from 1x1 to 9x9.

* Water Schedule.  In order to remind a student to drink water frequently,
  please write a program to print a series of timing that would be the water time.

  ```
    # Your program should output:

    9:00
    9;15
    9:30
    9:45
    10:00
    10:15
    10:30
    10:45
    ... all the way to ...
    20:30
    20:45
  ```

* Basically you can redo all the exercises in chapter [[The While Loop]].

