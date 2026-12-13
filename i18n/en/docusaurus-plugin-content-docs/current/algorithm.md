# Simple Algorithms and Data Structures

Niklaus Wirth, the Turing Award winner and creator of the Pascal programming language, famously proposed the formula: `Program = Algorithm + Data Structure`. Data structures focus on the most effective ways to organize data for specific tasks, while algorithms define the step-by-step methods to solve those tasks. Together, they form the core of any software application. While modern software engineering is broader than this formula suggests, it captures the essential nature of programming. Consequently, algorithms and data structures remain the most common topics in technical job interviews.

As the pillars of computer science, algorithms and data structures are vast fields that typically require dedicated, multi-semester study. In this chapter, we will introduce a few foundational concepts and structures, primarily to demonstrate how they are implemented using clean Python syntax.

## Time Complexity

To measure the efficiency of an algorithm, we look at its complexity, which is split into two categories:
* **Time Complexity**: The number of operations required to execute an algorithm, which directly determines its execution speed.
* **Space Complexity**: The amount of memory required during execution.

In modern computing, memory is cheap and abundant, whereas CPU performance improvements are harder to achieve. Consequently, developers usually prioritize optimizing time complexity over space complexity.

Time complexity is expressed as a mathematical function of the input size. An algorithm with high complexity experiences a dramatic increase in operations when the input grows even slightly. Conversely, a low-complexity algorithm scales efficiently as data increases. Time complexity is highly dependent on the problem itself: some tasks are inherently simple to solve, while others have no known low-complexity solutions. Therefore, comparing time complexity is only meaningful when evaluating different algorithms designed to solve the same problem.

We express time complexity using **Big O notation** (denoted by the capital letter $O$), where $n$ represents the input size (such as the number of elements in a list).

* **$O(1)$ (Constant Time)**: The algorithm takes the same number of operations to complete regardless of the input size $n$.
* **$O(n)$ (Linear Time)**: The number of operations grows proportionally to the input size $n$.
* **$O(n^2)$ (Quadratic Time)**: The number of operations is proportional to the square of the input size (common in nested loops). Similarly, $O(n^3)$ represents cubic time complexity.

### Some Examples

#### Linear Time 

```python
def linear_time(arr):
    for item in arr:
        print(item)

arr = [1, 2, 3, 4, 5]
linear_time(arr)
```

In this code, the `linear_time` function iterates through every element in the list exactly once, yielding a time complexity of $O(n)$.

#### Quadratic Time 
 
```python
def quadratic_time(arr):
    for i in arr:
        for j in arr:
            print(i, j)

arr = [1, 2, 3, 4, 5]
quadratic_time(arr)
```

Because this function contains nested loops that both iterate over the same list, its time complexity is $O(n^2)$.

These are examples of **polynomial time complexities**. Algorithms in this category are generally considered practical and scalable. However, if an algorithm's complexity exceeds polynomial growth—such as factorial time $O(n!)$—it quickly becomes unusable for practical input sizes. Do not confuse the size of the result with the amount of work: computing the factorial $n!$ itself takes only $n$ multiplications, i.e. $O(n)$ time. $O(n!)$ describes problems like enumerating all permutations of $n$ elements—there are $n!$ of them, so merely listing them takes that many steps.

