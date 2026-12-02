 Practical-01

  
Summary:

In this practical, different sorting algorithms—Bubble Sort, Selection Sort, Merge Sort, Quick Sort, and Insertion Sort—were implemented using Python. The algorithms were tested with user-provided input, and the sorted output and execution time were observed. Their time and space complexities were also studied. The practical helped in understanding the working process, efficiency, and differences between simple sorting algorithms and divide-and-conquer sorting algorithms.

Conclusion:

The practical was successfully completed, and all the sorting algorithms produced the correct sorted output. Bubble Sort, Selection Sort, and Insertion Sort are simple and suitable for small datasets, but they generally require more time for large datasets. Merge Sort and Quick Sort are more efficient for larger datasets because they use the divide-and-conquer approach. Thus, the practical provided a clear understanding of sorting techniques and the importance of time and space complexity in selecting an appropriate sorting algorithm.

 Practical-2

 
Summary:

The programs implement Linear Search and Binary Search to find a target number in a list. Both programs take numbers and a target value as input, display whether the target is found, return its index, and measure the execution time. The Linear Search program checks each element one by one and has O(1) best-case and O(n) average/worst-case time complexity. � The Binary Search program repeatedly checks the middle element and reduces the search range; it works by comparing the target with the middle value. � linearsearch.py binarysearch.py

Conclusion:

Linear Search is simple and can be used for any list, but it may take more time for large datasets. Binary Search is generally faster because it reduces the search range in every step, but it requires the list to be sorted. Therefore, Linear Search is suitable for small or unsorted lists, while Binary Search is more efficient for large sorted lists.

Practical-3

   
Summary 
The program implements Heap Sort using a Max Heap. It first builds a max heap from the input array using the heapify() function. The largest element is then repeatedly moved to the end of the array, and the remaining elements are heapified again. The program also measures the execution time and displays the sorted list. � maxheap.py

Conclusion The Heap Sort algorithm successfully sorts the given list of integers in ascending order. The program demonstrates the use of a Max Heap and reports O(n log n) time complexity for the best, average, and worst cases. �

   PRACTICAL-4

   
Summary
The factorial of a number was implemented using both iterative and recursive methods. The iterative method calculates the factorial using a for loop, while the recursive method calculates it by repeatedly calling the same function with a reduced value. Both methods have O(n) time complexity. The iterative method uses O(1) space, whereas the recursive method uses O(n) space because of recursive function calls. The execution time of both methods was also measured and compared. �

Conclusion Thus, the factorial of a given number was successfully calculated using both iterative and recursive methods. Both methods produce the same result, but the iterative method is more space-efficient, while the recursive method is simpler and demonstrates the concept of recursion. Therefore, the iterative approach is generally preferable when memory efficiency is important.

PRACTICAL-5

summary
Greedy Approach: Fails when larger coin choices bypass optimal smaller combinations (e.g., target 6 with coins [1, 3, 4]).Recursion & Memoization: Top-down technique that caches repeated subproblem values to avoid redundant tree branches.Tabulation (Bottom-Up DP): Iteratively builds a 1D array where each index tracks the optimal result for sub-amounts up to the target.Complexity: Achieves an efficient (O(N \times C)) time complexity and O(N) space complexity (where N is the target amount and C is coin types) conclusion Optimal Substructure: The optimal solution for a target amount directly relies on the optimal solutions of smaller remaining sub-amounts.Core Paradigm: It stands as a benchmark model for the unbounded knapsack problem where items (coins) are indefinitely reusable.Efficiency: Tabulation eliminates recursion stack overhead, providing optimal scalability for larger target inputs.

PRATICAL-6

Summary
The Chain Matrix Multiplication problem was solved using Dynamic Programming. The main objective is to find the most efficient order of multiplying a sequence of matrices so that the total number of scalar multiplications is minimized. Since matrix multiplication is associative, different parenthesizations can produce the same final result but require different numbers of operations. Dynamic Programming stores the results of smaller matrix chains and uses them to solve larger chains efficiently.

   PRACTICAL-7
   
summary 
Greedy Approach: Fails when larger coin choices bypass optimal smaller combinations (e.g., target 6 with coins [1, 3, 4]).Recursion & Memoization: Top-down technique that caches repeated subproblem values to avoid redundant tree branches.Tabulation (Bottom-Up DP): Iteratively builds a 1D array where each index tracks the optimal result for sub-amounts up to the target.Complexity: Achieves an efficient (O(N \times C)) time complexity and O(N) space complexity (where N is the target amount and C is coin types) conclusion Optimal Substructure: The optimal solution for a target amount directly relies on the optimal solutions of smaller remaining sub-amounts.Core Paradigm: It stands as a benchmark model for the unbounded knapsack problem where items (coins) are indefinitely reusable.Efficiency: Tabulation eliminates recursion stack overhead, providing optimal scalability for larger target inputs.

PRATICAL-8

Summary:
BFS (Breadth-First Search) and DFS (Depth-First Search) are graph traversal algorithms used to systematically visit the nodes of a graph. BFS explores the graph level by level using a queue, whereas DFS explores one path as deeply as possible using recursion or a stack. Both algorithms can be implemented efficiently with a time complexity of O(V + E), where V is the number of vertices and E is the number of edges. They are widely used in applications such as path finding, network traversal, and graph analysis.

PRATICAL-9

Summary:
Prim's Algorithm is a greedy algorithm used to find the Minimum Spanning Tree (MST) of a connected, weighted, undirected graph. It starts from any vertex and repeatedly selects the minimum-weight edge that connects a visited vertex to an unvisited vertex. The process continues until all vertices are connected without forming any cycles. It helps to minimize the total cost of connecting all vertices in a graph. Prim's Algorithm is widely used in network design, road construction, and electrical wiring. It is efficient for finding the minimum spanning tree of weighted graphs. Thus, Prim's Algorithm provides an effective way to connect all vertices with minimum total cost.

PRATICAL-10

Summary:
Kruskal's Algorithm is a greedy algorithm used to find the Minimum Spanning Tree (MST) of a connected, weighted graph. It connects all vertices with the minimum total edge weight. First, all edges are sorted in ascending order of their weights. Then, the smallest-weight edges are selected one by one without forming cycles. The process continues until all vertices are connected with exactly V-1 edges. It is mainly used in network design, road construction and electrical wiring. The time complexity of Kruskal's Algorithm is O(E log E).

PRATICAL-11

Summary:
The Floyd–Warshall algorithm is an efficient dynamic programming technique used to find the shortest paths between all pairs of vertices in a weighted graph. It checks all possible intermediate vertices to determine the minimum distance between every pair of nodes. The algorithm works with both positive and negative edge weights but does not support negative weight cycles. It updates the distance matrix step by step until the shortest distances are found. Its time complexity is \\(O(V^3)\\), where V represents the number of vertices. This algorithm is useful in network routing, transportation systems, and pathfinding applications. Thus, Floyd–Warshall provides a simple and systematic way to calculate shortest paths between all pairs of vertices.

PRATICAL-12

Summary:
The Travelling Salesman Problem (TSP) is an important optimization problem used to find the shortest possible route that visits every city exactly once and returns to the starting city. It helps minimize the total travelling distance or cost. TSP can be solved using different techniques such as brute force, dynamic programming, and branch and bound. The problem becomes more complex as the number of cities increases. It has applications in transportation, logistics, delivery services, and route planning. By solving TSP, we can improve efficiency and reduce travel costs. Thus, TSP plays an important role in solving real-world routing and optimization problems.
