# Task

You are given an array A consisting of N integers.

For each number A[i] such that 0 ≤ i < N, we want to count the number of elements of the array that are not the divisors of A[i]. We say that these elements are non-divisors.

For example, consider integer N = 5 and array A such that:

    A[0] = 3
    A[1] = 1
    A[2] = 2
    A[3] = 3
    A[4] = 6
For the following elements:

    A[0] = 3, the non-divisors are: 2, 6,
    A[1] = 1, the non-divisors are: 3, 2, 3, 6,
    A[2] = 2, the non-divisors are: 3, 3, 6,
    A[3] = 3, the non-divisors are: 2, 6,
    A[4] = 6, there aren't any non-divisors.

Write a function:

class Solution { public int[] solution(int[] A); }

that, given an array A consisting of N integers, returns a sequence of integers representing the amount of non-divisors.

Result array should be returned as an array of integers.

For example, given:

    A[0] = 3
    A[1] = 1
    A[2] = 2
    A[3] = 3
    A[4] = 6
the function should return [2, 4, 3, 2, 0], as explained above.

Write an efficient algorithm for the following assumptions:

* N is an integer within the range [1..50,000];
* each element of array A is an integer within the range [1..2 * N].

# Solution

Complexity O (N * log N)

First, we check how many times each number between 1 to N * 2 appears in the array A.
Number of occurrences of each element is remembered in the table occurrences under the index coresponding the value from A table.
This is done in the O(N) by single scan of input array.

Now we scan the occurrence array to check from head to tail.
If the number that we are currently scanning occurs, then we subtract its number of occurrence from the location of its multipliers.

For example if we are currently checking the number '3' and its occurrence in the array A is twice, we subtract 2 from answer[3], answer[6], answer[9], answer[12]. This means that we are subtracting the occurrence of 3 from these numbers of multiples of 3. 
The time complexity of this algorithm is  O(N * log (N)).

Finally an element of the result table (table with the same size as input element) is calculated by subtrack the size of the table and number of divisors  of the element (to have the number of non-divisors).

Java code: [EratosthenesSieve.java](/paweln1975/Codility/blob/master/src/pl/paweln/codility/sieve/EratosthenesSieve.java)