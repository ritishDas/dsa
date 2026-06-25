# My DSA codebook

## Array
### Finding all possible subarrays of an array

```cpp
vector<int>arr;


int windowSize = 1;
while(windowSize<=arr.size()){
    for(int l=0;l+windowSize-1<arr.size();l++){
        int r=l+windowSize-1;
        vector<int> subArray = arr.subarray(i, windowSize);
    }
    windowSize++;
}


```
