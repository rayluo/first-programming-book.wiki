Concept of Test
---------------

By now, you understand that the point of using functions,
is to let them become many reusable and reliable building blocks,
for us to combine them and then write our bigger programs more easily.

But those building blocks won't be as useful, if they are themselves buggy.
We need to have ways to fully test our functions,
so that we can have high confidence on their quality.

Each test consists of a specific input, so that we would expect a matching output.
If the actual output is not expected, we will know something went wrong.
Such a combination of input, action, and its output, are known as a **test case**.

Testing is a huge topic on its own.
Professional programmers invent many ways to organize their test cases.
The takeaway here is to build a mindset of "test is important; we need to test".
In this chapter, we are just going to show you a small subset,
to help you form a habit for testing.


Test by `assert`
----------------

In the trapezoid example, we wrote our first test case already.

```python
def trapezoid_area(top, bottom, height):
    return (top + bottom) * height / 2

# This is a test case
area = trapezoid_area(3, 5, 10)
if area != 40:
    print("Something went wrong. It is supposed to be 40")
# If you see no error message, the test passes.
# No news is good news. :-)
```

It can be written in a more concise way:

```python
# The first part after "assert" is a whatever boolean condition.
# The second part is an error message, which is optional.
assert trapezoid_area(3, 5, 10) == 40, "Something went wrong"
# If a test case failed, your program automatically exit right here.
# And the rest of your program after this line would NOT be run.

# Omitting the error message
assert trapezoid_area(3, 5, 10) == 40
```

Now you can write many test cases, in an easy and  meaningful way.
If any of them fails, you found a bug;
if all of them (eventually) pass, you are confident your function works as expected.
Even better, if you later change your function's implementation
(to add a new feature, or to fix a newly found bug, etc.),
you can re-run all the existing test cases,
so that you will know whether you accidentally make it worse.

```python
def is_prime(number):
    # Go copy your previous implementation to here

# Can your implementation pass all these meaningful tests?
assert is_prime(3), "3 should be a prime. Duh."
assert is_prime(5), "This should be a prime. Duh."
assert is_prime(8) is not True, "Even numbers should not be prime. We test with 8."
assert is_prime(2), "Except 2, which is an even number but should still be a prime"
assert not is_prime(1), """Corner case.
    By defition it is not prime, https://primes.utm.edu/notes/faq/one.html
    but our implementation might behave otherwise."""
assert not is_prime(0), "If you see this message, you were doing it wrong."
assert not is_prime(-1), "Gotcha!"
```

Now you get the idea. A normal program does not have a standardized input/output,
so your early-day programs did not necessarily come with enough test cases.
But a function has well-defined input and output, so we can assert them.
**The quality of good software comes from good design and good implementation,
but is assured by frequently running plenty of test cases.**

Some programmers even write test cases right after they decide a function's signature,
but BEFORE they start writing the function's body.
Those tests would all fail initially (because the function was not yet implemented),
and they will implement the function, perhaps little-by-little,
then re-run tests, to see more and more test cases being passed.
Such programming habit is known as **Test-Driven Development (TDD)**.
You do not have to do TDD (meaning write test cases BEFORE implementation),
but at least you should provide these test cases afterwards to include:

* A test case of normal situation, also known as a "happy path"
* One or more test cases to cover the corner cases that you can think of,
  such as some possible "off-by-1" error, or edge case like input is `0`,
  empty, negative, etc..


Exercise:

* If you haven't already, go implement and then test your `is_prime(...)`.
* If you haven't already, go implement and then test your `is_leap_year(...)`.
* If you haven't already, go implement and then test your `olympic_scores(...)`.
* Discuss with your mentor about your test cases,
  to see whether you cover most of the possible errors.


Test by `doctest`
-----------------

Python provides a test mechanism, named `doctest`.
It allows you to put test cases inside the **docstring**,
which would always stick with your function anyway,
so your function never separates with its test cases.

Just wrap your program with an extra "header" and "footer". See the following pattern.

```python
# You need this line
import doctest

def is_prime(number):
  """This function will determine whether the input is a prime.

  It will return True when the input is a prime, or False otherwise.

  Here comes some examples.

  5 and 7 should be a prime. Duh.
  >>> is_prime(5)
  True
  >>> is_prime(7)
  True

  Even numbers should not be prime. We test with 4.
  >>> is_prime(4)
  False

  2 is an even number but it should still be a prime.
  >>> is_prime(2)
  True
  """
  return number > 2  # Oops, a questionable implementation

print(is_prime(100))

# You need these lines
if __name__ == "__main__":
  doctest.testmod()
```

Each test case (now inside *docstring*) follows the format, demonstrated below:

```python
def is_prime(number):
    """This function will determine whether the input is a prime.

    Test case starts with same indentation as the beginning of this docstring,
    followed by three greater-signs and exactly one space,
    and then the function call.
    The expected result would be at the immediate next line, with same indentation.

    >>> is_prime(124)
    False

    If the test function call contains too many parameters for one line,
    you can split it into multiple lines,
    but all the subsequent lines must start with triple dots and AT LEAST one space.

    >>> func(
    ...     126
    ... )
    False
    """
```

Comparing to the `assert` approach, this `doctest` approach need you to type more,
because it is mean to have your test cases to double as a well-documented examples.
It is still a good deal to make one effort to achieve two good outcomes. :-)

Another benefit is that, like most professional test solutions,
`doctest` will also run ALL your test cases in one run,
unlike the picky `assert` which stops at the first test failure.

You can freely decide which approach you would prefer.


Exercise:

* Pick at least one of your function, and write some `doctest` style test cases.


Summary
-------

Whenever a task (or a smaller task of a task - a.k.a. a "sub-task")
can be represented as "given some input, do some work and produce an output",
you know it is a good chance to implement it as a function.
Besides of the aforementioned
[benefits of DRY, separation between WHAT and HOW, and being reusable](Function#when-do-we-design-a-function-in-our-program),
this also allows a function to become a smallest yet self-contained **unit**,
which has an **interface** for it to be fully tested.
Such kind of test activity is also known as **unit-test** (or "unit-testing").

From now on, you are expected to:

* You organize the smaller parts of your program as functions.
* You may also wrap the major part of your entire program to be a function.
* You are expected to also provide one or more unit test cases,
  for each of your function,
  regardless of how you write them (`assert` or `doctest` or whatever).

