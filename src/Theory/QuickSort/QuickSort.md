# Quick Sort: Complete Study Notes, Diagrams & Step-by-Step Traces

Quick Sort is a fast **Divide-and-Conquer** sorting algorithm that sorts an array **in-place** by selecting a **pivot** element, partitioning smaller values to its left and larger values to its right, and recursively repeating the process on the remaining subarrays.

---

## 1. Core Algorithm Rules (Rightmost Pivot + Two-Pointer `L` & `R`)

For any subarray from index `low` to `high`:
1. **Select Pivot:** Pick the rightmost element `arr[high]` as the **pivot** `(P)`.
2. **Initialize Pointers:**
    * **`L` (Left Pointer):** Starts at `low - 1` and moves **right** (`L++`) until it stops on an element **`>= pivot`**.
    * **`R` (Right Pointer):** Starts at `high` and moves **left** (`R--`) until it stops on an element **`<= pivot`** (or hits `low`).
3. **Swap Out-of-Place Pairs:** While `L < R`, swap `arr[L]` and `arr[R]`.
4. **Lock the Pivot:** Once `L >= R` (pointers meet or cross), swap the **pivot** (`arr[high]`) with **`arr[L]`** (the first element from the left that is `>= pivot`). The pivot `*P*` is now **permanently locked** in its final sorted index.
5. **Recurse Until Base Case:** Repeat on the left subarray `[low .. L-1]` and right subarray `[L+1 .. high]` until every subarray reaches **size `1`** (single element) or **size `0`** (empty).

---

## 2. Visual Diagrams

> **GitHub Note:** Place your two lecture diagram screenshots inside an `./images/` folder in your repository to display them below:
>
> ![Quick Sort Partition Diagram](./images/diagram1.svg)

========================================================================

> ![Quick Sort Tree & Recursion Diagram](./images/diagram2.svg)

### Complete Visual Tree (Top-Down Partition + Bottom-Up Joining)

