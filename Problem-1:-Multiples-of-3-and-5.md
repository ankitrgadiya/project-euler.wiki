## Problem

If we list all the natural numbers below 10 that are multiples of 3 or 5, we get 3, 5, 6 and 9. The sum of these multiples is 23.

Find the sum of all the multiples of 3 or 5 below 1000.
## Solution

The most brute force way to solve this problem is to iterate over every number from 1 to 999 and check if it is a multiple of 3 or 5 and if so add it to the total sum.

```python3
sum = 0
for i in range(1000):
    if i % 3 is 0 or i % 5 is 0:
        sum += i
print(sum)
```

This is not a very efficient method as it takes about `n` number of steps to complete and hence its complexity is O(n).

A little more smart approach would be to generate sum of multiples of 3 and 5 and add them. And from the sum, reduce the sum of multiples of 15 as those were added twice. This will definitely reduce the number of steps but the  complexity is still O(n).

```python3
def sumOfMultiples(x, limit):
    Sum = 0
    for i in range(int(limit / x)):
        Sum += 3 * i
    return Sum

print(sumOfMultiples(3) + sumOfMultiples(5) - sumOfMultiples(15))
```

But, there exist a way to drastically reduce the complexity. Multiples of any number are an Arithmetic Progression with difference being the number itself. And there exist a formula to calculate Sum of Arithmetic Progression.

![Math](https://user-images.githubusercontent.com/18071765/43095991-344365ca-8ed5-11e8-8873-4687edec1f09.png)

Using this formula to calculate sum of the multiples, means the program can run in constant time as it do not depend on the size of limit or the numbers and hence we get complexity O(1).

[prob1.py](https://github.com/ankitrgadiya/project-euler/blob/master/prob1/prob1.py)