What is a List
--------------

In our real life, your teacher may give you a book list for you to read.
All your homework and after-school activities becomes your to-do list.
We also know what is a waiting list.

In Python, a list is a sequence of arbitrary objects. You define a list by
enclosing a comma-separated sequence of objects in square brackets.

```python
# This is a list
[1, 3, 5, 7, 9]

# You usually want to assign the list to a variable so that you can use it later
names = ["Amy", "Bob", "Cathy", "David", "Edward"]
print(names)

# They swim different laps.
# Note that the numbers do not have to be all in same type as integers.
laps = [6, 6.5, 5, 8.5, 4]

# In fact you can even mix different types inside a list,
# although it usually does not make much sense.
weird = [123, "abc", True, 9.8, None]
```


An empty list
-------------

Defining an empty list is straightforward.
But detecting an empty list can be eye-opening.

```python
things = []  # That is it. An empty list.

if things != []:  # This is technically the precise way to detect an empty list.
                  # But usually not what we want. Why? See next sample.
    print("You got some things, and they are", things)
else:
    print("You have nothing")

things = None
if things != []:  # Guess what will happen?
    print("You got some things, and they are", things)
else:
    print("You have nothing")

# Interestingly, an empty list (or a None, or an empty string, for that matter)
# works as if a False when being used as a condition expression.
# That is not really a surprise. Under the hood, computer uses only 2 numbers,
# 1 and 0, also known as binary, to represent True and False.
# So anything that means "nothing" is understandably a False.
things = []  # You can change it to None or empty string and run this sample again
if things:  # This is the recommended way to detect a list contains something
    print("You got some things, and they are", things)
else:
    print("You have nothing")

```


Length, Index and Slice
-----------------------

Similar to a string, we can have length, and use index and slice on a list.

```python
names = ["Amy", "Bob", "Cathy", "David", "Edward"]
# Can you guess all the output below? Run it and see if you guess right.
# Hint: Most of the examples below are derived from the String chapter.
print(len(names))
print(names[1])
print(names[-1])
print(names[1:4])
print(names[1:])
print(names[:2])
print(names[:])
print(names[100])  # What will happen here?
print(names[1:100])  # What will happen here?
print(names[:-3])
print(names[-3:])
print(names[::2])  # If you forgot it, go read Strings chapter, Slices section
print(names[::-1])  # Guess this?
```

Operations on lists
-------------------
Similar to a string, We can concatenate (`+`) and replicate (`*`) a list.
Equal (`==`) or non-equal (`!=`) would also work as expected.
Contain (`in`) is also very convenient.

```python
part1 = ["Amy", "Bob"]
part2 = ["Cathy", "David", "Edward"]
combined = part1 + part2
names = ["Amy", "Bob", "Cathy", "David", "Edward"]
print(combined == names)

# Lists are ordered
print(["Amy", "Bob"] == ["Bob", "Amy"])  # Gives you a False

silly = part1 * 3
print(silly)

print("David" in part2)
```

Also similar to string, lists can contain duplicate items.

```python
names = ["Amy", "Bob", "Cathy", "David", "Edward", "David"]
print(names.index("David"))  # This will give you the index of the first "David"
print(names.index("Coconutnut"))  # This will give you ValueError
```


Looping inside a list
---------------------
Both `while` loop and `for ... in ...` loop would work for a list.
The `for` loop is usually cleaner.

Exercise: Use `for` loop to find the largest number inside a list [2, 5, 3, 9, 4].
By the way, there is a helper `max([2, 5, 3, 9, 4])` that can do the same job.
And there is a helper `min([...])` to find the smallest number.

Exercise: How about finding the sum of all numbers in a list?
By the way, there is a helper `sum([2, 5, 3, 9, 4])` that can do the same job.


Lists can be nested
-------------------
We already said that a list can contain any types. That is, including another list.

```python
x = ['a', ['bb', ['ccc', 'ddd'], 'ee', 'ff'], 'g', ['hh', 'ii'], 'j']
print(x)
```

The object structure that x references is diagrammed below
(picture is borrowed from RealPython.com):