```text
Initial Array: [ 35,  80,  21,  64,  12,  90,  47, (50) ]
Indices:          0    1    2    3    4    5    6    7

========================================================================
Pass 1: Full Array [0..7] | Pivot = 50 (index 7) | L = -1, R = 7
========================================================================
Cycle 1:
  L moves right:
    L=0 (35 < 50) -> keep going
    L=1 (80 >= 50) -> STOP at L=1 (80)
  R moves left:
    R=6 (47 <= 50) -> STOP at R=6 (47)
  Check L < R (1 < 6): True -> Swap arr[1] (80) & arr[6] (47)
  Array: [ 35,  47,  21,  64,  12,  90,  80, (50) ]
                ^L                       ^R

Cycle 2:
  L moves right:
    L=2 (21 < 50) -> keep going
    L=3 (64 >= 50) -> STOP at L=3 (64)
  R moves left:
    R=5 (90 > 50) -> keep going
    R=4 (12 <= 50) -> STOP at R=4 (12)
  Check L < R (3 < 4): True -> Swap arr[3] (64) & arr[4] (12)
  Array: [ 35,  47,  21,  12,  64,  90,  80, (50) ]
                          ^L   ^R

Cycle 3:
  L moves right:
    L=4 (64 >= 50) -> STOP at L=4 (64)
  R moves left:
    R=3 (12 <= 50) -> STOP at R=3 (12)
  Check L < R (4 < 3): FALSE (Pointers crossed!) -> Loop ends.

End of Pass 1: Swap pivot (50 at index 7) with arr[L] (64 at index 4)
  Array: [ 35,  47,  21,  12, *50*, 90,  80,  64 ]

--> Split around *50* (index 4):
    Left [0..3]:  [ 35, 47, 21, 12 ]  (size = 4 -> unsorted, must split)
    Pivot:               *50*         (LOCKED at index 4)
    Right [5..7]: [ 90, 80, 64 ]      (size = 3 -> unsorted, must split)

========================================================================
Pass 2 (Left Subarray): [0..3] | Pivot = 12 (index 3) | L = -1, R = 3
========================================================================
Subarray: [ 35,  47,  21, (12) ]  (Indices 0..3)

Cycle 1:
  L moves right:
    L=0 (35 >= 12) -> STOP at L=0 (35)
  R moves left:
    R=2 (21 > 12) -> keep going
    R=1 (47 > 12) -> keep going
    R=0 (35 > 12) -> hits left boundary, STOP at R=0
  Check L < R (0 < 0): FALSE (Pointers met!) -> Loop ends.

End of Pass 2: Swap pivot (12 at index 3) with arr[L] (35 at index 0)
  Subarray: [ *12*, 47,  21,  35 ]

--> Split around *12* (index 0):
    Left [0..-1]: [ ]                 (size = 0 -> Base Case: empty, stop)
    Pivot:            *12*            (LOCKED at index 0)
    Right [1..3]: [ 47, 21, 35 ]      (size = 3 -> unsorted, must split)

========================================================================
Pass 3 (Right of 12): [1..3] | Pivot = 35 (index 3) | L = 0, R = 3
========================================================================
Subarray: [ 47,  21, (35) ]  (Indices 1..3)

Cycle 1:
  L moves right:
    L=1 (47 >= 35) -> STOP at L=1 (47)
  R moves left:
    R=2 (21 <= 35) -> STOP at R=2 (21)
  Check L < R (1 < 2): True -> Swap arr[1] (47) & arr[2] (21)
  Subarray: [ 21,  47, (35) ]
              ^L   ^R

Cycle 2:
  L moves right:
    L=2 (47 >= 35) -> STOP at L=2 (47)
  R moves left:
    R=1 (21 <= 35) -> STOP at R=1 (21)
  Check L < R (2 < 1): FALSE (Pointers crossed!) -> Loop ends.

End of Pass 3: Swap pivot (35 at index 3) with arr[L] (47 at index 2)
  Subarray: [ 21, *35*, 47 ]

--> Split around *35* (index 2):
    Left [1..1]:  [ *21* ]            (size = 1 -> Base Case: single element, LOCKED!)
    Pivot:            *35*            (LOCKED at index 2)
    Right [3..3]: [ *47* ]            (size = 1 -> Base Case: single element, LOCKED!)

========================================================================
Pass 4 (Right Subarray of 50): [5..7] | Pivot = 64 (index 7) | L = 4, R = 7
========================================================================
Subarray: [ 90,  80, (64) ]  (Indices 5..7)

Cycle 1:
  L moves right:
    L=5 (90 >= 64) -> STOP at L=5 (90)
  R moves left:
    R=6 (80 > 64) -> keep going
    R=5 (90 > 64) -> hits left boundary, STOP at R=5
  Check L < R (5 < 5): FALSE (Pointers met!) -> Loop ends.

End of Pass 4: Swap pivot (64 at index 7) with arr[L] (90 at index 5)
  Subarray: [ *64*, 80,  90 ]

--> Split around *64* (index 5):
    Left [5..4]:  [ ]                 (size = 0 -> Base Case: empty, stop)
    Pivot:            *64*            (LOCKED at index 5)
    Right [6..7]: [ 80, 90 ]          (size = 2 -> unsorted, must split)

========================================================================
Pass 5 (Right of 64): [6..7] | Pivot = 90 (index 7) | L = 5, R = 7
========================================================================
Subarray: [ 80, (90) ]  (Indices 6..7)

Cycle 1:
  L moves right:
    L=6 (80 < 90) -> keep going
    L=7 (90 >= 90) -> hits pivot, STOP at L=7
  R moves left:
    R=6 (80 <= 90) -> STOP at R=6
  Check L < R (7 < 6): FALSE (Pointers crossed!) -> Loop ends.

End of Pass 5: Swap pivot (90 at index 7) with arr[L] (90 at index 7)
  Subarray: [ 80, *90* ]

--> Split around *90* (index 7):
    Left [6..6]:  [ *80* ]            (size = 1 -> Base Case: single element, LOCKED!)
    Pivot:            *90*            (LOCKED at index 7)
    Right [8..7]: [ ]                 (size = 0 -> Base Case: empty, stop)

========================================================================
ALL BASE CASES REACHED:
Indices:         0     1     2     3     4     5     6     7
Array State:  [ *12*, *21*, *35*, *47*, *50*, *64*, *80*, *90* ]
How locked:    Pivot Base  Pivot Base  Pivot Pivot Base  Pivot


