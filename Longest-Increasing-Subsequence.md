The Longest Increasing Subsequence (LIS) problem is to find the length of the longest subsequence of a given sequence such that all elements of the subsequence are sorted in increasing order. For example, the length of LIS for {10, 22, 9, 33, 21, 50, 41, 60, 80} is 6 and LIS is {10, 22, 33, 50, 60, 80}.

This can be done as follows:
We have array of the input numbers. Have another array called LIS with the same number of elements initialized to 1. (Every number is a subsequence of length 1). The array LIS basically stores the Longest Increasing SUbsequence at every index i. That is LIS[i] has the Longest increasing Subsequence from arr[0] to arr[i]. Now we start iterating from index 1 and check if the value is greater than that at index 0. if Yes then the LIS[1] is increased to LIS[1]+1 i.e 2. If NO then we just go to index 2 and check if the value is greater than at index 0 and index 1. 
Basically we need two loops, outer loop to increment i wrt the LIS index, inner loop j is used to iterate from arr[0] to arr[i-1].
 If arr[i] > arr[j] then LIS[i] = max(LIS[j]+1, LIS[i]) 
