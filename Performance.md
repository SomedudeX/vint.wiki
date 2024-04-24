Large numbers, due to their nature, requires more computational power to work with. However, because of my lack of algorithmic and programming knowledge and skill as well as the fact that this is the first library for C++ that I've written, I have thus far been unable to get very good results. This page will serve as a rough breakdown of the performance that you will get out of using various features in this library. 

Additionally, although it may not be a fair comparison, the majority of this page will feature comparisons between the performance of this library and the performance of Python's implementation of [arbitrary precision integers](https://peps.python.org/pep-0237/), since this library is inspired by Python. 

## Addition Performance

In the following performance test, we are repeatedly adding a variable to itself n times, effectively achieving exponential growth (2<sup>n</sup>). We can then test the performance of the addition operator using the code snippets below (demonstrated in both Python and C++): 

```cpp
int main() {
    int N = 1000;

    vint::Int a = 1;
    std::chrono::steady_clock::time_point add_beg = std::chrono::steady_clock::now();
    for (int i = 0; i < N; i++) { a += a; }
    std::chrono::steady_clock::time_point add_end = std::chrono::steady_clock::now();

    std::cout << "Addition took " <<
        std::chrono::duration_cast<std::chrono::milliseconds> (add_end - add_beg).count() << "ms";
}
```

```py
N = 1000

a = 1
add_beg = time.perf_counter_ns()
for i in range(N): a += a
add_end = time.perf_counter_ns()
print(f"Addition took {(add_end - add_beg) / 1000:.0f}ms")
```

The following chart shows the performance difference between the vint library and Python's int object when N grows. 

| N         | Vint addition    | Python addition    |
|:----------|-----------------:|-------------------:|
| 1,000     | 467μs            | 77μs               |
| 10,000    | 27ms             | 2ms                |
| 100,000   | 943ms            | 176ms              |
| 1,000,000 | 86,918ms         | 17,474ms           |

## Conversion Performance

Because conversion to string is the only way to print without integer overflow in c++, the conversion performance will be focused on only integer to string conversion. We can use the `to_string()` methods for vint or the `str()` function for Python. The following chart shows the performance differences between vint and Python in conversion from integer to string type. The leftmost column depicts the numbers of digits in base-10 that the number has:

| Digits    | Vint addition    | Python addition    |
|:----------|-----------------:|-------------------:|
| 300       | 1,328μs          | 2μs                |
| 3,000     | 60,586μs         | 123μs              |
| 30,000    | 4,406ms          | 13ms               |
| 300,000   | 445,600ms        | 36ms               |

As one can tell, vint's integer to string conversion function is exponentially slower than Python's implementation. This is one area (who knew) that vint could improve. 