How Variable and Assignment work?
---------------------------------

If you have already learned some algebra, the variable concept is nothing new.
Think variable as a sticky-note with a name, such as `yellow`, `blue`, etc.,
and you can write whatever content on it.
So that later you can use the name to refer to that note,
such as "let me pick up my `blue` note",
and read its content, "oh, it says I plan to play soccer today".

When you write something onto a note, you **assign** that thing to this variable.
Go test this program in the playground. You can do copy-and-paste to save some typing.
Read all the comments inside, and understand them.

```python
    age = 8  # Unlike algebra, you can use a word as a variable name
    grade = 3  # It is recommended you give your variable a meaningful name
    school = "Canyon View elementary school"
    x = 6  # You can still use short variable name if you wish
    y = 7

    # By the way, print(...) can actually show multiple things in the same line
    print("I was", age, "years old")
    print("I was in grade", grade, "of", school)

    # After variables are defined, they can then be used in expressions,
    # and the result of that expression can be assigned to yet another variable.
    result = x * y
    print("I learned", x, "*", y, "=", result)

    # It is also OK to assign a new result back to the same variable
    age = age + 1  # Now you are one year older
    grade = grade + 1  # So you are in next grade
    school = "View Ridge elementary school"

    print("I am now", age, "years old")
    print("I will be in grade", grade, "of", school)
    print("I still know", x, "*", y, "=", result)
```

By the way, if you ever wondered why the equal comparison operator
uses double equal signs `==` rather than just one `=`, now the reason is clear.
The single equal sign `=` is already used to represent the variable assignment.


How to choose good variable names, and avoiding reserved words
--------------------------------------------------------------

Now you know you can use almost any name for your variable,
let's understand what you can choose, and what you can not.

* Variable names can consist of upper or lower case alphabet characters
  (from `A` to `Z`, and from `a` to `z`), digits (from `0` to `9`),
  and underscore (the `_` character), BUT it must NOT start with digit.

```
    first_prize = "A computer"  # This is a valid variable name
    2nd_prize = "A pencil"  # This is not. If you try it by yourself, you will see:
            ^
Syntax Error: invalid syntax
```

* There is a concept of "reserved words" in Python (and many other programming language).
  Those are words that already have a special meaning, therefore been "reserved",
  and can not be used as variable names. So far we know some reserved words, such as `if`.
  In the future you will learn more.

```
    a = 123
    if = 456  # If you try this line, you will see:
       ^
Syntax Error: invalid syntax
```

> Interestingly, taking a close look into the error of the above 2 examples,
> you will notice the different position of that arrow `^` sign.
> In the first example, it points to (the end of) the variable name,
> that is the Python telling you "hey I don't think this thing is a variable".
> In the second example, it points to the equals mark, meaning
> "OK I understand the previous word `if` as you seemingly want me to check condition,
> but why do you mention an equals mark here?
> That is not how `if condition` supposed to look like".
>
> So this little example gives you an idea what a reserved word would mean for Python,
> and that's why we can not use them as variable names.

* Some other words, such as `print`, can be used as a variable name
  (unless you are using older version of Python), for example,
  Python won't complain if your program write this line `print = 123`.
  However it is still a bad idea because from now on,
  `print` becomes a variable in your program,
  and your program will never have a way to actually print anything to the screen.
  So, in general, do not reuse any existing names as a new variable name.

* Use a descriptive name for your variable,
  so that your programs can easily be understood.
  Compare the following 2 different programs, they both can run and give an answer,
  but which one reveals its intention clearly, thus is easier to spot its bug?

```
    a = 40
    b = 3
    c = a + b
    print(c)
```

```
    speed = 40
    time = 3
    distance = speed + time
    print(distance)
```

* Variable names are case-sensitive, which means for example
  `A = 1` and `a = 2` are 2 valid BUT DIFFERENT variables.
  Also, `age = 8` and `AGE = 9` and `Age = 10` are all different.
  It is not an error if you use both of them in your program,
  but that is a bad idea because it would be very difficult to remember
  which one you chose and for what purpose.

```
    age = 11  # my age
    Age = 6  # my brother's age
    print(age)
    print(Age)
    A = 1
    a = 2
    print(A)
    print(a)
    print("I am", Age, "years old")  # You see? It would be tricky to find bug in this line
    rabbit_age = 1
    print("My rabbit is", rabbit_age, "year old")  # This line looks much better, isn't it?
```
