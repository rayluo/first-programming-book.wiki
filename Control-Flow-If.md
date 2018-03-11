The `if` statement
------------------

Now it is time to teach your program to change its "flow" based on some conditions.
We use "if" statement.

    book = 25  # You can change this value later and run your program again
    if book > 24:
        print("I read more than 2 dozens books in summer.")
        print("I enjoy them.")
    print("No matter how many books I read, I enjoy my summer.")

Run it in playground.
Try to change the "book" to any number no larger than 24, and run it again.

You can optionally add an "else" statement to your program:

    book = 25  # You can change this value and run your program again
    if book > 24:
        print("I read more than 2 dozens books in summer.")
        print("I enjoy them.")
    else:
        print("I did not read more than 2 dozens books in summer.")
        print("But that is fine.")
    print("No matter how many books I read, I enjoy my summer.")

So, here is the usual format of "if" (and "format" is the fancy way to say rule):

    if <one space> <a condition> <a colon>
        <four spaces> <any command which will run only when condition is True>
        <four spaces> <more command which will run only when condition is True>
        ...
    else:
        <four spaces> <any command which will run only when condition is False>
        <four spaces> <more command which will run only when condition is False>
        ...
    <other commands which is NOT part of the if...else statement>

You can also write an if...else inside another "if" or "else":

    book = 25  # You can change this value and run your program again
    if book > 24:
        print("I read more than 2 dozens books in summer.")
    else:
        if book > 12:
            print("I read more than 1 dozen books")
        else:
            if book > 2:
                print("I read some books")
            else:
                print("I read no more than 2 books")
    print("No matter how many books I read, I enjoy my summer.")

It is better to write the previous program in "elif", to avoid excess indent:

    book = 25  # You can change this value and run your program again
    if book > 24:
        print("I read more than 2 dozens books in summer.")
    elif book > 12:
        print("I read more than 1 dozen books")
    elif book > 2:
        print("I read some books")
    else:
        print("I read no more than 2 books")
    print("No matter how many books I read, I enjoy my summer.")

Now, as an exercise, can you modify the program to say proper sentence
when you read one book and when you read no book at all?


Exercise: Determine leap year
-----------------------------

You have been reading, typing or copy-and-pasting programs so far.
Now you get a chance to actually write a program on your own. Feeling exciting?

Here is the leap year challenge.
Basically, our calendar is designed to have 97 leap years in every 400 years.
So they define a rule to determine whether any given year is leap year or not:
"Leap years occur mostly every 4 years, but every 100 years we skip a leap year
unless the year is divisible by 400."

![Leap Year](https://upload.wikimedia.org/wikipedia/en/1/10/Leap_Centuries.jpg)

Now, can you translate the rules above into a program?

Hint: to determine whether a number Y is divisible by another number X,
you can use the modulus operator `%` which we learn from the
chapter [[Variable and Assignment]], and check whether Y % X equals zero.

Your program will go like this. Please replace those `...` with real commands.

    y = 2018
    if y % ... :
        print("this is a ... year")
    elif ...:
        print("this is a ... year")
    elif ...:
        ...
    ...