Another highly inefficient class is **exponential time** $O(2^n)$. We previously saw a naive recursive [Fibonacci sequence algorithm](recursive#calculating-the-fibonacci-sequence); its actual complexity is $\Theta(\varphi^n)$ with $\varphi \approx 1.618$ (often loosely written as the upper bound $O(2^n)$). For such algorithms, a standard computer will struggle to compute results for input values greater than 30. At the end of this chapter we will see how dynamic programming brings this problem down to $O(n)$. Naturally, even when staying within polynomial bounds, we always strive to find the algorithm with the lowest possible complexity.

## Determining Prime Numbers

Let's examine the complexity of prime factorization. If we have a number $n$ that is the product of two prime numbers, how long does it take to find those factors?

To illustrate, suppose the two primes are $17$ and $19$. Multiplying them is simple: $17 \times 19 = 323$. For ordinary-sized integers, multiplication can be treated as constant time, $O(1)$; but note this only holds for numbers that fit in a CPU register. Python integers have arbitrary precision, and multiplying two thousand-digit numbers takes work that grows with the number of digits (CPython uses the Karatsuba algorithm for large multiplications). It is not truly $O(1)$—it is merely far faster than the factoring we are about to discuss.

Factoring $323$ back into its prime components is much harder. We must check divisibility starting from the smallest prime ($2$), then $3$, $5$, and so on, until we reach $17$. In the worst case—where $n$ is the product of two primes of similar size—we must test divisors up to about $\sqrt{n}$, so trial division needs on the order of $\sqrt{n}$ divisions. Skipping even numbers and other obvious non-primes speeds this up by a constant factor, but the order of magnitude stays $\sqrt{n}$.

Here is the key point: the input size of such a problem is not the value $n$ itself, but its number of digits, i.e. $\log n$. Performing $\sqrt{n}$ trial divisions is $2^{(\text{digits})/2}$ operations—**exponential** in the input length. This is the real source of RSA's security below: each extra digit more than doubles the factoring work, while the work of multiplying grows only slowly.

This asymmetric relationship between multiplication and factoring forms the foundation of modern cryptography. The **RSA encryption algorithm** relies on the fact that multiplying two primes is easy, while factoring their product back is infeasible. In outline:

1. User A picks two large primes $p$ and $q$, computes $n = p \times q$, chooses a public exponent $e$, and gives $(n, e)$ to User B as the **public key**. The public key can be shared openly; an eavesdropper C intercepting it gains nothing.
2. User B encrypts a message with the public key and sends it to A.
3. A decrypts with $(n, d)$, where the private exponent $d$ is derived from $p$ and $q$. Note that decryption does not use the two primes directly, but the exponent $d$ computed from them. C knows only $n$ and $e$; to recover $d$, C must first factor $n$ into $p$ and $q$.

In real deployments, $n$ is typically 2048 bits long (so $p$ and $q$ are each about 1024 bits, around $10^{308}$), and factoring a number that large is beyond reach for the foreseeable future. By contrast, primes of size $10^{10}$ (about 34 bits) give a product of only about 67 bits, which an ordinary computer factors in milliseconds—no security at all.

This approach raises a new problem: how does User A find two massive prime numbers? A cannot select them from a precompiled table, as an attacker could use the same table. If A generates a random large number, how can they verify it is prime? Using trial division would take just as long as the attacker's search, which is impractical.

Fortunately, there are highly efficient **primality tests** that can determine if a number is prime in polynomial time. For instance, **Fermat's Little Theorem** states that if $p$ is a prime number and $a$ is any integer not divisible by $p$, then:
$$a^{p-1} \equiv 1 \pmod p$$
(In other words, $a^{p-1} - 1$ is divisible by $p$). We can use this theorem to test if a number is prime.

Two important caveats apply to this test:
1. **It is only a probabilistic test**: Fermat's Little Theorem says "if $p$ is prime, then $a^{p-1} \equiv 1 \pmod p$ for every $a$ coprime to $p$"—the converse does not hold. Some composite numbers also satisfy the formula. Testing several bases (e.g., $a \in \{2, 3, 5, 7, 11\}$) rules out most of them, but **Carmichael numbers** (such as 561 and 252601) satisfy the formula for *every* coprime base, so no number of extra bases can exclude them. Passing the Fermat test only means "probably prime", never a guarantee.
2. **Modular Exponentiation**: Because $a^{p-1}$ would yield an astronomically large number that exceeds system memory, we must perform the exponentiation using modular arithmetic. By taking the remainder (modulo $p$) at each step of the calculation, we keep the numbers small and prevent arithmetic overflow.

The code for this algorithm is as follows:

```python
def modular_exponentiation(base, exponent, modulus):
    """
    Calculate (base ** exponent) % modulus
    Uses the Square-and-Multiply algorithm
    """
    result = 1
    base %= modulus
    while exponent > 0:
        # If the exponent is odd, multiply the current base into the result
        if exponent % 2 == 1:
            result = (result * base) % modulus
        # Halve the exponent (bit shift), square the base
        exponent //= 2  # or exponent >>= 1
        base = (base * base) % modulus
    return result

def is_prime(n):
    if n < 2:
        return False
    for a in [2, 3, 5, 7, 11]:
        if n == a:
            return True
        if modular_exponentiation(a, n - 1, n) != 1:
            return False
    return True
```

Using this program, we can quickly scan for prime numbers. For example, starting our search from one billion, we instantly identify `1,000,000,007` as a prime.

Using Python's built-in functions, we can further simplify the above algorithm:

```python
def is_prime(n):
    """
    Use Fermat primality test to determine whether n is prime.
    """
    if n < 2:
        return False
    
    # Select the first few small primes as bases for testing
    # The more bases tested, the more reliable the result (but cannot rule out Carmichael numbers)
    for a in [2, 3, 5, 7, 11]:
        if n == a:
            return True
        # pow(a, b, m) computes (a ** b) % m
        if pow(a, n - 1, n) != 1:
            return False
            
    return True
```

Both `is_prime` versions above are Fermat tests, and both misclassify Carmichael numbers as prime: `is_prime(252601)` returns `True`, yet $252601 = 41 \times 61 \times 101$ is composite. In practice, the stronger **Miller-Rabin primality test** is used instead. It is also probabilistic in general, but no composite number fools every base; moreover, for integers below $2^{64}$ there is a known fixed set of bases that makes the result **deterministic**:

```python
def is_prime(n):
    """Deterministic Miller-Rabin test, valid for n < 2**64."""
    if n < 2:
        return False
    # Trial-divide by small primes first to reject most composites quickly
    for p in [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37]:
        if n % p == 0:
            return n == p
    # Write n - 1 as d * 2**r with d odd
    d, r = n - 1, 0
    while d % 2 == 0:
        d //= 2
        r += 1
    # This set of bases is deterministic for all 64-bit integers
    for a in [2, 325, 9375, 28178, 450775, 9780504, 1795265022]:
        if a % n == 0:
            continue
        x = pow(a, d, n)
        if x == 1 or x == n - 1:
            continue
        for _ in range(r - 1):
            x = x * x % n
            if x == n - 1:
                break
        else:
            return False  # Found a witness: n is composite
    return True

print(is_prime(252601))      # False: a Carmichael number the Fermat test misses
print(is_prime(1000000007))  # True
```

The primes needed for RSA have thousands of bits, beyond the 64-bit range. Miller-Rabin still applies there, just with a probabilistic conclusion: testing a handful of random bases drives the error probability far below the chance of a hardware fault, which is more than good enough in practice.

## Space Complexity

Space complexity describes the amount of memory an algorithm consumes relative to the size of the input data. Like time complexity, it is expressed using Big O notation to show how memory usage scales.

### Some Examples

#### Constant Space 

```python
def constant_space(arr):
    total = 0
    for item in arr:
        total += item
    return total

arr = [1, 2, 3, 4, 5]
sum = constant_space(arr)
print(sum)
```

In this code, regardless of the size of the input list `arr`, the `constant_space` function only allocates a single integer variable `total` to accumulate the sum, resulting in $O(1)$ space complexity.

#### Linear Space 
 
```python
def linear_space(n):
    # Create a list containing n elements, occupying O(n) space
    return list(range(n))

n = 5
result = linear_space(n)
print(result)
```

This function generates a list of size $n$, meaning its memory consumption grows linearly with the input, resulting in a space complexity of $O(n)$.

## An Introduction to Dynamic Programming

Earlier we noted that the naive recursive Fibonacci algorithm runs in $\Theta(\varphi^n)$ time. The culprit is not recursion itself but **repeated work**: computing `fib(5)` requires `fib(4)` and `fib(3)`, and computing `fib(4)` requires `fib(3)` all over again. Subproblems are re-solved exponentially many times.

**Dynamic programming** (DP) targets exactly this situation—a problem that decomposes into overlapping subproblems: solve each subproblem once, store the answer, and look it up afterwards. The easiest form is **memoization**, i.e. adding a cache to the recursive function. The standard library's `functools.lru_cache` does precisely this (see [the caching section of the decorators chapter](decorator#caching-function-results)):

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(50))  # 12586269025, computed instantly
```

With the cache, each `fib(k)` is genuinely computed only once, so the total time drops to $O(n)$, at the cost of $O(n)$ cache space (plus the recursion stack).

If you also want to save that space, rewrite the recursion as an **iteration** from the smallest subproblem upward, keeping only the last two values:

```python
def fib_iter(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

print(fib_iter(50))  # 12586269025
```

This version runs in $O(n)$ time and $O(1)$ space. The three versions together illustrate the DP mindset: first see how the subproblems overlap, then choose between top-down memoization and bottom-up iteration. Classic problems such as climbing stairs, knapsack, and longest common subsequence all follow the same pattern.
