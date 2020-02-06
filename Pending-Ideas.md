
Exercises

List:

* Return a list after removing specified elements.
  For example, given `L = [0, 11, 22, 33, 44, 55]`, and `to_be_removed = [11, 44]`,
  the result should be `[0, 22, 33, 55]`.
  (This can also be a good example to introduce list comprehension.)

* Return a list after removing specified elements' indexes.
  For example, given `L = [0, 11, 22, 33, 44, 55]`, and `to_be_removed = [1, 4]`,
  the result should be `[0, 22, 33, 55]`.
  (This can also be a good example to introduce list comprehension,
  and the built-in enumerate() function.)

* Sieve of Eratosthenes
  is an ancient algorithm for finding all prime numbers up to any given limit.
  ![Sieve of Eratosthenes](https://upload.wikimedia.org/wikipedia/commons/b/b9/Sieve_of_Eratosthenes_animation.gif)
  Can you implement it as `def primes(upper_bound)` to return a list of primes?
  This is [a detailed description of Sieve Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes).
  After you finish this, you can time its running time for a given upper_bound N,
  and compare it with same N but using `is_prime(i)` in a for loop.

* Medium: Check whether a list contains a sublist.

* Difficult: Check whether two lists are circularly identical.

* Write a function that takes two lists and returns True if they have at least one common member.
  (This could be easily done with set or dict.)

Dict/List:

* Get the frequency of the elements in a list.

Dict/Set:

* Write a program (function) to remove duplicates from a list.

Dict/Files:

* Word Counts




Modules
-------

You can group one or many of your helper functions into one file,
such file will then become a module.
Later your another new program can use functions from such module,
by using the `import` statement.

There are 3 ways to import a module.

* `import ...`
* `from ... import ...`
* `from ... import ... as ...`



Dictionaries
------------
Game: Code encryption/decryption by naive conversion.



Game: Guess a word
------------------

```
['?', '?', '?', '?', '?']  Chances left: 9
Guess a letter or the whole word: a

['a', '?', '?', '?', '?']  Chances left: 8
Guess a letter or the whole word: e

['a', '?', '?', '?', 'e']  Chances left: 7
Guess a letter or the whole word: i

['a', '?', '?', '?', 'e']  Chances left: 6
Guess a letter or the whole word: p

['a', 'p', 'p', '?', 'e']  Chances left: 5
Guess a letter or the whole word: apple

You won!
```

Prerequisite: List, random. Would be better if we can read words from a large file.


Turtle Graphics
---------------

Learning Turtle Drawing. See page 72 of "Coding Projects in Python".

Game: Snake (i.e. Caterpillar, page 158, "Coding Projects in Python".


Tkinter
-------
TBD: Is it really useful?

Game: Find card pairs (i.e. Matchmaker, page 180, "Coding Projects in Python".
(But this could also be done without tkinter. For example, we can do it in HTML.)

Game: Egg Catcher. Page 190, "Coding Projects in Python".

