Fizz Bizz Test
--------------

The "Fizz-Bizz test" is an interview question
designed to help filter out the 99.5% of programming job candidates.

> Write a program that prints the numbers from 1 to 100.
> But for multiples of three print “Fizz” instead of the number
> and for the multiples of five print “Buzz”.
> For numbers which are multiples of both three and five print “FizzBuzz”.

You can try to come up with more than one implementation,
compare their pros and cons, and then discuss with your mentor.



Sieve of Eratosthenes
---------------------
"Sieve of Eratosthenes"
is an ancient algorithm for finding all prime numbers up to any given limit.

You can try to understand how it works from this animation.
![Sieve of Eratosthenes](https://upload.wikimedia.org/wikipedia/commons/b/b9/Sieve_of_Eratosthenes_animation.gif)

If you already feel you know how it works, you can go ahead and
implement a `def find_all_primes(upper_bound)` to return a list of primes.

If you need more detailed description, that is totally fine.  This is
[a detailed example](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes#Example).

Extra fun:
After you finish this, you can time its running time for a given `upper_bound` N,
and compare it with same N but using `is_prime(i)` in a for loop.
To time a part of your program, you can use the help of `time()`, like this.

```python
import time
# time.time() will return the time in seconds since the Epoch i.e. 1970-1-1 0:0:0

def find_all_primes(upper_bound):
    """My super cool implementation"""
    # Not yet implemented

t1 = time.time()  # Now t1 stores the time when your program runs this line
find_all_primes(100)
t2 = time.time()
print(t2 - t1, "seconds elapsed")
```

Hint: The key for improve speed is to avoid the expensive *modulo operation* `%`.
(Here, "expensive" is a computer engineer's way to say that
a program takes too much time and/or storage to run.)
Instead of using modulo operation `%` to determine whether a number has a factor,
you can use `range(start, stop, step)` to directly find all the non-prime positions.

