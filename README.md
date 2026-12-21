# DSA_Cpp

C++ solutions to **Striver's A2Z DSA Sheet**, written as I work through the course.

## Resources

| Resource | Link |
|----------|------|
| A2Z DSA Sheet (problems and tracker) | [takeUforward](https://takeuforward.org/prep-hub/strivers-a2z-dsa-sheet) |
| A2Z DSA Course (video playlist) | [YouTube](https://youtube.com/playlist?list=PLgUwDviBIf0oF6QL8m22w1hIDC1vJ_BHz) |

## Approach

The course teaches the logic in pseudocode, so I implement every solution in C++ myself. For each topic I watch the lecture, attempt the sheet's problems on my own first, and refer to the editorial only after a genuine attempt.

Each solution file begins with a short comment noting the approach and its time and space complexity.

## Progress

Per-problem progress is tracked on the takeUforward dashboard. This table tracks sections.

| # | Section | Problems | Status |
|---|---------|----------|--------|
| 01 | Beginner Problems | 83 | ⬜ |
| 02 | Sorting | 7 | ⬜ |
| 03 | Arrays | 32 | ⬜ |
| 04 | Hashing | 6 | ⬜ |
| 05 | Binary Search | 32 | ⬜ |
| 06 | Strings (Basic and Medium) | 7 | ⬜ |
| 07 | Recursion | 22 | ⬜ |
| 08 | Linked List | 49 | ⬜ |
| 09 | Bit Manipulation | 14 | ⬜ |
| 10 | Greedy Algorithms | 14 | ⬜ |
| 11 | Sliding Window / 2 Pointer | 13 | ⬜ |
| 12 | Stack / Queues | 31 | ⬜ |
| 13 | Binary Trees | 32 | ⬜ |
| 14 | Binary Search Trees | 15 | ⬜ |
| 15 | Heaps | 20 | ⬜ |
| 16 | Graphs | 46 | ⬜ |
| 17 | Dynamic Programming | 53 | ⬜ |
| 18 | Tries | 7 | ⬜ |
| 19 | Strings (Advanced Algo) | 9 | ⬜ |
| 20 | Maths | 3 | ⬜ |

**Total: 495 problems.** Status: ⬜ not started, 🟨 in progress, ✅ done.

## Repository structure

Folders are named after the sheet's sections and added as I reach them. Files are named after the problem.

```
DSA_Cpp/
├── README.md
├── 01-beginner/
│   └── count_digits.cpp
├── 02-sorting/
└── 03-arrays/
```

## Running a solution

```
g++ -std=c++17 file_name.cpp -o file_name
./file_name
```