The idea is to avoid explicit loops, they take too much space and cannot be parallelized.

## list comprehension

One-liner loop to populate a list

```python
data_folders = [folder[0] for folder in os.walk(datasets_path) if dataset_name in folder[0]]
```

## map

Apply a function to all elements of a list. (element-wise)

```python
def addition(n): 
    return n + n 

numbers = (1, 2, 3, 4) 
result = map(addition, numbers)
```

## np.roll

Move by k positions a numpy array. Useful for computing differences.

```python
obj_next = np.roll(obj, 1, axis=0)
diff_next = obj - obj_next
```