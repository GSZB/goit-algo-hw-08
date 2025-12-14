# GoIT Algo Homework 08 — Heaps

## Task 1 — Minimum Cost to Connect Cables

### Problem Description
Given several network cables of different lengths, the task is to connect them into a single cable.
Each time, exactly two cables can be connected, and the cost of connecting them is equal to the sum of their lengths.
The total cost is the sum of all individual connection costs.

The goal is to determine the order of connections that minimizes the total cost.

---

### Solution Approach
This problem is solved using a **greedy algorithm** with a **min-heap (priority queue)**.

At each step:
1. Take the two shortest cables.
2. Connect them (add their lengths).
3. Add the resulting cable back to the heap.
4. Accumulate the total cost.

Python's built-in `heapq` module is used to efficiently retrieve the shortest cables.

---

### Implementation

```python
import heapq

def min_cost_to_connect_cables(cables):
    if len(cables) <= 1:
        return 0

    heapq.heapify(cables)
    total_cost = 0

    while len(cables) > 1:
        first = heapq.heappop(cables)
        second = heapq.heappop(cables)

        cost = first + second
        total_cost += cost

        heapq.heappush(cables, cost)

    return total_cost
```