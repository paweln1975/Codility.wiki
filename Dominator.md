# Task

An array A consisting of N integers is given. The dominator of array A is the value that occurs in more than half of the elements of A.

For example, consider array A such that

    A[0] = 3    A[1] = 4    A[2] =  3
    A[3] = 2    A[4] = 3    A[5] = -1
    A[6] = 3    A[7] = 3

The dominator of A is 3 because it occurs in 5 out of 8 elements of A (namely in those with indices 0, 2, 4, 6 and 7) and 5 is more than a half of 8.

Write a function

    class Solution { public int solution(int[] A); }

that, given an array A consisting of N integers, returns index of any element of array A in which the dominator of A occurs. The function should return −1 if array A does not have a dominator.

For example, given array A such that

    A[0] = 3    A[1] = 4    A[2] =  3
    A[3] = 2    A[4] = 3    A[5] = -1
    A[6] = 3    A[7] = 3
the function may return 0, 2, 4, 6 or 7, as explained above.

Write an efficient algorithm for the following assumptions:

* N is an integer within the range [0..100,000];
* each element of array A is an integer within the range [−2,147,483,648..2,147,483,647].

# Solution

## Complexity O(N)
If the sequence A0, A1, . . . ,An-1 contains a leader, then after removing a pair of elements of different values, the remaining sequence still has the same leader. Indeed, if we remove two different elements then only one of them could be the leader. Removing pairs of different elements is not trivial. Let’s create an empty stack onto which we will be pushing consecutive elements. After each such operation we check whether the two elements at the top of the stack are different. If they are, we remove them from the stack. Finally, we should iterate through all the elements and count the occurrences of the candidate.

Java code: [Dominator.java](https://github.com/paweln1975/Codility/blob/master/src/pl/paweln/codility/leader/Dominator.java)

## Complexity Nlog(N)

Having sorted the sequence, count slices of the same values and find the leader if the leader occurs somewhere in our sequence, then it must occur at index n/2 (the central element). This is because, given that the leader occurs in more than half the total values in the sequence, there are more leader values than will fit on either side of the central element in the sequence.

Java code: [DominatorNLogN.java](https://github.com/paweln1975/Codility/blob/master/src/pl/paweln/codility/leader/DominatorNLogN.java)

## Complexity N^2

Count the occurrences of every element

Java code: [DominatorN2.java](https://github.com/paweln1975/Codility/blob/master/src/pl/paweln/codility/leader/DominatorN2.java)

