Operators by Types
------------------

You can use operators to connect values of suitable types.
It forms an expression, and the result will usually be in the same type, but not always.
You can use `print(...)` and `print(type(...))` to wrap an expression, in our
[online playground](https://trinket.io/embed/python3/c636463f9a),
so that you can see their results.


Numbers and their operators
---------------------------

The following expressions are operations for number types.
Please try `print(...)` and `print(type(...))` on them (except those comments).

    1 + 2
    4 - 3
    5 * 6  # Comment: multiplication uses `*` rather than `×`
    10 / 2  # Comment: division uses `/` rather than `÷`
    10 / 3
    2 ** 3  # Comment: this is the exponent operator, means 2*2*2

Others should be straightforward. Let's take a close look on the division expressions.
Noticeably, `print(10 / 3)` will give you a `3.3333333333333335` (which is close enough),
and obviously that result's type is a `float`, not an `integer`.
Similarly, `print(10 / 2)` gives you a `5.0`,
and that ".0" suffix also hints that it is a float type.

Sometimes, your program wants "the largest integer which is no larger than 10/3",
then you can use a "floor division" operator, `//`. Think "floor" as "lower value".

```python
print(10 / 3)         # Comment: this line will show a 3.3333333...
print(type(10 / 3))   # Comment: this line will show the type is float
print(10 // 3)        # Comment: this line will show a 3
print(type(10 // 3))  # Comment: this line will show the type is integer
```

Of course, you can use parentheses to change the calculation order, same as algebra.
It is just that in an expression we use only round brackets `(` and `)`,
but never square or curly brackets `[`, `]`, `{`, `}`.

    1 + 2 * 3
    (1 + 2) * 3
    ((1 + 2) * 3 + 4) * 5

There is another special operator which does not show up in your arithmetic class.
The **modulus** operator works on integers
and yields the remainder when the first operand is divided by the second.
In Python, the modulus operator is a percent sign (%).

```python
print(10 % 3)  # The result will be 1
```


Strings and their operators
---------------------------

For strings, suitable operations are different.
Intuitively, you can still use "+" for strings.
Interestingly, `*` also works in Python language, which can sometimes be useful.
But string does not have `-` subtraction nor `/` division.

    "hello" + " " + "world"
    "hello? anybody hear me? " * 3


Comparison operators and Boolean Type
-------------------------------------

There are another set of operators used to compare 2 same-type values.

    == (equal to. It is worth to emphasize that it needs 2 equal signs here.)
    != (not equal)
    > (greater than)
    < (less than)
    >= (greater than OR equal to)
    <= (less than OR equal to)

They form logical expressions, which will result in one of two special values,
either `True` or `False`. The 2 values might look like a string, but they are not,
because they are NOT inside quotation mark such as `"True"` or `'False'`.
These 2 special values are named "boolean".

Note that, `print(True)` and `print("True")` display exactly the same on screen.
Yet again, our friend `type(...)` comes to rescue. Try this:

```python
print(True)
print(type(True))
print("True")
print(type("True"))
print(True == "True")  # The result will be a boolean value False
```

Knowing what boolean is, now let's look into some real world boolean example.
The following logical expressions all give you a `True`:

```python
print(4 == 1 + 3)
print(5 != 6)
print(7 < 8)
print(7 <= 8)
print(8 <= 8)
```

Comparison between Strings
--------------------------

Interestingly, string types also support comparison.
They are compared lexicographically, also known as "dictionary order". Try it out.

```python
print("a" < "b")
print("aaa" < "aab")
print("A" < "a")
print("apple" < "b")
print("B" < "apple")
```

`and`, `or`, `not`
------------------

You can also use `and`, `or`, `not` to connect multiple logical expressions into one:

```python
print(1 < 2 and "a" != "b")
print(1 == 0 or 3 > 2)
print(not (1 > 2))
```

You can even chain unlimited amount of boolean expressions:

```python
print(1 < 2 and 5 > 4 and 7 < 8)
print("a" == "b" or 3 > 4 or 1 < 2)
```

Have you figured out the result value of the expressions above? Go check it in
[online playground](https://trinket.io/embed/python3/c636463f9a).


Order of Operations
-------------------

This is the order of different operators when they show up in same expression,
from the highest to the lowest.

    1. exponents (`**`)
    2. multiplication, division
    3. addition, subtraction
    4. all comparison operators: <, <=, >, >=, !=, ==
    5. `not` operator
    6. `and` operator
    7. `or` operator

Now, you can know the result of this expression:

```python
print(1 == 2 or 3 < 4 and not 5 > 6)
```

And the order can be changed by using brackets pairs `(` and `)`.
Sometimes you want to add brackets `(` and `)` to make it more clear,
even when you don't have to. This is the same long expression as the previous one:

```python
print(1 == 2 or (3 < 4 and (not 5 > 6)))
```

