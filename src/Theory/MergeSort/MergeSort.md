# Merge Sort: Complete Study Notes, Diagrams & Step-by-Step Trace

Merge Sort is a **Divide-and-Conquer** sorting algorithm that recursively splits an array down the middle until every subarray has a single element, then merges those sorted pieces back together in order. It guarantees **\(O(n \log n)\)** time complexity in all cases and is a **stable** sorting algorithm.

---

## 1. Core Algorithm Rules

For any subarray from index `left` to `right`:
1. **Base Case Check:** If `left >= right` (size is `1` or `0`), stop splitting and return.
2. **Divide (`mid`):** Calculate `mid = left + (right - left) / 2` and recursively split into:
   * **Left Half:** `[left .. mid]`
   * **Right Half:** `[mid + 1 .. right]`
3. **Conquer & Merge:** Create temporary arrays `L` and `R`, compare their front elements one by one (`L[i] <= R[j]`), and copy the smaller value into the main array until all elements from both halves are placed.

---

## 2. Visual Diagrams

>
> ![Merge Sort Visual Diagram](./images/merge_sort_diagram.svg)

### Complete Tracing Line by Line (`[ 38, 27, 43, 3, 9, 82, 10, 19 ]`)

```text
Initial Array (Indices 0 to 7):
[ 38,  27,  43,   3,   9,  82,  10,  19 ]

========================================================================
PHASE 1: DIVIDE (Splitting down the middle until size = 1)
========================================================================
Split 1 (mid = 3):
Left:  [ 38,  27,  43,   3 ]         |  Right: [  9,  82,  10,  19 ]

Split 2 (mid = 1 and mid = 5):
[ 38,  27 ]     [ 43,   3 ]          |  [  9,  82 ]     [ 10,  19 ]

Split 3 (Base case reached - no comparisons or swaps):
[ 38 ] [ 27 ]   [ 43 ] [  3 ]        |  [  9 ] [ 82 ]   [ 10 ] [ 19 ]

========================================================================
PHASE 2: CONQUER & MERGE (Comparing front pointers L and R)
========================================================================

Pass 1: Merging single-element pairs into sorted pairs
------------------------------------------------------------------------
Pair 1: L=[38] vs R=[27]
  Compare 38 <= 27 (False) -> Copy 27, then 38       -> [ 27,  38 ]

Pair 2: L=[43] vs R=[3]
  Compare 43 <= 3  (False) -> Copy 3, then 43        -> [  3,  43 ]

Pair 3: L=[9] vs R=[82]
  Compare 9 <= 82  (True)  -> Copy 9, then 82        -> [  9,  82 ]

Pair 4: L=[10] vs R=[19]
  Compare 10 <= 19 (True)  -> Copy 10, then 19       -> [ 10,  19 ]

State after Pass 1:
[ 27,  38 ]     [  3,  43 ]          |  [  9,  82 ]     [ 10,  19 ]

------------------------------------------------------------------------
Pass 2: Merging 2-element subarrays into 4-element subarrays
------------------------------------------------------------------------
Left Half Merge: L=[ 27, 38 ] vs R=[ 3, 43 ]
  Step 1: Compare L[0]=27 <= R[0]=3  (False) -> Write 3  -> [  3,  __,  __,  __ ]
  Step 2: Compare L[0]=27 <= R[1]=43 (True)  -> Write 27 -> [  3,  27,  __,  __ ]
  Step 3: Compare L[1]=38 <= R[1]=43 (True)  -> Write 38 -> [  3,  27,  38,  __ ]
  Step 4: L exhausted -> Copy remaining R[1]=43          -> [  3,  27,  38,  43 ]

Right Half Merge: L=[ 9, 82 ] vs R=[ 10, 19 ]
  Step 1: Compare L[0]=9  <= R[0]=10 (True)  -> Write 9  -> [  9,  __,  __,  __ ]
  Step 2: Compare L[1]=82 <= R[0]=10 (False) -> Write 10 -> [  9,  10,  __,  __ ]
  Step 3: Compare L[1]=82 <= R[1]=19 (False) -> Write 19 -> [  9,  10,  19,  __ ]
  Step 4: R exhausted -> Copy remaining L[1]=82          -> [  9,  10,  19,  82 ]

State after Pass 2:
[  3,  27,  38,  43 ]                 |  [  9,  10,  19,  82 ]

------------------------------------------------------------------------
Pass 3 (Final Merge): L=[ 3, 27, 38, 43 ] vs R=[ 9, 10, 19, 82 ]
------------------------------------------------------------------------
  Step 1: L[0]=3  <= R[0]=9  (True)  -> Write 3  -> [  3, __, __, __, __, __, __, __ ]
  Step 2: L[1]=27 <= R[0]=9  (False) -> Write 9  -> [  3,  9, __, __, __, __, __, __ ]
  Step 3: L[1]=27 <= R[1]=10 (False) -> Write 10 -> [  3,  9, 10, __, __, __, __, __ ]
  Step 4: L[1]=27 <= R[2]=19 (False) -> Write 19 -> [  3,  9, 10, 19, __, __, __, __ ]
  Step 5: L[1]=27 <= R[3]=82 (True)  -> Write 27 -> [  3,  9, 10, 19, 27, __, __, __ ]
  Step 6: L[2]=38 <= R[3]=82 (True)  -> Write 38 -> [  3,  9, 10, 19, 27, 38, __, __ ]
  Step 7: L[3]=43 <= R[3]=82 (True)  -> Write 43 -> [  3,  9, 10, 19, 27, 38, 43, __ ]
  Step 8: L exhausted -> Copy remaining R[3]=82  -> [  3,  9, 10, 19, 27, 38, 43, 82 ]

Final Sorted Array: [  3,  9, 10, 19, 27, 38, 43, 82 ]
