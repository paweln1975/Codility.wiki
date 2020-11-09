# Task
The Euclidean algorithm is one of the oldest numerical algorithms still to be in common use. It solves the problem of computing the greatest common divisor (gcd) of two positive integers.

### Euclidean algorithm by subtraction
The original version of Euclid’s algorithm is based on subtraction: we recursively subtract the smaller number from the larger. Time complexity is O(n).

### Euclidean algorithm by division
Let’s start by understanding the algorithm and then go on to prove its correctness. For two given numbers a and b, such that a >= b:
* if b | a, then gcd(a, b) = b,
* otherwise gcd(a, b) = gcd(b, a mod b).

The time complexity is logarithmic based on the sum of a and b — O(log(a + b))

### Binary Euclidean algorithm
This algorithm finds the gcd using only subtraction, binary representation, shifting and parity testing. We will use a divide and conquer technique.
The following function calculate gcd(a, b, res) = gcd(a, b, 1) · res. So to calculate gcd(a, b) it suffices to call gcd(a, b, 1) = gcd(a, b).

Time complexity is O(log (a+b)).