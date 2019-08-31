In some earlier chapters, we learned strings and some of their operators.
In fact, there are many more useful things you can do with strings.


Multi-line Strings
------------------
We've seen single line strings, wrapped inside a pair of double-quotation marks,
like `"this"`, or inside a pair of single-quotation marks, like `'that'`.
There can also be multiple-line strings,
wrapped inside a pair of THREE double-or-single quotation marks.
Inside such string, you can even include normal single-or-double quotation marks.

```python
# Don't let the ending four quotation marks trick you.
# In such case, the actual paragraph will contain only one quotation mark.
paragraph = """Amy asks, "What are you doing, Becky?"
Becky replies, "I'm programming.""""
print("BEGIN" + paragraph + "THE END")

# You probably won't mind to have extra leading and ending new line
# so that your paragraph and your program look more tidy.
paragraph2 = '''
Amy is curious, "Is that fun?"
Becky smiles, "You bet!"
'''
print("BEGIN" + paragraph2 + "THE END")
```

Even though your program may not really need to use multi-line string,
you may use them during debugging, to "comment out" part of the codes.
Just make sure the starting triple quotation marks have same indentation level,
so that you effectively define a multi-line string inside your program,
it is just that your program won't actually use it.

```python
if True:
    print("hello ")
    """
    print("a ")
    print("b ")
    print("c ")
    """
    print("world ")

    # If that commended-out block happens to already contain """ inside,
    # you would have to switch your outer wrapper to use ''' instead.
```


Length and Indexing
-------------------

Given a string `s = "whatever content"`, you can know its length by `len(s)`.
Try wrap it inside a `print(...)` and run it.

A word typically consists of some characters.
But Python does not really have a type of character, so, precisely speaking,
a string can be considered as the combination of many 1-character-long strings.

Since each of those small string has its unique position,
we can use their position to locate them.
Pretty much like a table-of-content of a book uses the unique page numbers
to help you locate each chapter. This process is named **indexing**.
However, in computer world, we usually count things starting from 0,
known as **zero-based indexing**.
So, the first letter inside a string `s` can be accessed by `s[0]`,
the second letter is `s[1]`, etc..
And, for a 5-letter-long string "world", its last letter would be `s[4]`;
attempting `s[5]` would give you an error named "IndexError", and rightfully so.

    s = "world"
    print(s[3], s[1], s[2], s[4])  # What will you see?
    print(s[5])  # Try this

To access the last letter of a string variable `s` regardless of its length,
you could write it as `s[len(s) - 1]`. It would work, but there is a better way.
Python uses negative numbers for reverse indexing.
The last letter can be accessed by `s[-1]`, the second last letter is then `s[-2]`,
all the way to the n-th last letter as `n = len(s); s[-n]` or simply `s[-len(s)]`.

| w | o | r | l | d |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |
|-5 |-4 |-3 |-2 |-1 |

Exercise: Write a program to determine whether a string is a palindrome.
A palindrome is a word or a phrase that is the same whether you read it backward or forward,
for example, the word "refer".


Slices
------

The "slice" syntax is a handy way to refer to sub-parts of a string.
The slice `s[start:end]` is the elements beginning at `start`,
and extending up to but not including `end`.

Suppose we have `s = "Hello"`,

| H | e | l | l | o |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |
|-5 |-4 |-3 |-2 |-1 |

* s[1:4] is "ell" -- chars starting at index 1 and extending up to but not including index 4
* s[1:] is "ello" -- omitting either index defaults to the start or end of the string
* s[:2] is "He" -- omitting either index defaults to the start or end of the string
* s[:] is 'Hello' -- omitting both always gives us a copy of the whole thing
  (this is the pythonic way to copy such a sequence)
* s[1:100] is 'ello' -- an index that is too big is truncated down to the string length.
  (But again, we remember that it is not allowed to do s[100] to access the last letter.)

* s[:-3] is 'He' -- going up to but not including the last 3 chars.
* s[-3:] is 'llo' -- starting with the 3rd char from the end and extending to the end of the string.
* Notice the previous 2 examples.
  It is a neat truism of slices that for any index n, `s[:n] + s[n:] == s`.
  This works even for n negative or out of bounds. Or put another way s[:n] and s[n:] always partition the string into two string parts, conserving all the characters. As we'll see in the list section later, slices work with lists too.

