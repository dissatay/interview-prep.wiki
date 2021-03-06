* difficulty - medium
* source - https://leetcode.com/problems/zigzag-conversion/

## Analysis
* Time complexity: O(NxM) where N - # of rows, M - length of string 
* Space complexity: O(M) where M - length of string

## Notes  
<img src="https://github.com/dissatay/interview-prep/blob/main/pics/Screenshot%20from%202021-03-07%2004-37-13.png" alt="drawing" width="500"/>


## Solution C++
```
#include <string>
#include <iostream>
using namespace std;

class Solution {
public:
    string convert(string s, int numRows) {
        //make new string of size s
        int len = s.length();
        string zz; //zigzag string
        for ( int i = 0; i < numRows -1; i++ ) {//iterate over each row except last one. i is the index of first char in row
            //start at index i 
            //get distance between characters uisng (numRows - 1 - i) as side length
            int dist = getDist(numRows - 1 - i) + 1 ;
            //get every rg+1th character in originaal s add it to string, replace with whitespace
            int j = i; 
            
            if(i == 0) { 
                for(int j = i; j < len; j+=dist) {
                    zz.append(&s[j], 1);
                    s[j] = ' ';
                }
            }
            else {
                int j = i;
                int iteration = 1;
                while(j < len) {
                    zz.append(&s[j], 1);
                    s[j] = ' ';
                    if(iteration % 2 == 0) j+=2*i; 
                    else j+= dist; 
                    iteration++;
                }
            }
        }
        //for last iteration append all remaining non whitespace characters to string 
       
        for(int i = 0; i < len; i++) {
            if(s[i] != ' ') {
                zz.append(&s[i], 1);
            }
        }
        return zz;
    }
    
public: 
    int getDist(int side) { //dist is # of characters in between any two symbols on the same row (sid+1)
        if(side == 0) return 0;
        if(side == 1) return 1;
        return 3 * (side -1) - (side - 2);
    }
};
```
