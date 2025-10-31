# -length-Of-Longest-Substring
class Solution:     def lengthOfLongestSubstring(self,s):         d,l,r,m={},0,0,0         for r,c in enumerate(s):             if c in d and d[c]>=l:l=d[c]+1             d[c]=r             m=max(m,r-l+1)         return m