![nested list](https://files.realpython.com/media/t.08554d94a1e5.png)

```python
print(x[0], x[2], x[4])  # These items happen to be one-character long strings
print(x[1])  # This is a sublist
print(x[3])  # So is this

# To access items inside a sublist, simply append an additional index:
print(x[1])  # Got ['bb', ['ccc', 'ddd'], 'ee', 'ff']
print(x[1][0])  # Got 'bb'
print(x[1][1])  # Got ['ccc', 'ddd']
print(x[1][1][0])  # Got 'ccc'
```

All above work as expected. It might be worth to mention that all the operations
(such as `len(...)` or loops or `in`) only apply to the outer level list.

```python
print(len(x))  # Got 5
for i in x:
    print(i)  # It would NOT flatten each sublist
print('ddd' in x)  # Got False
print('ddd' in x[1])  # Got False
print('ddd' in x[1][1])  # Got True
```


Lists are mutable
-----------------
Unlike strings in Python, the lists are mutable.

You can modify an item.

```python
names = ["Amy", "Bob", "Cathy", "David", "Edward"]
names[1] = "Becky"  # Changing an item
print(names)  # The original list has been changed
```

You can add new item(s).

```python
names = ["Amy", "Bob", "Cathy", "David", "Edward"]
names.append("Frank")  # Append ONE ITEM at the end
print(names)

names.append(["George", "Harry"])  # But this one is probably not what you want
print(names)
names.extend(["Grace", "Helen"])  # You want this instead: extend with another list
print(names)
names.extend("Ivan")  # On the other hand, this won't work either,
                      # because string "Ivan" itself behaves as if a list of
                      # "I", "v", "a", "n"
print(names)

new_names = names + ["Irene"] + ["Jenny", "Karen"]  # This also works,
    # although it technically builds a new list, rather than changes the existing one.
names = new_names  # We could then decide to give up the old list,
                   # by using the same variable to point to the new list.
print(names)

names.insert(0, "Ada")  # Insert "Ada" to position 0,
                        # and everyone originally at or after position 0
                        # will be shifted towards the end for one place.
print(names)

names.insert(2, "Baron")  # You can insert to somewhere in the middle
print(names)

names.insert(100, "Zoe")  # Just so you know, it won't create "holes" in the list.
print(names)

names.insert(-1, "Yoda")  # You can use minus index too.
                          # Note: this will end up being the SECOND last one. Why?
print(names)
```

You can delete item(s) from a list.


```python
names = ["Amy", "Bob", "Cathy", "David", "Edward"]
names.pop(2)  # Delete item whose index is 2; You can also use: del names[2]
print(names)  # It will NOT form a "hole" inside the list. It simply shrinks.

names.remove("Bob")  # Remove an item same as "Bob".
                     # It will give you a ValueError if "Bob" doesn't exist.
                     # So it is same as names.pop( names.index("Bob") )
print(names)
```

You can also use slice to modify a list in a more flexible way, although less readable.

```python
names = ["Amy", "Bob", "Cathy", "David", "Edward"]
names[1:4] = ["Beethoven", "Chopin"]  # Replacing 3 items with 2 different ones
print(names)
names[1:3] = []  # Remove 2 items
print(names)
```

Exercise
--------
* Given a list of numbers, calculate their average.
* Given a list of numbers, calculate their sum, but excluding the maximum and minimum.
  (This is the way some Olympic games use to calculate how well an athlete performs.)
  And, let's call looping from the first item to its last item is looping one time.
  How many times does your program need to calculate the final result?
  What is the least amount of loops that your program would possibly need?
* Given a list of numbers, swap the maximum and minimum value inside a list.


Exercise: 100 rooms
-------------------
There are 100 rooms in your school building. Each room has a light turned on.

* The 1st security guard patrols every room, and flips the light switch in it.
* The 2nd security guard patrols every second room, and flips the light switch in it.
* The 3rd security guard patrols every third room, and flips the light switch in it.
* ...
* The 100th security guard patrols every 100th room, and flips the light switch in it.

Now, which rooms would still have its light remains on?

1. Please write a program to perform these process, and then find out the answer.

2. In fact, this puzzle can also be solved without the help of computer,
   if you can find out the pattern by yourself.
   Even if you haven't already found that pattern beforehand, at this point
   you can probably observe that pattern from the output of your previous program.
   Now, can you write another program to solve this puzzle based on that pattern?

3. Now compare your two different programs, and think about these questions:

* Which program is more readable (meaning, easier to be understood)? Why?
* Which program is more robust (meaning, less likely to have bug)? Why?
* If your answer to the above 2 questions are not the same program,
  what, if any, can you do to improve either of them to make it readable and robust?

There is no single correct answer to the 3rd question above.
Please discuss with your mentor about your thoughts.


Exercise: Search inside a sorted list
-------------------------------------
If we need to find out whether a specific number exists in an unordered list,
we have to loop through each item inside this list to see if it is what we want.
But what if the list is already sorted? We should be able to save many comparing.
Given a sorted list as [1, 2, 3, 6, 9, 11, 21, 23, 24, 32, 34, 35, 41],
write a program to detect whether a given number exists in such list.


Exercise: Sort a list
---------------------
Let's say there is a list as [3, 8, 9, 2, 5, 1, 4, 6, 0, 7].
Write a program to sort its items in ascending order, and the result will be a list.
You may build a new list, and you don't have to keep the original list unchanged.

Next exercise: If you haven't already, redo the previous exercise.
This time, the sort process need to happen inside the original list.
That means, you will need to swap those values until they are in order.

(When this book's writer was a kid, he learned programming and solved puzzles for fun.
Among them, there was only one real-world puzzle, asked by his school teachers.
That is, to sort the students' exam score at the end of each school year.
Certainly one of the way to let you know your learning and skills are really useful. :-) )

