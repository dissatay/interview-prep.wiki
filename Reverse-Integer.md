* difficulty - easy
* source - https://leetcode.com/problems/reverse-integer/

## Analysis
* Time: O(log10(x)) - length of the integer given  
* Space: O(1) - only need 3 ints to store result + intermediaries  

## Notes  
- keep binary calculator closeby
- when problems involves __reversing__ use __stacks__ pop and push functionality
- before hand get the limits of the function ie MIN MAX values for argument
- work incrementally: +ve ints -> -ve ints -> 0, 1, MIN, MAX, edges
- useful libraries to have
\<stdio.h>
\<stdlib.h>
\<cmath>
\<climits> 

## Solution (c++)
```
class Solution {

public:
    int reverse(int x) {
        int pop = x;
        int rev = 0;
        
        while (x != 0) {
            //pop 
            pop = x % 10;
            x = x / 10;

            //push
            if(rev > (INT_MAX/10) || (rev ==INT_MAX/10 && pop > 7)) return 0;
            if(rev < (INT_MIN/10) || (rev == INT_MIN/10 && pop > 8)) return 0;
            rev = rev * 10 + pop; //+ve
        }
        return rev;
    }
};
```