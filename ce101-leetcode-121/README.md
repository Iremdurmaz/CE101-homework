 CE101 � LeetCode 121: Best Time to Buy and Sell Stock

Student: �rem durmaz 
Student ID: 240170047


## Files

- `original.c` — starter implementation from the assignment, with the two original tests.
- `optimized_time.c` — one-pass implementation with the original and two additional test cases.
- `optimized_space.c` — the same one-pass implementation, which uses constant auxiliary space.
- `report.pdf` 
- `screenshots/
## Compile and run

With GCC in C99 mode:

```sh
gcc -std=c99 -Wall -Wextra original.c -o original
./original

gcc -std=c99 -Wall -Wextra optimized_time.c -o optimized_time
./optimized_time

gcc -std=c99 -Wall -Wextra optimized_space.c -o optimized_space
./optimized_space
```

Expected `original.c` output:

```text
Test 1: 5
Test 2: 0
```

Expected optimized output:

```text
Test 1: 5
Test 2: 0
Test 3: 0
Test 4: 6
```

These are expected outputs. Replace them with your own verified results if they differ, and include your own screenshots as assignment evidence.

## Complexity

| Version | Time | Auxiliary space |
|---|---:|---:|
| Starter | O(n²) | O(n) |
| One-pass improvement | O(n) | O(1) |




