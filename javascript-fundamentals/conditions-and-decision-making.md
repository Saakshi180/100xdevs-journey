# JavaScript — Conditions & Decision Making

## 1. Introduction

Conditional statements allow a program to make decisions based on whether a condition evaluates to true or false.

JavaScript provides:
- `if`
- `else`
- `else if`
- Nested conditions

## 2. Basic if Statement

The `if` statement executes a block of code when its condition is true.

```javascript
let age = 20;

if (age >= 18) {
  console.log("Eligible to vote");
}
```

## 3. if...else Statement

The `else` block executes when the `if` condition is false.

```javascript
let number = 7;

if (number % 2 === 0) {
  console.log("Even");
} else {
  console.log("Odd");
}
```

## 4. else if Statement

Use `else if` to check multiple conditions.

```javascript
let marks = 85;

if (marks >= 90) {
  console.log("Grade A");
} else if (marks >= 80) {
  console.log("Grade B");
} else if (marks >= 70) {
  console.log("Grade C");
} else {
  console.log("Needs improvement");
}
```

## 5. Comparison Operators

| Operator | Meaning |
|---|---|
| `===` | Strict equality |
| `!==` | Strict inequality |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

## 6. Logical Operators

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

Example:

```javascript
let age = 22;
let hasID = true;

if (age >= 18 && hasID === true) {
  console.log("Entry allowed");
} else {
  console.log("Entry denied");
}
```

## 7. Practice Problems

1. Check whether a number is positive or negative.
2. Check whether a number is even or odd.
3. Find the greater of two numbers.
4. Check voting eligibility.
5. Check pass or fail.
6. Find the largest of three numbers.
7. Categorize temperature.
8. Compare a password using strict equality.
9. Build a grade calculator.
10. Practise nested conditions.

## 8. Important Learning Points

- Conditions help programs make decisions.
- `===` compares both value and type.
- `&&` requires all conditions to be true.
- `||` requires at least one condition to be true.
- Boundary values and edge cases must be tested.
- Conditions should be written clearly and logically.

## 9. Lesson Status

**Topic:** Conditions & Decision Making  
**Language:** JavaScript  
**Status:** Practice in progress

*Add solutions and test cases as they are completed and verified.*
