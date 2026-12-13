# 数组

## 基本概念

### 一维数组

数组（Array）是计算机科学中的基础数据结构，具有以下特性和定义：

* 固定大小： 数组在创建时具有固定的大小。
* 连续的内存存储： 数组中的所有元素都存储在连续的内存地址中。
* 同一类型的元素： 数组只能存储一种类型的元素，例如：整数数组只能存储整数。这表示数组中每个元素占用内存的大小都一样。
* 索引的时间复杂度是常数： 基于上两条特性，我们可以通过简单的数学计算来直接访问数组中的任何元素： `元素在内存中的地址 = 数组的起始内存地址 + 索引 * 单个元素占用的内存` 访问数组中元素，也就是索引的时间复杂度是 $O(1)$。
* 插入与删除的时间复杂度为线性： 在数组的中间插入或删除元素通常需要移动其他元素，因此这类操作的时间复杂度是 $O(n)$，其中 n 是数组的大小。
* 缓存友好性： 由于数组的连续内存布局，它们通常比其他非连续的数据结构更能利用 CPU 缓存，这可以加速访问速度。

### 多维数组

多维数组，通常称为矩阵或张量，是一个数组，其中每个元素本身都是一个数组。最常见的多维数组是二维数组，但理论上可以有任意数量的维度。每个维度通常被称为一个“轴”。

二维数组是最常见的多维数组形式，通常用于表示矩阵。在二维数组中，每个元素都是一个数组。例如，一个数字表格可以被表示为一个二维数组。二维数组在内存中存储顺序是先放置一行的数据，然后紧接着保存下一行。因为每一行的元素的个数都相同，所以通过元素的索引还是可以立刻计算到元素所在的内存地址。比如一个二维数组，共有 n 行 m 列，需要访问的元素的索引是第 i 行 j 列，那么就可以知道这个 `元素的内存地址 = 数组的起始内存地址 + (m * i + j) * 单个元素占用的内存`。

在三维数组中，每个元素都是一个二维数组。以此类推，可以构建更高维数组。

计算机里存储的图片时最常见的数组格式的数据。黑白图片通常是一个二维数组，其中每个元素代表一个图片像素。彩色图像则通常是一个三维数组，两个维度代表像素的位置，第三个维度代表红、绿和蓝三种颜色。

### Python 中的数组

在 Python 中，列表（list）是一个动态数组，而不是最基本的数组结构。需要注意的是，list 中连续存储的并不是元素本身，而是一排指向元素的**指针**；元素对象本身散布在堆内存的各处。靠着这排连续的指针，list 仍然可以快速地随机访问任何元素，但它不像真正的数组那样缓存友好——访问一串元素时，CPU 要跟着指针到处跳转。这正是下面要讲的 `array` 模块和 NumPy 数组在数值计算中更快的原因之一。区别是列表可以动态调整大小：当我们向 list 添加元素并超出其当前容量时，Python 会分配一个新的、更大的内存块来存储元素，并将旧块中的元素复制到新块中。这是为什么 list 被称为动态数组的原因。由于使用连续内存，向 list 的中间位置插入或从中间位置删除元素需要移动后面的元素，这是一个 $O(n)$ 的操作。但在 list 的末尾添加或删除元素通常是更快的，因为不需要挪动其它元素。

与真正的数组相比，Python 的 list 有一些额外的内存开销：每个元素除了对象本身，还要多占一个指针的位置；而且 list 可能预先分配一些额外的空间来加速后续的元素添加。

至于列表的列表，比如 `[[1, 2, 3], [4, 5]]` 就更不是真正的多维数组了。

在 list 和 NumPy 之间，还有一个常被忽略的中间选项：标准库的 `array` 模块。`array('i', [1, 2, 3])` 创建的是一个真正的数组——元素是同一种 C 类型（这里 `'i'` 表示 C 的 int），紧凑地连续存储，不需要安装任何第三方库；代价是没有向量化运算，往里面放一个浮点数会直接报错。

