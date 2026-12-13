# Array

## Basic Concepts

### One-dimensional Arrays

An array is a fundamental data structure in computer science, defined by the following characteristics:

* **Fixed size**: An array has a fixed length determined when it is created.
* **Contiguous memory layout**: All elements are stored in a continuous, uninterrupted block of memory.
* **Homogeneous elements**: An array stores elements of the same data type (e.g., only integers or only floats). Consequently, each element occupies an identical amount of memory.
* **Constant-time indexing**: Because of contiguous storage and uniform element sizes, we can directly access any element using a simple mathematical formula: `Memory address of element = Base address of the array + Index * Element size`. Accessing an element by its index is an $O(1)$ operation.
* **Linear-time insertion and deletion**: Inserting or deleting elements in the middle of an array requires shifting the subsequent elements, which runs in $O(n)$ time, where $n$ is the size of the array.
* **Cache friendliness**: Contiguous memory layout exhibits excellent CPU cache locality, making sequential iteration significantly faster than in non-contiguous data structures.

### Multi-dimensional Arrays

A multidimensional array (often called a matrix or tensor) is an array whose elements are themselves arrays. While two-dimensional arrays are the most common, arrays can theoretically have any number of dimensions. Each dimension is referred to as an "axis."

A two-dimensional (2D) array represents tabular data or matrices. In memory, 2D arrays are typically stored in row-major order, where the data for the first row is placed first, followed immediately by the second, and so on. Since every row contains the same number of elements, we can compute any element's memory address in constant time. For a 2D array with $n$ rows and $m$ columns, the memory address of the element at row $i$ and column $j$ is calculated as:
`Memory address of element = Base address of the array + (m * i + j) * Element size`.

In a three-dimensional array, each element is a two-dimensional array. By analogy, higher-dimensional arrays can be constructed.

Images stored in a computer are the most common real-world examples of multidimensional arrays. A black-and-white image is typically a two-dimensional array where each element represents the brightness of a pixel. Color images are usually three-dimensional arrays, where two axes represent the height and width of the image, and the third axis represents the color channels: red, green, and blue (RGB).

### Arrays in Python

In Python, the built-in `list` is a dynamic array rather than a fixed-size array. Note that what is stored contiguously is not the elements themselves but a row of **pointers** to them; the element objects are scattered across the heap. That contiguous row of pointers still enables fast $O(1)$ random access, but a list is not as cache-friendly as a true array—iterating means chasing pointers around memory. This is one reason the `array` module and NumPy arrays, discussed below, are faster for numerical work. Unlike standard arrays, a list dynamically resizes: when its capacity is exceeded, Python automatically allocates a larger memory block, copies the existing elements to the new block, and releases the old memory. Because it uses contiguous memory, inserting or deleting elements in the middle of a list requires shifting subsequent elements, which runs in $O(n)$ time. However, appending or popping elements at the end of a list is an amortized $O(1)$ operation because no elements need to be shifted.

Compared to true arrays, Python lists carry additional memory overhead: each element costs a pointer slot on top of the object itself, and lists pre-allocate extra slots to speed up future append operations.

Nested lists (or "lists of lists") like `[[1, 2, 3], [4, 5]]` behave even less like true multidimensional arrays because the inner lists can have different lengths and are not stored contiguously in memory.

Between `list` and NumPy there is a frequently overlooked middle option: the standard library `array` module. `array('i', [1, 2, 3])` creates a true array—elements of a single C type (`'i'` means C `int`), stored compactly and contiguously, with no third-party library required. The trade-off is that there are no vectorized operations, and appending a float raises an error immediately.

When numerical computation with arrays is needed in Python, the NumPy (Numerical Python) library is generally used. Elements of a NumPy array (`np.ndarray`) normally share a single data type (the exception is `dtype=object`, which degenerates into a pointer array much like a list). NumPy arrays can represent vectors (1D), matrices (2D), or higher-dimensional tensors. We will cover NumPy in more detail in the [NumPy](numpy) chapter.

Roughly speaking, the three options compare as follows:

| | list | array module | numpy array |
|---|---|---|---|
| Element types | arbitrary, can mix | one C type | one dtype |
| Storage | contiguous pointer array | compact, contiguous | compact, contiguous |
| Vectorized operations | no | no | yes |
| Third-party library needed | no | no | yes |

