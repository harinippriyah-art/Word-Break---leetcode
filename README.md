Word Break - Java Solution
An efficient implementation of the Word Break problem using Dynamic Programming in Java.
Problem Description
Given a string s and a dictionary of strings wordDict, return true if s can be segmented into a space-separated sequence of one or more dictionary words. Dictionary words may be reused multiple times in the segmentation.
Solution Approach
The solution uses Dynamic Programming to track segmentable prefixes:
DP Array: A boolean array dp of size n + 1 is created, where dp[i] is true if the first i characters of s can be segmented.
HashSet Optimization: The wordDict is converted into a HashSet to allow for O(1) average-time complexity during word lookups.
Iteration: For each position i in the string, the algorithm checks all previous positions j. If dp[j] is true and the substring from j to i is in the dictionary, dp[i] is marked true.
Result: The final value dp[s.length()] indicates if the entire string can be broken down.
Complexity
Time Complexity: O(n²) where n is the length of the string s.
Space Complexity: O(n + k) where n is the DP array size and k is the size of the dictionary.