在 Python 中需要使用数组进行数学计算的时候，一般会使用 NumPy（Numerical Python 的简写）中的 array。np.array 的元素通常都是相同的数据类型（`dtype=object` 时是例外，那样就退化成类似 list 的指针数组了）。np.array 可以是多维的，例如它可以代表向量（1D）、矩阵（2D）或更高维的张量。我们会在[专门一节详细介绍 NumPy](numpy)。

三者的取舍大致如下：

| | list | array 模块 | numpy array |
|---|---|---|---|
| 元素类型 | 任意、可以混杂 | 同一种 C 类型 | 同一种 dtype |
| 存储方式 | 连续的指针数组 | 紧凑连续 | 紧凑连续 |
| 向量化运算 | 无 | 无 | 有 |
| 是否需要第三方库 | 否 | 否 | 是 |

一般编程用 list；想省内存地存一大批同类型数值、又不想引入 NumPy 时用 `array` 模块；做数值计算用 NumPy。在这里，为了简化程序，仍然使用列表演示数组的各种算法。

## 常用的数组操作

### 查找数组中的最大值

这个算法非常直接，首先将数组的第一个元素设置为当前的最大值，然后遍历数组，每次找到一个比当前最大值更大的值时，就更新最大值。最后，函数返回找到的最大值。这种方法的时间复杂度是 O(n)，其中 n 是数组的长度。

```python
def find_max_value(arr):
    """查找数组中的最大值"""
    # 检查输入数组是否为空
    if not len(arr):
        return None
    
    # 设置当前结果为元素第一个值
    max_value = arr[0]
    
    # 遍历数组
    for num in arr:
        if num > max_value:
            # 如果有更大值，就更新当前结果
            max_value = num
            
    return max_value
```

在面试中遇到的类似题目会稍微增加一点难度，比如找第二大的，第三小的数等。但算法还是一样的，找第二大的数，无非就是再增加一个变量，使用两个临时变量分别记录当前最大的和第二大的数。先要和面试官确认清楚的是“第二大”的定义：是**第二大的不同值**（比如 `[5, 5, 3]` 的第二大是 3），还是**排序后排在第二个的值**（同样的数据答案是 5）。有重复最大值时两种定义答案不同，这是这类题最常考的细节。

### 在排序数组中查找目标

如果是在未排序数组中查找，就只能遍历数组，与查找最大值的算法类似。但是对于排序树组，就可以采用二分法来查找了。

二分搜索的基本思路是，每次都检查排序数组的中间元素。如果中间元素正好是目标值，则搜索结束。如果目标值小于中间元素，则在左半部分继续搜索；如果目标值大于中间元素，则在右半部分继续搜索。通过这种方式，每次迭代都会将搜索范围缩小一半，直到找到目标值或确定目标值不在数组中为止。二分搜索不需要查看数组中的每个元素，比线性查找更快。它的时间复杂度是 O(log n)，其中 n 是数组的长度。

```python
def binary_search(sorted_arr, target):
    """返回目标数据在 sorted_arr 中的索引，如果没有找到，则返回 -1"""
    
    left, right = 0, len(sorted_arr) - 1
    
    while left <= right:
        mid = (left + right) // 2  # 中间位置的索引
        
        if sorted_arr[mid] == target:
            return mid             # 找到目标
        elif sorted_arr[mid] < target:
            left = mid + 1         # 搜索右半部分
        else:
            right = mid - 1        # 搜索左半部分
            
    return -1                      # 目标没有找到

# 示例
sorted_arr = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
target = 7

index = binary_search(sorted_arr, target)
if index != -1:
    print(f"目标数据 {target} 的索引是 {index}")
else:
    print(f"目标数据 {target} 没有找到")
```

我们也经常会看到用递归方法实现的二分查找：

```python
def binary_search_recursive(sorted_arr, target, left, right):
    if left > right:
        return -1
    mid = (left + right) // 2
    if sorted_arr[mid] == target:
        return mid
    elif sorted_arr[mid] > target:
        return binary_search_recursive(sorted_arr, target, left, mid - 1)
    else:
        return binary_search_recursive(sorted_arr, target, mid + 1, right)
```