Use `list` for general programming; use the `array` module to store large amounts of same-type numbers compactly without pulling in NumPy; use NumPy for numerical computing. Here, to keep things simple, we will use Python lists to demonstrate standard array algorithms.

## Common Array Operations

### Finding the Maximum Value in an Array

This algorithm is straightforward: initialize the maximum value to the first element of the array, then iterate through the remaining elements. If an element is larger than the current maximum, update our tracker. After a single pass, return the result. The time complexity of this linear scan is $O(n)$, where $n$ is the length of the array.

```python
def find_max_value(arr):
    """Find the maximum value in the array."""
    # Check if the input array is empty
    if not len(arr):
        return None
    
    # Initialize the maximum value with the first element
    max_value = arr[0]
    
    # Traverse the array
    for num in arr:
        if num > max_value:
            # If a larger value is found, update the maximum value
            max_value = num
            
    return max_value
```

Similar interview problems, such as finding the second largest or third smallest element, follow the same basic structure. Finding the second largest number simply requires tracking two variables—the largest and the second largest—simultaneously during the scan. First, though, clarify what "second largest" means: the **second-largest distinct value** (for `[5, 5, 3]` the answer is 3), or the **value in second place after sorting** (for the same data the answer is 5). With duplicate maxima the two definitions disagree, and this distinction is exactly what such questions usually test.

### Searching for a Target in a Sorted Array

Searching for a value in an unsorted array requires scanning the elements one by one. If the array is sorted, however, we can perform a binary search.

Binary search works by checking the middle element of a sorted search range. If the middle element matches the target, the search is complete. If the target is smaller, the search continues in the left half; if larger, it continues in the right half. Each step halves the remaining search space, repeating until the target is found or the search range is exhausted. This logarithmic approach runs in $O(\log n)$ time, where $n$ is the length of the array, making it significantly faster than linear search for large datasets.

```python
def binary_search(sorted_arr, target):
    """Return the index of the target in sorted_arr, or -1 if not found."""
    
    left, right = 0, len(sorted_arr) - 1
    
    while left <= right:
        mid = (left + right) // 2  # Index of the middle element
        
        if sorted_arr[mid] == target:
            return mid             # Found the target
        elif sorted_arr[mid] < target:
            left = mid + 1         # Search the right half
        else:
            right = mid - 1        # Search the left half
            
    return -1                      # Target not found

# Example
sorted_arr = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
target = 7

index = binary_search(sorted_arr, target)
if index != -1:
    print(f"The index of target {target} is {index}")
else:
    print(f"Target {target} not found")
```

Binary search can also be implemented recursively:

```python
def binary_search(sorted_arr, target, left, right):
   if left > right:
       return -1
   mid = (left + right) // 2
   if sorted_arr[mid] == target:
       return mid
   elif sorted_arr[mid] > target:
       return binary_search(sorted_arr, target, left, mid - 1)
   else:
       return binary_search(sorted_arr, target, mid + 1, right)
```

In real code you do not need to hand-write binary search; the standard library `bisect` module already provides it:

```python
import bisect

sorted_arr = [1, 3, 3, 5, 7]
print(bisect.bisect_left(sorted_arr, 3))   # 1, position of the first 3
print(bisect.bisect_right(sorted_arr, 3))  # 3, position just after the last 3

# insort inserts a new element while keeping the list sorted
bisect.insort(sorted_arr, 4)
print(sorted_arr)  # [1, 3, 3, 4, 5, 7]
```

