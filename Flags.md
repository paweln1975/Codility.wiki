# Task
The problem asks for the maximum number of flags that can be set on mountain peaks.

A non-empty array A consisting of N integers is given.

A peak is an array element which is larger than its neighbours. More precisely, it is an index P such that 0 < P < N − 1 and A[P − 1] < A[P] > A[P + 1].

For example, the following array A:

    A[0] = 1
    A[1] = 5
    A[2] = 3
    A[3] = 4
    A[4] = 3
    A[5] = 4
    A[6] = 1
    A[7] = 2
    A[8] = 3
    A[9] = 4
    A[10] = 6
    A[11] = 2

has exactly four peaks: elements 1, 3, 5 and 10.

You are going on a trip to a range of mountains whose relative heights are represented by array A, as shown in a figure below. You have to choose how many flags you should take with you. The goal is to set the maximum number of flags on the peaks, according to certain rules.

![Flags image](https://codility-frontend-prod.s3.amazonaws.com/media/task_static/flags/static/images/auto/6f5e8faa3000c0a74157e6e0bc759b8a.png)

Flags can only be set on peaks. What's more, if you take K flags, then the distance between any two flags should be greater than or equal to K. The distance between indices P and Q is the absolute value |P − Q|.

For example, given the mountain range represented by array A, above, with N = 12, if you take:

* two flags, you can set them on peaks 1 and 5;
* three flags, you can set them on peaks 1, 5 and 10;
* four flags, you can set only three flags, on peaks 1, 5 and 10.
* You can therefore set a maximum of three flags in this case.

Write a function:

     class Solution { public int solution(int[] A); }

that, given a non-empty array A of N integers, returns the maximum number of flags that can be set on the peaks of the array.

For example, the following array A:

    A[0] = 1
    A[1] = 5
    A[2] = 3
    A[3] = 4
    A[4] = 3
    A[5] = 4
    A[6] = 1
    A[7] = 2
    A[8] = 3
    A[9] = 4
    A[10] = 6
    A[11] = 2

the function should return 3, as explained above.

Write an efficient algorithm for the following assumptions:

* N is an integer within the range [1..400,000];
* each element of array A is an integer within the range [0..1,000,000,000].


# Solution
## Fast Solution O(N log N)

The result can be found by bisection. If we know that x flags can be set, then we also know that
x−1, x−2, . . . , 1 flags can be set. Otherwise, if x flags cannot be set, then x+1, x+2, . . . , √N
flags cannot be set either. Using bisection we can reduce the problem to checking whether x
flags can be set. Notice that we can always greedily set a flag on the first peak.

Let’s create an array, peaks, to specify whether each element i is a peak.
This is done by the method:
`boolean[] createPeaks (int A[]).`
The time complexity of creating an array of peaks is O(N).

Then let's check if x flags can be set on the peaks with the condtion that distance between flags on indexes P and Q is the absolute value |P − Q|.
This is done by the method:
`boolean checkXFlags (int x, boolean[] peaks)`

Finally using binary search algorithm find the maximum number of flags starting with the values from range min = 1 and max = sqrt (len(A)) + 1.
This is done by the method:
`int bisectionMethod (int A[])`

The time complexity of the function checkXFlags is O(N), so the total time complexity is O(N log N) due to the bisection time.

Java code: [Flags.java](https://github.com/paweln1975/Codility/blob/master/src/pl/paweln/codility/prime/Flags.java)

## Golden solution O(N)
TBD
