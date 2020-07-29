The idea is to avoid explicit loops, they take too much space and cannot be parallelized.

## map

Apply a function to all elements of a list. (element-wise)

```python
def addition(n): 
    return n + n 

numbers = (1, 2, 3, 4) 
result = map(addition, numbers)
```

## roll