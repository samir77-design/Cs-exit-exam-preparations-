# Data Structures & Algorithms - Exit Exam Notes

## 1. Time Complexity (Big O) Cheat Sheet
- **O(1)**: Constant time (array access, push/pop stack)
- **O(log n)**: Binary search, balanced BST operations
- **O(n)**: Linear search, traversing an array/linked list
- **O(n log n)**: Merge sort, Heap sort, Quick sort (average)
- **O(n²)**: Bubble sort, Insertion sort, Selection sort
- **O(2ⁿ) / O(n!)**: Exponential (recursive Fibonacci, brute-force TSP)

## 2. Data Structures Overview
- **Stack (LIFO)**: Push, Pop, Peek. Used in recursion, undo, expression evaluation
- **Queue (FIFO)**: Enqueue, Dequeue. Used in BFS, scheduling
- **Linked List**: Nodes with data + pointer. Singly, Doubly, Circular
- **Trees**:
  - **Binary Search Tree (BST)**: Left < Root < Right. Search O(log n) average.
  - **Heap**: Min-Heap / Max-Heap. Complete binary tree. Insert/Delete O(log n).
  - **AVL / Red-Black**: Self-balancing BSTs
- **Graphs**: Adjacency matrix vs adjacency list. Directed/Undirected, Weighted/Unweighted
- **Hash Table**: Key-value mapping, collisions (chaining, open addressing), O(1) average

## 3. Algorithm Paradigms
- **Divide and Conquer**: Merge Sort, Quick Sort, Binary Search
- **Greedy**: Kruskal's MST, Prim's MST, Dijkstra's shortest path, Huffman coding
- **Dynamic Programming**: Fibonacci (memoization), Knapsack, LCS (Longest Common Subsequence)
- **Backtracking**: N-Queens, Sudoku solver

## 4. Graph Algorithms (High Frequency)
- **BFS**: Queue-based, shortest path in unweighted graph, O(V+E)
- **DFS**: Stack/recursion, topological sorting, cycle detection, O(V+E)
- **Dijkstra**: Shortest path (non-negative weights), greedy + priority queue
- **Kruskal / Prim**: Minimum Spanning Tree (MST)

## 5. Quick Review Questions
- [ ] Worst-case time complexity of Quick Sort? (Answer: O(n²))
- [ ] Time complexity to build a heap from n elements? (Answer: O(n))
- [ ] Difference between BFS and DFS?
- [ ] When to use DP vs Greedy?