# Proposed Programming Assessment – Language-Independent Question Bank

## Purpose

Add a programming-focused section to the Tekmonks Developer Screening Test.

The proposed questions are language-independent. They assess programming fundamentals, logical reasoning, problem-solving, debugging, algorithms, and data structures—not familiarity with a particular programming language.

## What the assessment should measure

- Logical thinking and problem decomposition.
- Understanding and selection of data structures.
- Algorithm selection and efficiency.
- Debugging and control-flow reasoning.
- Handling of edge cases.
- Applying programming concepts to practical situations.
- Basic time and space complexity awareness.

---

# Part 1: Proposed Multiple-Choice Questions

## Section A – Logic and Problem-Solving

### Q1. Find the Missing Number

An array contains numbers from 1 to 10, but one number is missing:

`[1, 2, 3, 4, 6, 7, 8, 9, 10]`

What is the most efficient way to find the missing number?

A. Sort the array and compare every element.  
B. Calculate the expected sum from 1 to 10 and subtract the actual sum.  
C. Compare every number with every other number.  
D. Search for each number using a separate loop.

**Correct answer: B**

**Explanation:** The expected sum is `10 × 11 / 2 = 55`. The actual sum is 50, so the missing number is 5. This takes O(n) time and O(1) extra space.

**Tests:** Mathematical reasoning and algorithm optimization.

### Q2. Identify Duplicate Elements

You have an array containing one million integers. You need to identify whether any duplicate exists.

Which approach is generally the most efficient in expected time?

A. Compare every element with every other element.  
B. Sort the array and check adjacent elements.  
C. Use a hash set to track previously encountered elements.  
D. Compare only the first and last elements.

**Correct answer: C**

**Explanation:** A hash set provides expected O(n) time with O(n) extra space. Sorting is another valid approach, typically O(n log n), and may be preferable when extra memory is constrained.

**Tests:** Algorithm selection and time-space trade-offs.

### Q3. Reverse a String

You need to reverse a string without using a built-in reverse function. Which approach is logically correct?

A. Start from the last character and append characters to a new string.  
B. Start from the first character and append characters in the same order.  
C. Remove the first character repeatedly without storing it.  
D. Sort the characters alphabetically.

**Correct answer: A**

**Explanation:** Traversing from the end to the beginning and appending each character produces the reversed string.

**Tests:** Basic algorithmic thinking and iteration.

---

## Section B – Data Structures

### Q4. Choosing the Right Data Structure

You are building a browser's back-navigation functionality. You need to remember previously visited pages and return to the most recently visited page first.

Which data structure is most suitable?

A. Queue  
B. Stack  
C. Hash Map  
D. Tree

**Correct answer: B**

**Explanation:** A stack follows LIFO (Last In, First Out), so the most recently visited page can be accessed first.

**Tests:** Understanding of stack operations and LIFO.

### Q5. Managing Task Execution

A system receives tasks and should process them in the same order in which they arrive.

Which data structure is most appropriate?

A. Stack  
B. Queue  
C. Graph  
D. Binary Search Tree

**Correct answer: B**

**Explanation:** A queue follows FIFO (First In, First Out), preserving arrival order.

**Tests:** Understanding of queues and FIFO.

### Q6. Fast Lookup

You need to store employee IDs and quickly check whether a particular ID exists.

Which data structure is generally a good choice?

A. Array with linear search  
B. Stack  
C. Hash Set  
D. Queue

**Correct answer: C**

**Explanation:** A hash set generally supports expected O(1) membership checks, although worst-case performance and implementation details can vary.

**Tests:** Choosing data structures based on requirements.

---

## Section C – Algorithm Efficiency

### Q7. Identify Time Complexity

An algorithm checks every element of an array exactly once. If the array contains `n` elements, what is its time complexity?

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n²)

**Correct answer: C**

**Explanation:** The number of operations grows proportionally with the number of elements.

**Tests:** Basic Big-O understanding.

### Q8. Nested Loops

Consider this pseudocode:

```text
for i from 1 to n:
    for j from 1 to n:
        perform one operation
```

How many times is the operation performed?

A. n  
B. 2n  
C. n²  
D. log n

**Correct answer: C**

**Explanation:** The inner loop runs n times for each of the n outer-loop iterations, giving n × n = n² operations.

**Tests:** Reasoning about loops and complexity.

### Q9. Choosing an Efficient Search

You have a sorted array containing one million numbers. You need to find a particular number.

Which algorithm is generally the best choice?

A. Linear Search  
B. Binary Search  
C. Bubble Sort  
D. Selection Sort

**Correct answer: B**