实际工作中不必自己手写二分查找，标准库的 `bisect` 模块已经实现好了：

```python
import bisect

sorted_arr = [1, 3, 3, 5, 7]
print(bisect.bisect_left(sorted_arr, 3))   # 1，第一个 3 的位置
print(bisect.bisect_right(sorted_arr, 3))  # 3，最后一个 3 之后的位置

# insort 把新元素插入到保持有序的位置
bisect.insort(sorted_arr, 4)
print(sorted_arr)  # [1, 3, 3, 4, 5, 7]
```

`bisect_left` 和 `bisect_right` 的区别只在有重复元素时：前者返回相等元素中最左边的位置，后者返回最右边之后的位置。需要注意 `insort` 的查找部分是 $O(\log n)$，但插入时要移动后面的元素，整体仍是 $O(n)$——它适合“偶尔插入、经常查找”的场景，不适合当作优先队列用（那是[堆](tree#堆)的活儿）。

### 旋转平移

向右旋转平移一个位置，表示把数组所有的元素向右移动一个位置，同时把原来最右边的数据挪到数组最左侧。假设我们要编写一个程序，把数组中所有的元素向右旋转移动 k 个位置。这个问题有几种不同实现方式：

#### 朴素方法

最直接的方法就是每一轮都把所有元素向右移动一个位置，重复 k 轮即可。

```python
def rotate_naive(nums, k):
    n = len(nums)
    if n == 0:
        return
    k = k % n  # 防止 k 比数组长度还大
    for _ in range(k):
        previous = nums[-1]
        for i in range(n):
            nums[i], previous = previous, nums[i]

nums = [1,2,3,4,5,6,7]
rotate_naive(nums, 3)
print(nums)  # Output: [5,6,7,1,2,3,4]
```

时间复杂度：每次旋转操作需要 $O(n)$ 时间，我们旋转 k 次，因此总的时间复杂度为 $O(nk)$。但在最坏的情况下，例如 k 接近 n/2，时间复杂度为 $O(n^2)$。 空间复杂度：我们只用了一个额外的变量 previous，因此空间复杂度为 $O(1)$。

#### 使用额外的数组

```python
def rotate_with_extra_array(nums, k):
    n = len(nums)
    if n == 0:
        return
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

这个方法利用一个临时数组存放数据，因为我们可以直接计算出移动后，每个元素的新位置，所以可以直接把原来的数据拷贝到新数组中它移动后应该在的位置上。时间复杂度：首复制原数组到一个新的数组，这需要 $O(n)$ 时间。然后再将数据从新数组复制回原数组也需要 $O(n)$ 时间。因此，总的时间复杂度为 $O(n)$。空间复杂度：因为创建了一个额外的数组 rotated 来存储旋转后的数据，因此空间复杂度为 $O(n)$。与上一个算法相比，这个算法是以空间换时间。

#### 三次翻转

```python
def reverse(nums, start, end):
    while start < end:
        nums[start], nums[end] = nums[end], nums[start]
        start, end = start + 1, end - 1

def rotate_with_reversal(nums, k):
    n = len(nums)
    if n == 0:
        return
    k = k % n
    reverse(nums, 0, n - 1)
    reverse(nums, 0, k - 1)
    reverse(nums, k, n - 1)

nums = [1,2,3,4,5,6,7]
rotate_with_reversal(nums, 3)
print(nums)  # Output: [5,6,7,1,2,3,4]
```

这个算法首先定义了一个 reverse 函数，这是一个辅助函数，他通过对调数组中前后对应位置的元素，把数组内所有的元素反向排列。在主函数内通多三次翻转，完成旋转平移。第一次是把整个数组翻转，比如 `[1,2,3,4,5,6,7]` 翻转后得到 `[7,6,5,4,3,2,1]`。第二次翻转前 k 个元素，比如 k=3，翻转之后得到 `[5,6,7,4,3,2,1]`。最后反转剩下的元素。得到 `[5,6,7,1,2,3,4]`。这种方法的核心思想是：通过合适的翻转可以将数组旋转到指定的位置，而无需逐个移动元素。

时间复杂度：每次翻转的时间复杂度为 $O(n)$。我们进行了三次翻转操作，总的时间复杂度还是 $O(n)$。空间复杂度：因为只使用了一些常数空间来存储索引和进行交换操作，因此空间复杂度为 $O(1)$。

### 查找重复元素

检查一个数组中是否有重复元素，解决这个问题，也有多种方法，要根据具体的需求选择算法。最直观的算法是使用集合。由于集合不允许重复，因此如果将数组的元素逐一添加到集合的过程中，某个元素已经在集合中，那么它就是一个重复元素。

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
print(find_duplicates(nums))  # 输出类似 [1, 2, 5]，但顺序不保证（来自 set 的迭代顺序）
```

时间复杂度: 遍历整个数组的时间复杂度是 $O(n)$，集合的查找和插入平均是 $O(1)$（最坏情况下冲突严重时会退化，见[哈希表一章](hashtable)），所以总时间复杂度平均是 $O(n)$。空间复杂度:最坏情况下，数值中没有重复，需要把每个元素都插入到集合中，相当把所有元素复制一份，所以空间复杂度是 $O(n)$。


### 合并两个有序数组


要合并两个有序数组，我们可以使用双指针技术。

```python
def merge_sorted_arrays(nums1, nums2):
    # 用于存放结果
    merged = []
    
    # 当前位置指向两个数组的起始位置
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

在上面的程序中，开始时，定义了两个指针，p1 和 p2，分别指向 nums1 和 nums2 的开始位置。我们在一个循环中执行以下步骤，直到 p1 或 p2 中的一个到达其数组的末尾为止：比较 nums1[p1] 和 nums2[p2]。将较小的元素追加到 merged 列表中，并递增对应的指针（p1 或 p2）。

当某个指针达到数组结尾，把另一个数组剩下的数据追加到结果数组尾部即可。

时间复杂度：上面程序要把两个数组中每个元素都处理一遍，因此时间复杂度是 $O(m+n)$，m 和 n 分别上两个数组的长度。空间复杂度同样是 $O(m+n)$，因为要把每个元素都复制到新数组中。

### 双指针与滑动窗口

上面合并有序数组用到的“两个指针各走各的”，是一个可以提炼出来的通用模式，叫**双指针**。除了两个数组各一个指针，还有一种常见形态是同一数组两端各一个指针、向中间靠拢。比如在有序数组中找两个数之和等于目标值：

```python
def two_sum_sorted(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        s = nums[left] + nums[right]
        if s == target:
            return (left, right)
        elif s < target:
            left += 1    # 和太小，左指针右移让和变大
        else:
            right -= 1   # 和太大，右指针左移让和变小
    return None

print(two_sum_sorted([1, 2, 4, 7, 11], 9))  # (1, 3)，即 2 + 7
```

因为数组有序，每比较一次就能排除掉一整行或一整列的组合，所以只需 $O(n)$，而不是双重循环的 $O(n^2)$。

双指针的另一个变体是**滑动窗口**：两个指针圈出一段连续区间（窗口），右端不断扩张、左端按需收缩，窗口内维护某种统计量。比如求长度为 k 的连续子数组的最大和：

```python
def max_sum_k(nums, k):
    window = sum(nums[:k])   # 先算第一个窗口
    best = window
    for i in range(k, len(nums)):
        # 窗口右移一位：加上新进来的，减去离开的
        window += nums[i] - nums[i - k]
        best = max(best, window)
    return best

print(max_sum_k([2, 1, 5, 1, 3, 2], 3))  # 9，即 5 + 1 + 3
```

如果每个窗口都重新求和，复杂度是 $O(nk)$；滑动窗口每移动一步只做一次加减，降到 $O(n)$。“连续子数组 + 某种最值/条件”这类题，基本都可以先往滑动窗口上想。

## 排序

在面试中，关于数组讨论的最多的可能各种排序算法了。

### 基本算法

最简单的排序算法是下面这三种。以下统一按**从小到大**（升序）排序来讲，代码也是升序的。比如有一堆苹果，需要我们按照个头从小到大排序。我们可以：
* 我们通常会先把里面最小的一个挑出来，摆在眼前；然后再从剩下苹果里面挑一个最小的，排在第二；再挑第三个……这种排序算法叫做**选择排序**（Selection Sort）。
* 也有的人喜欢用另一种方式排序：从那堆苹果里随便拿一个出来，摆在眼前；再随便拿一个苹果，跟眼前的比较一下，如果新拿的苹果更小，就排前面，否则排后面；再拿来一个苹果跟眼前所有苹果一一比较，把新苹果插在一个比前面大比后面小的位置上……这种排序算法叫做**插入排序**(Insertion Sort)。
* 还有一种类似的算法叫做**冒泡排序**（Bubble Sort）：假设我们面前有一排没有排序的苹果，我们先比较最左边两个苹果，如果左边一个小，就不动，如果左边的更大，就调换两个苹果的位置；再比较第二第三个苹果，同样左边更大就调换；再比较第三第四个苹果……这样一轮下来，我们就可以保证最大的苹果被挪到了最右边了；如果同样的操作再来一轮，就能保证第二大的苹果被挪到了右边第二的位置；同样操作 n 轮后，n 个苹果就都被排序好了。

这三种算法的实现代码也都非常简单直观：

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

在编写排序算法的时候，为了节省资源，应该尽量直接在原数组上进行修改，而不是另外开辟一块内存保存排序结果。

Pythora 星球最受欢迎的是冒泡排序，因为这里都是懒人，而冒泡程序最简短。以上这三种排序算法，每摆放好一个元素，都要去比较或者挪动其它所有剩下的元素。为了把 n 个数据排序，需要运行 n 轮，每轮又要进行平均 n/2 个操作。总体来看，算法时间复杂度达到了平方级别，也就是 $O(n^2)$。如果读者用一个大的数组去测量一下的话，就会发现，上面几种算法比 Python 内置的 `sorted()` 慢很多（本章末尾会介绍它用的 Timsort 算法）。慢在哪里呢？上面三个算法慢在：其实排序并不需要把每一个元素都跟其它所有的元素进行比较。比如有 a, b, c 三个数，如果已经发现 a > b，b > c，那么就不需要再去比较 a 和 c 的大小了。就是这些这多出来的比较运算，拉低了上面几个算法的效率。

### 快速排序

有一些算法针对上面问题做了优化，去除了多余的比较。其中最有代表性的是**快速排序**（Quick Sort）算法：还是以苹果排序为例，我们先从一堆苹果里随便拿出一个做基准，把所有其它的苹果都跟它比较。比它小的所有苹果都放在它左边；比它大的所有苹果都放在它右边。这样，桌上苹果分成了中间一个，左边一堆，右边一堆。我们能够确定，左边这堆任何一个苹果都必定小于右边一堆苹果中的任意一个。所以任何一个左边的苹果都不必再和右边的任何一个苹果去比较了。我们接下来再从左边这一小堆苹果中随机拿出一个做基准，按照上述方法，把左边这一堆分成更小的三堆；之后再对右边那一小堆苹果也做同样的操作。依次递推，直到每一小堆都只有一个苹果的时候排序就完成了。


```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort(left) + middle + quick_sort(right)

# 测试代码
arr = [3, 6, 8, 10, 1, 2, 1]
print("Original array:", arr)
sorted_arr = quick_sort(arr)
print("Sorted array:", sorted_arr)
```

注意：上面的 Python 实现为了代码简洁，使用了额外的列表空间，并非原地排序。在对空间敏感的场景下，标准的快速排序应通过索引交换在原数组上进行。

快速排序去除了大量没必要的比较，平均时间复杂度降低到了 $O(n\log_2 n)$。不过要说明的是，它并不是今天各语言内置排序的主流选择：Python 和 JavaScript 的内置排序用的是 Timsort（见本章末尾），Java 对对象排序用 TimSort、对基本类型用双轴快速排序，C++ 的 `std::sort` 用的是 introsort（快速排序、堆排序和插入排序的混合）。快速排序仍然是理解分治思想的经典例子，面试中也常被问到。

快速排序有一个严重问题：最坏情况会退化到 $O(n^2)$。但最坏情况是否出现，取决于**基准（pivot）的选取策略**与输入的配合。上面代码取中间元素作基准，输入已经排好序时恰好每次都对半分，反而是最理想的情况。真正危险的是固定取第一个（或最后一个）元素作基准、而输入又已经基本有序的时候：每次分出的两组极不对称，一边只有一个元素，剩下的全在另一边，需要分组接近 n 次，时间复杂度退化到 $O(n^2)$，递归深度也达到 n。所以实际实现里通常随机选基准，或者用“三数取中”等办法来避免这种退化。

### 归并排序

还记得上面有个示例，介绍了合并两个有序数组吧。归并算法的核心就是合并两个有序数组。我们可以把一个数组的每个元素都看成是一个数组，因为数组中只有一个元素，可以认为是已经排序的。然后把这些小数组们两两配对，进行有序合并。这时候数组的数量减半，但每个数组长度增加一倍。继续对产生的数组两两配对，有序合并。重复这一过程，直到最后所有元素合并成一个数组。

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = arr[:mid]
    right = arr[mid:]

    # 递归地排序左右两个子序列
    left = merge_sort(left)
    right = merge_sort(right)

    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0

    # 当左右两个序列都有值时，进行合并操作
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:  # 相等时先取左半的，保证排序稳定
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    # 如果左序列还有剩余，则加入结果
    while i < len(left):
        result.append(left[i])
        i += 1

    # 如果右序列还有剩余，则加入结果
    while j < len(right):
        result.append(right[j])
        j += 1

    return result

# 测试归并排序
arr = [38, 27, 43, 3, 9, 82, 10]
sorted_arr = merge_sort(arr)
print(sorted_arr)  # 输出: [3, 9, 10, 27, 38, 43, 82]
```

与快速排序相比，归并排序的算法实现起来更复杂一些。但是它也有明显优点：它在最坏、最好和平均情况下的时间复杂度都是 $O(n\log_2 n)$，其中 n 是序列的长度；而且它是**稳定**排序——值相等的元素，排序后保持原来的相对顺序（上面合并时相等先取左半，就是为了这一点）。稳定性看似不起眼，却是实际工作中多轮排序能叠加效果的前提，本章末尾讲 `sorted()` 时还会提到。

排序还能再快一些吗？如果是通过比较数组中元素的大小来排序，n 个数据有 $n!$ 种可能的排列，每次比较最多排除一半，所以至少要比较 $\log_2(n!)$ 次。由斯特林公式，$\log_2(n!) \approx n\log_2 n - 1.44n$，也就是说比较排序的时间复杂度下界是 $\Omega(n\log n)$，无法再快了。

### 计数排序

有些特殊的排序问题，不需要对数据进行比较，而是可以通过索引来排序，所以这些排序算法可以突破比较排序 $\Omega(n\log n)$ 的下界。其中比较有代表性的是计数排序（Counting Sort）。

比如我们需要给下面这样一组整数排序： 5, 4, 2, 8, 7，那么我们就可以先创建一个用于计数的数组（这也是计数排序名称的由来），这个计数用的数组长度一定要大于原来数组中最大的那个元素的数值。比如上面的例子中，需要排序的几个数中最大的是 8，那么我们就可以开辟一个长度为 10 的数组用来计数。接下来，挨个查看需要排序的数据，第一个数是 5，那么就把计数数组第 5 个元素加一；第二个数是 4，就把计数数组第 4 个元素加一…… 当计数完毕之后，按照计数数组记录的情况从前到后构造一个新的数据数组出来，就是排好序的数据数组了。

```python
def counting_sort(arr):
    if not arr:
        return []
    if min(arr) < 0:
        raise ValueError("counting_sort 只支持非负整数")
    # 找到待排序数组中的最大值
    max_val = max(arr)
    
    # 初始化计数数组
    count = [0] * (max_val + 1)

    # 遍历待排序数组，更新计数数组
    for num in arr:
        count[num] += 1

    # 从计数数组生成排序后的数组
    sorted_arr = []
    for i, cnt in enumerate(count):
        sorted_arr.extend([i] * cnt)
    
    return sorted_arr

# 测试代码
arr = [4, 2, 2, 8, 3, 3, 1]
print("Original array:", arr)
sorted_arr = counting_sort(arr)
print("Sorted array:", sorted_arr)
```

计数排序的时间复杂度是 $O(n + k)$，其中 n 是元素个数，k 是值域大小（这里就是最大值加一）；空间复杂度是 $O(k)$。只有当 k 与 n 同量级时，它才近似于线性时间。这也正是它的适用边界：计数排序只适用于值域不大的整数。如果输入是 `[0, 10**9]`，只有两个元素，却要开辟十亿长度的计数数组，立刻就爆内存了。相比之下，快速排序能给任何可以比较的对象排序。所以计数排序快则快矣，应用范围远没有比较排序那么普及。


## sorted() 与 Timsort

前面手写的排序算法主要是为了理解原理。实际工作中排序一律用 Python 内置的 `sorted()` 函数或列表的 `list.sort()` 方法，它们采用的是一种名为 **Timsort** 的算法。

Timsort 是归并排序和插入排序的混合，但和上面手写的归并排序有一个关键区别：它不把数组盲目切成小块，而是先扫描一遍，找出其中**已经有序的片段**（称为 run）。现实世界的数据往往是部分有序的——比如日志按时间追加、表格只改了几行——这些现成的 run 可以直接利用。太短的 run 会用插入排序补齐到一个最小长度（minrun），然后再像归并排序那样把 run 两两合并；合并时还有一个叫 galloping（疾驰模式）的优化：当一边连续多次胜出时，就用二分查找整段搬运，跳过逐个比较。因此 Timsort 在最坏情况下是 $O(n\log n)$，而对已经有序或接近有序的数据可以快到 $O(n)$。

Timsort 还是**稳定**排序：值相等的元素保持原来的相对顺序。这带来一个很实用的技巧——多关键字排序可以分几轮做，先按次要关键字排，再按主要关键字排，前一轮的顺序不会被打乱。比如先按姓名排、再按部门排，同一部门内仍然保持姓名顺序。

日常使用需要掌握的是它的参数：

```python
students = [('小明', 90), ('小红', 85), ('小刚', 90)]

# key 指定按什么排序：这里按成绩
print(sorted(students, key=lambda s: s[1]))
# [('小红', 85), ('小明', 90), ('小刚', 90)]，两个 90 分保持原顺序（稳定）

# reverse=True 降序
print(sorted(students, key=lambda s: s[1], reverse=True))

# 按字符串长度排序
print(sorted(['banana', 'kiwi', 'apple'], key=len))
# ['kiwi', 'apple', 'banana']
```

`key` 接收一个函数，对每个元素只调用一次，返回用于比较的关键字。注意不要用 `reverse=True` 之外的方式实现降序，比如先升序再 `[::-1]` 反转——那样会把相等元素的顺序也反过来，破坏稳定性。

最后区分两个入口：`sorted(iterable)` 接受任何可迭代对象，返回一个**新的**列表，原数据不变；`list.sort()` 是列表的方法，**原地**排序并返回 `None`。需要保留原顺序时用前者，不需要时用后者可以省一份拷贝。