Optional topic: There is one more trick for slices.
The syntax `s[start:end]` actually accepts a 3rd number, so it is full syntax is `s[start:end:step]`.
The step means how big each step would be, when choosing letters between start and end.
If it was not specified, the default value is 1, meaning each letter is wanted,
that's why `s[1:100]` gives you "ello".
But consider the following example, we use step of 2 to pick every other letter from a slice.

    s = "abcdefghijlmn"  # 14 letters here
    print(s[::2])  # So both the start and the end are absent,
                   # which means slice from the very beginning to the very end,
                   # i.e. the entire string,
                   # but then the step 2 means after choosing the 0-th letter "a",
                   # we would step to 0+2=2 position and pick letter "c", and so on.
    # The result would be "acegikm"

This trick is not used very often, so don't be frustrated if you feel it somewhat challenging.
Just know that there is such a thing, so that in future you can come back to here when you need it.


Methods
-------

Each string, despite of their value, comes with same set of methods,
which can do some specific operation on the string value, and then return a new string.
Just create a string variable `s` with any value you like,
and then `print(...)` the result of following methods.
You can even just create a string "whatever" and then call its method,
for example `print( "Hello".lower() )`.

Here are some of the most common string methods.

* `s.find('other')` -- searches for the given other string within s,
  and returns the first index where it begins or -1 if not found
* `"other" in s` -- This one is technically NOT a *method*, but we mention it here,
  because it behaves almost same as `s.find("other")` except it does not return an index.
  Instead it would return a boolean True when "other" can be found inside `s`.
  Also, the opposite of `"other" in s` can be either `not "other" in s`,
  or `"other" not in s`.
* `s.isalpha()` and `s.isdigit()` and `s.isspace()` etc.
  -- tests if all the string chars are in the various character classes
* `s.startswith('other')`, `s.endswith('other')`
  -- tests if the string starts or ends with the given other string
* `s.strip('unwanted letters')`
  -- returns a new string with those letters occurred inside 'unwanted letters'
  AND located at the start and end of `s` removed.
  `"banana".strip("ab")` produces `"nan"`. Notice the "a" in the middle would remain.
  As a convenient special case s.strip() (with no arguments) strip on all whitespace chars.
* `s.rstrip()` -- same as `s.strip()` but only do the striping at the right hand side
* `s.lstrip()` -- same as `s.strip()` but only do the striping at the left hand side

Exercise: Please implement each of the methods above in your own program to do the same effect.

There are more string methods below. You do not need to write your own implementation for them.

* `s.lower()`, `s.upper()` -- returns the lowercase or uppercase version of the string
* `s.capitalize()` -- returns the same string with the first letter in upper case,
   for example, "hello world".capitalize() would give you "Hello world"
* `s.title()` -- returns the same string with the first letter of each word in upper case,
   for example, "hello world".title() would give you "Hello World"
* `s.replace('old', 'new')`
  -- returns a string where all occurrences of 'old' have been replaced by 'new'

And the next 2 examples mention a new type named "list". We will have a chapter for *list* later.

* `s.split('delim')` -- returns a list of substrings separated by the given delimiter.
  `'aaa,bbb,ccc'.split(',')` produces `['aaa', 'bbb', 'ccc']`.

  Note that `"3==4".split("=")` and `"3==4".split("==")` generate different results.

  But, as a convenient special case, `s.split()` (with no arguments)
  splits on all whitespace chars, no matter how many whitespaces there are, so,

  ```python
  "hello       world".split()
  ```
  would still give you `['hello', 'world']`.

  By the way, whitespace includes normal space and the empty lines.

  ```python
  s = """

  hello

  world

  """
  print(s.split())  # Gives you ['hello', 'world']
  print(s.split(' '))  # Not what you would want
  ```
* `s.join(list)` -- opposite of split(),
  joins the elements in the given list together using the string as the delimiter.
  e.g. `'---'.join(['aaa', 'bbb', 'ccc'])` produces `"aaa---bbb---ccc"`


Strings are immutable
---------------------
Strings in Python are immutable.
That means you can not change some characters inside a string.

```python
s = "hello world"
s[0] = "H"  # This won't work
```

If you really want to change a string, the only way is to somehow build a new string.

```python
s = "hello world"
t = "H" + s[1:]
print(t)  # This is a new string
print(s)  # The original string is still here, unchanged
print(s == t)  # Gives you a False
```