**Explanation:** Binary search repeatedly halves the search range and takes O(log n) time on sorted, randomly accessible data.

**Tests:** Algorithm selection and search efficiency.

---

## Section D – Debugging and Logical Thinking

### Q10. Infinite Loop Identification

Consider the pseudocode:

```text
i = 1

while i <= 5:
    print(i)
```

What is the problem?

A. The loop condition is incorrect.  
B. The variable `i` is never incremented.  
C. The print statement should be outside the loop.  
D. The loop should start at zero.

**Correct answer: B**

**Explanation:** Since `i` never changes, the condition remains true and the loop does not terminate.

**Tests:** Debugging and control-flow understanding.

### Q11. Edge-Case Handling

A function is designed to return the largest number from an array. Which inputs should be considered while testing it?

A. An array containing only positive numbers.  
B. An array containing positive and negative numbers.  
C. An empty array.  
D. All of the above.

**Correct answer: D**

**Explanation:** Tests should cover normal inputs, negative values, and empty input. The expected behavior for an empty array should be explicitly defined.

**Tests:** Edge-case awareness and testing mindset.

### Q12. Logical Error

A developer writes an algorithm to check whether a number is even:

```text
if number / 2 == 0:
    return "Even"
else:
    return "Odd"
```

What is wrong with the logic?

A. It should check whether the remainder after division by 2 is zero.  
B. It should divide the number by 3.  
C. It should check whether the number is positive.  
D. There is no error.

**Correct answer: A**

**Explanation:** A number is even when its remainder after division by 2 is zero. The condition should use the modulo/remainder operation.

**Tests:** Identifying incorrect conditions and logical debugging.

---

## Section E – Practical Problem-Solving

### Q13. Transaction Processing

A payment system receives the same transaction request twice because the client retries after a timeout.

What should the system ideally do to prevent the same payment from being processed twice?

A. Process both requests independently.  
B. Use a unique transaction identifier and check whether it has already been processed.  
C. Reject all requests that arrive within one second.  
D. Restart the payment service.

**Correct answer: B**

**Explanation:** A unique idempotency key or transaction identifier, combined with safe persistence and concurrency handling, can prevent duplicate processing.

**Tests:** Idempotency and real-world programming design.

### Q14. Large Data Processing

You need to process a file containing 10 GB of records, but your application has limited memory.

Which approach is generally better?

A. Load the entire file into memory.  
B. Process the file in smaller chunks or streams.  
C. Duplicate the file in memory before processing.  
D. Increase the number of loops.

**Correct answer: B**

**Explanation:** Chunked or streaming processing limits memory usage by handling a manageable portion of the data at a time.

**Tests:** Memory management and scalable problem-solving.

### Q15. Dependency Management

You have four tasks:

- Task C depends on Task A.
- Task B depends on Task A.
- Task D depends on both Task B and Task C.

Which task must be completed first?

A. Task D  
B. Task B  
C. Task A  
D. Task C

**Correct answer: C**

**Explanation:** Both B and C depend on A, so A must be completed before either of them. This is a basic dependency-ordering problem.

**Tests:** Logical planning and the basics of dependency scheduling.

---


# Part 2: Short Practical Programming Problems

MCQs can test whether a candidate recognizes a correct approach, but they do not always demonstrate that the candidate can independently solve a problem. Add two short practical problems where candidates can write pseudocode or explain their approach. No specific programming language should be required.

## Practical Problem 1 – First Non-Repeating Character

Given the string:

`programming`

Find the first character that appears exactly once.

**Expected output:**

```text
p
```

Ask the candidate to:

1. Explain the approach.
2. Write pseudocode.
3. Explain the time complexity.
4. Explain what should happen if every character repeats.

**What it tests:** String processing, frequency counting, hash maps, and logical thinking.

**Evaluation points:**

- Correctly identifies character frequencies.
- Preserves the original character order when finding the first unique character.
- Handles empty strings and strings with no unique character.
- Explains a reasonable time and space complexity.

## Practical Problem 2 – Merge Overlapping Intervals

Given:

```text
[[1, 3], [2, 6], [8, 10], [9, 12]]
```

Merge the overlapping intervals.

**Expected output:**

```text
[[1, 6], [8, 12]]
```

Ask the candidate to:

1. Explain how overlapping intervals are identified.
2. Write pseudocode.
3. Explain what happens if intervals are already sorted.
4. State the time complexity.

**What it tests:** Arrays, sorting, iteration, problem decomposition, and algorithm efficiency.

**Evaluation points:**

- Understands when two intervals overlap.
- Produces the correct merged intervals.
- Handles intervals that do not overlap and intervals contained within another interval.
- Explains the sorting and merging approach and its complexity.

---
