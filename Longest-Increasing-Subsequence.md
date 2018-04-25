The Longest Increasing Subsequence (LIS) problem is to find the length of the longest subsequence of a given sequence such that all elements of the subsequence are sorted in increasing order. For example, the length of LIS for {10, 22, 9, 33, 21, 50, 41, 60, 80} is 6 and LIS is {10, 22, 33, 50, 60, 80}.

This can be done as follows:
We have array of the input numbers. Have another array called LIS with the same number of elements initialized to 1. (Every number is a subsequence of length 1). The array LIS basically stores the Longest Increasing SUbsequence at every index i. That is LIS[i] has the Longest increasing Subsequence from arr[0] to arr[i]. Now we start iterating from index 1 and check if the value is greater than that at index 0. if Yes then the LIS[1] is increased to LIS[1]+1 i.e 2. If NO then we just go to index 2 and check if the value is greater than at index 0 and index 1. 
Basically we need two loops, outer loop to increment i wrt the LIS index, inner loop j is used to iterate from arr[0] to arr[i-1].
 If arr[i] > arr[j] then LIS[i] = max(LIS[j]+1, LIS[i]) 

Code:
/* Dynamic Programming C/C++ implementation of LIS problem */
#include<stdio.h>
#include<stdlib.h>
 
/* lis() returns the length of the longest increasing
  subsequence in arr[] of size n */
int lis( int arr[], int n )
{
    int *lis, i, j, max = 0;
    lis = (int*) malloc ( sizeof( int ) * n );
 
    /* Initialize LIS values for all indexes */
    for (i = 0; i < n; i++ )
        lis[i] = 1;
 
    /* Compute optimized LIS values in bottom up manner */
    for (i = 1; i < n; i++ )
        for (j = 0; j < i; j++ ) 
            if ( arr[i] > arr[j] && lis[i] < lis[j] + 1)
                lis[i] = lis[j] + 1;
 
    /* Pick maximum of all LIS values */
    for (i = 0; i < n; i++ )
        if (max < lis[i])
            max = lis[i];
 
    /* Free memory to avoid memory leak */
    free(lis);
 
    return max;
}
 
/* Driver program to test above function */
int main()
{
    int arr[] = { 10, 22, 9, 33, 21, 50, 41, 60 };
    int n = sizeof(arr)/sizeof(arr[0]);
    printf("Length of lis is %dn", lis( arr, n ) );
    return 0;
}
