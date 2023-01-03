A data structure is the organization of data in a way that it can be used efficiently.  
Efficiency of data structures is always measured in terms of time and space.  
An ideal data structure is one that takes the least time possible for all operations and consumes the least memory space.  

The focus of this analysis is to find time complexity and not space complexity.  
We compare the time complexity of different data structures based on the operations performed on them.  
Example:  
Inserting an element at the beginning of a linked list is way faster than in an array.  

How do we find the time complexity/ running time of an operation performed on a data structure?  
1. Examine exact running time.  
Exact runtime isn't practical in calculating time complexity.  

Downsides of this approach:  
- Runtime may vary with input size from one data structure to the next
- Different machines may produce different outcomes.  

2. Examine Input size  

Running time generally depends on the size of input.  
This is the best approach.  

if `n` is the size of input, then `f(n)` is a function where `n` denotes time complexity.  
`f(n)` represents the number of instructions executed for the input value n.  
Finding `f(n)` for complex functions is not that easy.  

We are interested in the growth rate of `f(n)` with respect to `n` because it might be possible that for  
a smaller input size, one data structure may seem better than the other but for larger input size, it may not.  
The concept is applicable in comparing two algorithms as well.  
Example:  
`f(n) =` $5n^2$ + 6n + 12  
this represents the number of instructions performed.  
for n = 1:  
the percentage of running time due to $5n^2$:  
$(5(1)^2$ / $5(1)^2$ + 6 + 12) * 100 = 21.74%  

the percentage of running time due to 6n:  
6(1) / $5(1)^2$ + 6 + 12) * 100 = 26.09%  

the percentage of running time due to 12:  
12 / $5(1)^2$ + 6 + 12) * 100 = 52.17%  

It seems that most of the time is consumed by the factor 12  
but with larger values of `n` i.e. growth rate, the squared term $5n^2$  
consumes most of the time.  

| `n`  |  $5n^2$| `6n` | `12` |
| ---- | ---------| ---- | ---- |
| 1  |  21.74% | 26.09%  |  52.17% |
| 10  | 87.41%  | 10.49%  | 2.09%  |
| 100  | 98.79%  | 1.19%  |  0.02% |
| 1000  |  99.88% | 0.12%  |  0.0002% |

There is no harm in eliminating the rest of the terms as they are not contributing much to the time  
therefore the time complexity for this function can be written as:  
`f(n)` = $5n^2$  
We are getting the approximate time complexity because its very close to the actual result.   
The concept of calculating the approximate measure of of time complexity is called `asymptotic analysis`

![asyptotic](https://user-images.githubusercontent.com/86722164/210371385-569f096e-4314-4dad-8235-f111dfec611d.PNG)
