If you have already learn some algebra, the variable concept is nothing new.
Think variable as a bucket with a name, and it can be filled with anything.
So that later you can use the name to refer to this bucket, and get its content.

When you put something into a bucket, you "assign" that thing to this variable.
Go test this program in the playground. You can do copy-and-paste to save some typing.
Read all the comments inside, and understand them.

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

By the way, if you ever wondered why the equal comparison operator
uses double equal signs `==` rathen than just one `=`, now the reason is clear.
The single equal sign `=` is already used to represent the variable assignment.