`bisect_left` and `bisect_right` differ only when duplicates exist: the former returns the leftmost position among equal elements, the latter the position just after the rightmost. Note that while the search part of `insort` is $O(\log n)$, inserting shifts the following elements, so the operation as a whole is still $O(n)$. It suits "insert occasionally, look up often" workloads; it is not a priority queue (that is what the [heap](tree#heap) is for).

### Rotation

Rotating an array to the right by one position shifts every element one index to the right, moving the original last element to the first position. Suppose we want to write a function to rotate an array to the right by $k$ positions. There are several ways to implement this:

#### Naive Method

The most direct approach is to shift the array right by one position $k$ times.

```python
def rotate_naive(nums, k):
    n = len(nums)
    k = k % n  # Prevent k from being larger than the array length
    for _ in range(k):
        previous = nums[-1]
        for i in range(n):
            nums[i], previous = previous, nums[i]

nums = [1,2,3,4,5,6,7]
rotate_naive(nums, 3)
print(nums)  # Output: [5,6,7,1,2,3,4]
```

* **Time Complexity**: $O(n \cdot k)$ because we shift $n$ elements $k$ times. In the worst case, this approaches $O(n^2)$.
* **Space Complexity**: $O(1)$ since we only use a single temporary variable `previous`.

#### Using an Extra Array

```python
def rotate_with_extra_array(nums, k):
    n = len(nums)
    k = k % n
    rotated = [0] * n
    for i in range(n):
        rotated[(i + k) % n] = nums[i]
    for i in range(n):
        nums[i] = rotated[i]

nums = [1,2,3,4,5,6,7]
rotate_with_extra_array(nums, 3)
print(nums)  # Output: [5,6,7,1,2,3,4]
```

This approach uses a temporary array to store the rotated elements. Since the post-rotation index of any element at index `i` is `(i + k) % n`, we can copy each element directly to its target position in the temporary array, then copy the results back.

* **Time Complexity**: $O(n)$, since we iterate through the array of size $n$ twice.
* **Space Complexity**: $O(n)$ to allocate the temporary array. This algorithm trades memory space for faster execution time.

#### Three Reversals

```python
def reverse(nums, start, end):
    while start < end:
        nums[start], nums[end] = nums[end], nums[start]
        start, end = start + 1, end - 1

def rotate_with_reversal(nums, k):
    n = len(nums)
    k = k % n
    reverse(nums, 0, n - 1)
    reverse(nums, 0, k - 1)
    reverse(nums, k, n - 1)

nums = [1,2,3,4,5,6,7]
rotate_with_reversal(nums, 3)
print(nums)  # Output: [5,6,7,1,2,3,4]
```

This algorithm first defines a helper function `reverse()` that reverses a segment of the array in-place. We then perform three targeted reversals to complete the rotation:
1. Reverse the entire array: `[1, 2, 3, 4, 5, 6, 7]` becomes `[7, 6, 5, 4, 3, 2, 1]`.
2. Reverse the first $k$ elements: with $k=3$, this yields `[5, 6, 7, 4, 3, 2, 1]`.
3. Reverse the remaining $n - k$ elements: this yields `[5, 6, 7, 1, 2, 3, 4]`.

Through these three reversal operations, the array is rotated in-place without the need for manual element shifting or auxiliary array allocation.

* **Time Complexity**: $O(n)$, since each reversal is linear and we perform three of them.
* **Space Complexity**: $O(1)$ because the swaps are performed in-place using a constant amount of auxiliary memory.

### Finding Duplicate Elements

Checking for duplicate elements in an array can be approached in several ways depending on performance constraints. The most intuitive method uses a set to track elements we have already encountered. Since sets only store unique values, if we attempt to add an element that is already present in the set, we have found a duplicate.

```python
def find_duplicates(nums):
    seen = set()
    duplicates = set()
    
    for num in nums:
        if num in seen:
            duplicates.add(num)
        seen.add(num)
    
    return list(duplicates)

nums = [1,2,3,2,1,5,6,5,5,5]
print(find_duplicates(nums))  # Output similar to [1, 2, 5]; order is not guaranteed (it comes from set iteration)
```

* **Time Complexity**: $O(n)$ because set lookups and insertions run in average $O(1)$ time, and we perform one pass over the array of size $n$.
* **Space Complexity**: $O(n)$ in the worst case where all elements are unique, requiring us to store all $n$ elements in the set.

### Merging Two Sorted Arrays

To merge two sorted arrays, we can use the two-pointer technique.

```python
def merge_sorted_arrays(nums1, nums2):
    # For storing the merged result
    merged = []
    
    # Pointers initialized to the start of the two arrays
    p1, p2 = 0, 0

    # Compare and merge until one of the lists is exhausted
    while p1 < len(nums1) and p2 < len(nums2):
        if nums1[p1] < nums2[p2]:
            merged.append(nums1[p1])
            p1 += 1
        else:
            merged.append(nums2[p2])
            p2 += 1

    # If there are remaining elements in nums1
    while p1 < len(nums1):
        merged.append(nums1[p1])
        p1 += 1

    # If there are remaining elements in nums2
    while p2 < len(nums2):
        merged.append(nums2[p2])
        p2 += 1

    return merged

# Test
nums1 = [1,2,3]
nums2 = [2,5,6]

merged_array = merge_sorted_arrays(nums1, nums2)
print(merged_array)  # Output: [1,2,2,3,5,6]
```

In the code above, we define two pointers, `p1` and `p2`, pointing to the start of `nums1` and `nums2` respectively. In a loop, we compare the elements at these pointers, appending the smaller value to the `merged` list and advancing that pointer. Once one array is exhausted, we append the remaining elements of the other array directly to the end of the results.

* **Time Complexity**: $O(m+n)$ because we process each element from both arrays exactly once, where $m$ and $n$ are the respective lengths of the two arrays.
* **Space Complexity**: $O(m+n)$ to store the merged result in a new array.

### Two Pointers and Sliding Window

The "one pointer per array" technique used to merge sorted arrays above is a reusable pattern called **two pointers**. Another common shape puts one pointer at each end of the same array and moves them toward each other. For example, finding two numbers in a sorted array that sum to a target:

```python
def two_sum_sorted(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        s = nums[left] + nums[right]
        if s == target:
            return (left, right)
        elif s < target:
            left += 1    # Sum too small: move left pointer to increase it
        else:
            right -= 1   # Sum too large: move right pointer to decrease it
    return None

print(two_sum_sorted([1, 2, 4, 7, 11], 9))  # (1, 3), i.e. 2 + 7
```

Because the array is sorted, each comparison eliminates a whole row or column of combinations, so this takes $O(n)$ instead of the $O(n^2)$ of nested loops.

A variant of two pointers is the **sliding window**: the two pointers delimit a contiguous range (the window), the right end keeps expanding, the left end shrinks as needed, and some statistic is maintained over the window. For example, the maximum sum of any length-$k$ contiguous subarray:

```python
def max_sum_k(nums, k):
    window = sum(nums[:k])   # First window
    best = window
    for i in range(k, len(nums)):
        # Slide right by one: add the element entering, subtract the one leaving
        window += nums[i] - nums[i - k]
        best = max(best, window)
    return best

print(max_sum_k([2, 1, 5, 1, 3, 2], 3))  # 9, i.e. 5 + 1 + 3
```

Recomputing each window from scratch would cost $O(nk)$; the sliding window does one addition and one subtraction per step, for $O(n)$ total. Problems of the form "contiguous subarray plus some optimum or condition" are usually sliding-window problems in disguise.

## Sorting

In programming interviews, sorting algorithms are one of the most frequently discussed topics related to arrays.

### Basic Algorithms

The three simplest sorting algorithms can be visualized by sorting a pile of apples by size from smallest to largest:
* **Selection Sort**: Find the smallest apple in the pile and place it at the front. Then, find the smallest among the remaining apples and place it next. Repeat this process until all apples are sorted.
* **Insertion Sort**: Take one apple and place it on the table. Take another apple and insert it in the correct position relative to the first (either in front or behind). For each subsequent apple, compare it with the already sorted apples and insert it into its correct position.
* **Bubble Sort**: Line up the apples on the table. Compare the first two apples and swap them if the left one is larger than the right one. Move to the next pair and compare/swap again. After one full pass down the line, the largest apple "bubbles" up to the rightmost position. Repeat this process for the remaining unsorted apples until the entire line is sorted.

The implementation code for these three algorithms is also very simple and intuitive:

```python
def selection_sort(arr):
    n = len(arr)
    for i in range(n):
        min_index = i
        for j in range(i+1, n):
            if arr[j] < arr[min_index]:
                min_index = j
        arr[i], arr[min_index] = arr[min_index], arr[i]


def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >=0 and key < arr[j]:
            arr[j+1] = arr[j]
            j -= 1
        arr[j+1] = key


def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n-i-1):
            if arr[j] > arr[j+1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
```

When writing sorting algorithms, it is best to sort the array in-place (modifying the original array directly) to conserve memory, rather than allocating new arrays to store the results.

On planet Pythora, Bubble Sort is highly popular because the local programmers prefer simplicity, and Bubble Sort requires the shortest code.

For all three basic sorting algorithms above, sorting $n$ elements requires $n$ passes, with each pass taking an average of $n/2$ operations. This results in a quadratic time complexity of $O(n^2)$. If you test these algorithms with a large array, you will find that they are significantly slower than Python's built-in `sorted()` function. They are slow because they perform redundant comparisons. For example, if we have already determined that $a > b$ and $b > c$, transitivity tells us that $a > c$, so comparing $a$ and $c$ is unnecessary. Eliminating these redundant comparisons is the key to faster sorting.

### Quick Sort

Some algorithms optimize performance by eliminating these redundant comparisons. The classic example is the **Quick Sort** algorithm.

Continuing with the apple example, we first pick one apple from the pile as a "pivot" and compare all other apples against it. Apples smaller than the pivot are placed to its left, and apples larger are placed to its right. The pivot is now in its final sorted position, dividing the remaining apples into a left pile and a right pile. Because every apple in the left pile is smaller than any apple in the right pile, we never need to compare apples between the two piles. We then recursively apply the same pivot-and-partition process to the left and right piles until the entire array is sorted.

```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort(left) + middle + quick_sort(right)

# Test code
arr = [3, 6, 8, 10, 1, 2, 1]
print("Original array:", arr)
sorted_arr = quick_sort(arr)
print("Sorted array:", sorted_arr)
```

Note: The Python implementation above uses extra list space for code simplicity and is not an in-place sort. In space-sensitive scenarios, standard quick sort should operate on the original array through index swapping.

By eliminating unnecessary comparisons, Quick Sort achieves an average time complexity of $O(n \log n)$. It is worth noting, though, that it is not what most language runtimes actually ship today: Python's and JavaScript's built-in sorts use Timsort (see the end of this chapter), Java uses TimSort for objects and dual-pivot quicksort for primitives, and C++ `std::sort` uses introsort (a hybrid of quicksort, heapsort, and insertion sort). Quick Sort remains the classic illustration of divide and conquer, and a frequent interview topic.

However, Quick Sort has a vulnerability: its worst case degrades to $O(n^2)$. Whether that worst case occurs depends on how the **pivot choice** interacts with the input. The code above picks the middle element as pivot, so an already-sorted input splits evenly every time—the ideal case. The dangerous combination is a fixed first (or last) element pivot together with an already (nearly) sorted input: the partitions become highly asymmetric, one side getting a single element and the other everything else, the recursion depth reaches $O(n)$, and the time complexity degrades to $O(n^2)$. Real implementations therefore pick the pivot at random, or use tricks like median-of-three, to avoid this degeneration.

### Merge Sort

Recall our earlier algorithm for merging two sorted arrays. **Merge Sort** uses this concept as its core operation.

It divides an unsorted array into $n$ single-element subarrays (which are sorted by definition). It then pairs up and merges these subarrays into larger sorted subarrays until only one sorted array remains.

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = arr[:mid]
    right = arr[mid:]

    # Recursively sort the left and right halves
    left = merge_sort(left)
    right = merge_sort(right)

    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0

    # Merge elements while both sublists have values
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:  # On ties take from the left first, keeping the sort stable
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    # If there are remaining elements in the left sublist
    while i < len(left):
        result.append(left[i])
        i += 1

    # If there are remaining elements in the right sublist
    while j < len(right):
        result.append(right[j])
        j += 1

    return result

# Test merge sort
arr = [38, 27, 43, 3, 9, 82, 10]
sorted_arr = merge_sort(arr)
print(sorted_arr)  # Output: [3, 9, 10, 27, 38, 43, 82]
```

While Merge Sort is more complex to implement than Quick Sort, it has distinct advantages: its time complexity is guaranteed to be $O(n \log n)$ in the best, worst, and average cases, where $n$ is the length of the array; and it is **stable**—elements with equal values keep their original relative order (taking from the left half on ties in the merge step is exactly what ensures this). Stability may sound minor, but it is what allows successive sorts by different keys to compose, as we will see with `sorted()` at the end of this chapter.

Can we sort even faster? A comparison-based sort must distinguish among the $n!$ possible orderings of $n$ elements, and each comparison at best halves the possibilities, so at least $\log_2(n!)$ comparisons are necessary. By Stirling's approximation, $\log_2(n!) \approx n\log_2 n - 1.44n$; in other words, comparison sorting has a lower bound of $\Omega(n\log n)$ and cannot go faster.

### Counting Sort

However, certain sorting problems do not require element comparison. Instead, they leverage array indexing, so these non-comparison-based sorting algorithms can break the $\Omega(n\log n)$ comparison lower bound. A prime example is **Counting Sort**.

Suppose we want to sort the integers `[5, 4, 2, 8, 7]`. We first allocate a "counting array" to store frequencies. The size of this counting array must be at least `max(array) + 1` to accommodate all possible values. In our case, the maximum value is `8`, so we allocate an array of size `9` initialized to zeros. Next, we scan the input array: since the first number is `5`, we increment the value at index `5` of the counting array; the second number is `4`, so we increment the value at index `4`, and so on. Once counting is complete, we iterate through the counting array and reconstruct the sorted elements based on their recorded counts.

```python
def counting_sort(arr):
    if not arr:
        return []
    if min(arr) < 0:
        raise ValueError("counting_sort only supports non-negative integers")
    # Find the maximum value in the array to sort
    max_val = max(arr)
    
    # Initialize counting array
    count = [0] * (max_val + 1)

    # Traverse the input array and update the counting array
    for num in arr:
        count[num] += 1

    # Reconstruct the sorted array from the counting array
    sorted_arr = []
    for i, cnt in enumerate(count):
        sorted_arr.extend([i] * cnt)
    
    return sorted_arr

# Test code
arr = [4, 2, 2, 8, 3, 3, 1]
print("Original array:", arr)
sorted_arr = counting_sort(arr)
print("Sorted array:", sorted_arr)
```

Counting Sort runs in $O(n + k)$ time and $O(k)$ space, where $n$ is the number of elements and $k$ is the size of the value range (here, the maximum value plus one). It is only close to linear when $k$ is comparable to $n$. That is precisely its boundary of applicability: for the input `[0, 10**9]`—just two elements—it would try to allocate a counting array a billion entries long and run out of memory.

While Counting Sort is exceptionally fast, its application is highly constrained: it only works on non-negative integers (or data that can map to them), and it becomes impractical if the range of values $k$ is significantly larger than the number of elements $n$ (since it would require excessive memory). Thus, general-purpose comparison-based sorts like Quick Sort remain much more widely used.

## sorted() and Timsort

The hand-written sorting algorithms above are mainly for understanding the principles. In real work, always sort with Python's built-in `sorted()` function or the `list.sort()` method, which use an algorithm called **Timsort**.

Timsort is a hybrid of merge sort and insertion sort, with one key difference from the merge sort written above: instead of blindly chopping the array into blocks, it first scans for stretches that are **already ordered** (called runs). Real-world data is often partially ordered—logs appended by time, a table with a few rows edited—and those existing runs can be used as they are. Runs that are too short are extended to a minimum length (minrun) using insertion sort, and then runs are merged pairwise as in merge sort. Merging has an extra optimization called galloping: when one side wins many times in a row, it switches to binary search and moves whole stretches at once instead of comparing element by element. The result is $O(n\log n)$ in the worst case, but as fast as $O(n)$ on already-sorted or nearly-sorted data.

Timsort is also **stable**: elements with equal values keep their original relative order. This enables a handy technique for multi-key sorting—sort in several passes, first by the secondary key, then by the primary key, and the earlier pass's order survives within equal primary keys. For example, sort by name first and then by department, and within each department the names remain in order.

What you need day to day is its parameters:

```python
students = [('Ming', 90), ('Hong', 85), ('Gang', 90)]

# key says what to sort by: here, the score
print(sorted(students, key=lambda s: s[1]))
# [('Hong', 85), ('Ming', 90), ('Gang', 90)] — the two 90s keep their original order (stable)

# reverse=True for descending order
print(sorted(students, key=lambda s: s[1], reverse=True))

# Sort strings by length
print(sorted(['banana', 'kiwi', 'apple'], key=len))
# ['kiwi', 'apple', 'banana']
```

`key` takes a function that is called once per element and returns the value to compare by. Do not implement descending order by sorting ascending and then reversing with `[::-1]`—that also reverses the order of equal elements, destroying stability; use `reverse=True` instead.

Finally, distinguish the two entry points: `sorted(iterable)` accepts any iterable and returns a **new** list, leaving the original untouched; `list.sort()` is a list method that sorts **in place** and returns `None`. Use the former when you need to keep the original order, the latter to save a copy when you do not.
