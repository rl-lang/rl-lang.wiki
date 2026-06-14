# rl stdlib reference

## std::array

functions for array manipulation

### `arr_concat(arr1, arr2)`

concatenates two arrays of the same type into one

```rl
get std::array::arr_concat

arr_concat([1, 2], [3, 4]) // [1, 2, 3, 4]
```

### `arr_contains(arr, value)`

true if the array contains the given value

```rl
get std::array::arr_contains

arr_contains([1, 2, 3], 2) // true
```

### `arr_count(arr)`

returns the number of elements in the array

```rl
get std::array::arr_count

arr_count([1, 2, 3]) // 3
```

### `arr_fill(value, count)`

creates an array filled with value repeated count times

```rl
get std::array::arr_fill

arr_fill(0, 3) // [0, 0, 0]
```

### `arr_first(arr)`

returns the first element of the array

```rl
get std::array::arr_first

arr_first([1, 2, 3]) // 1
```

### `arr_flatten(arr)`

flattens a nested array into a single array

```rl
get std::array::arr_flatten

arr_flatten([[1, 2], [3, 4]]) // [1, 2, 3, 4]
```

### `arr_index_of(arr, index)`

returns the element at the given index

```rl
get std::array::arr_index_of

arr_index_of([10, 20, 30], 1) // 20
```

### `arr_insert(arr, value, index)`

inserts value at the given index, shifting elements right

```rl
get std::array::arr_insert

arr_insert([1, 3], 2, 1) // [1, 2, 3]
```

### `arr_is_empty(arr)`

true if the array has no elements

```rl
get std::array::arr_is_empty

arr_is_empty([]) // true
```

### `arr_last(arr)`

returns the last element of the array

```rl
get std::array::arr_last

arr_last([1, 2, 3]) // 3
```

### `arr_max(arr)`

returns the largest element in an int or float array

```rl
get std::array::arr_max

arr_max([3, 1, 4, 1, 5]) // 5
```

### `arr_min(arr)`

returns the smallest element in an int or float array

```rl
get std::array::arr_min

arr_min([3, 1, 4, 1, 5]) // 1
```

### `arr_pop(arr)`

removes the last element and returns the updated array

```rl
get std::array::arr_pop

arr_pop([1, 2, 3]) // [1, 2]
```

### `arr_product(arr)`

returns the product of all elements in an int or float array

```rl
get std::array::arr_product

arr_product([1, 2, 3, 4]) // 24
```

### `arr_push(arr, value)`

appends value to the end of the array and returns the updated array

```rl
get std::array::arr_push

arr_push([1, 2], 3) // [1, 2, 3]
```

### `arr_range(start, end, step)`

creates an int array from start to end (exclusive) with the given step

```rl
get std::array::arr_range

arr_range(0, 6, 2) // [0, 2, 4]
```

### `arr_remove(arr, index)`

removes the element at the given index and returns the updated array

```rl
get std::array::arr_remove

arr_remove([1, 2, 3], 1) // [1, 3]
```

### `arr_reverse(arr)`

reverses the order of elements in the array

```rl
get std::array::arr_reverse

arr_reverse([1, 2, 3]) // [3, 2, 1]
```

### `arr_slice(arr, start, end)`

returns a sub-array from start to end (exclusive)

```rl
get std::array::arr_slice

arr_slice([1, 2, 3, 4], 1, 3) // [2, 3]
```

### `arr_sort(arr)`

returns the array sorted in ascending order, only int or float arrays

```rl
get std::array::arr_sort

arr_sort([3, 1, 2]) // [1, 2, 3]
```

### `arr_sum(arr)`

returns the sum of all elements in an int or float array

```rl
get std::array::arr_sum

arr_sum([1, 2, 3, 4]) // 10
```

### `arr_unique(arr)`

returns the array with duplicate values removed, preserving order

```rl
get std::array::arr_unique

arr_unique([1, 2, 2, 3, 1]) // [1, 2, 3]
```