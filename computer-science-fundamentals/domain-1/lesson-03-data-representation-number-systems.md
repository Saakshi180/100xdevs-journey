# Lesson 03 — Data Representation & Number Systems

## 1. Introduction

Computers store and process information using binary digits (bits).

Hum humans generally Decimal Number System (base 10) use karte hain, lekin computers internally data ko Binary Number System (base 2) mein represent karte hain.

**Data Representation** means representing numbers, characters, images, audio, and other information in a format that a computer can understand and process.

## 2. What Is a Number System?

A number system is a method of representing numbers using a set of digits and a base (radix).

The base tells us how many unique digits are available in that number system.

There are four commonly used number systems in computer science:

| Number System | Base | Digits |
|---|---:|---|
| Decimal | 10 | 0–9 |
| Binary | 2 | 0–1 |
| Octal | 8 | 0–7 |
| Hexadecimal | 16 | 0–9, A–F |

## 3. Decimal Number System (Base 10)

The Decimal Number System is the number system we commonly use in everyday life.

It uses ten digits: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9.

Each position represents a power of 10.

**Example:**

`347`

= (3 × 10²) + (4 × 10¹) + (7 × 10⁰)

= 300 + 40 + 7

= **347**

## 4. Binary Number System (Base 2)

The Binary Number System uses only two digits:

- 0
- 1

Each binary digit is called a **bit** (binary digit).

Computers use binary because digital electronic circuits can represent two distinguishable states, commonly represented as 0 and 1.

Each position represents a power of 2.

**Example:**

`1011₂`

= (1 × 2³) + (0 × 2²) + (1 × 2¹) + (1 × 2⁰)

= 8 + 0 + 2 + 1

= **11₁₀**

Therefore, binary `1011` is equal to decimal `11`.

## 5. Octal Number System (Base 8)

The Octal Number System uses eight digits:

`0, 1, 2, 3, 4, 5, 6, 7`

Each position represents a power of 8.

**Example:**

`157₈`

= (1 × 8²) + (5 × 8¹) + (7 × 8⁰)

= 64 + 40 + 7

= **111₁₀**

Therefore, octal `157` is equal to decimal `111`.

## 6. Hexadecimal Number System (Base 16)

The Hexadecimal Number System uses sixteen symbols:

`0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F`

The letters represent these decimal values:

| Hexadecimal | Decimal |
|---|---:|
| A | 10 |
| B | 11 |
| C | 12 |
| D | 13 |
| E | 14 |
| F | 15 |

Each position represents a power of 16.

**Example:**

`2F₁₆`

= (2 × 16¹) + (15 × 16⁰)

= 32 + 15

= **47₁₀**

Therefore, hexadecimal `2F` is equal to decimal `47`.

## 7. Understanding Base and Positional Value

In a positional number system, the value of a digit depends on:

1. The digit itself.
2. Its position.
3. The base of the number system.

**General formula:**

Number value = Sum of (Digit × Base^Position)

Positions are counted from right to left, starting at zero.

For example:

`1101₂`

= (1 × 2³) + (1 × 2²) + (0 × 2¹) + (1 × 2⁰)

= 8 + 4 + 0 + 1

= **13₁₀**

## 8. Number System Conversions

### A. Binary to Decimal

Multiply each binary digit by its corresponding power of 2 and add the results.

Example:

`1101₂`

= (1 × 8) + (1 × 4) + (0 × 2) + (1 × 1)

= **13₁₀**

### B. Decimal to Binary

Repeatedly divide the decimal number by 2 and record the remainders.

Example: Convert `25₁₀` to binary.

| Division | Quotient | Remainder |
|---|---:|---:|
| 25 ÷ 2 | 12 | 1 |
| 12 ÷ 2 | 6 | 0 |
| 6 ÷ 2 | 3 | 0 |
| 3 ÷ 2 | 1 | 1 |
| 1 ÷ 2 | 0 | 1 |

Read the remainders from bottom to top.

**Answer: `25₁₀ = 11001₂`**

### C. Octal to Decimal

Multiply each digit by its corresponding power of 8.

Example:

`25₈`

= (2 × 8¹) + (5 × 8⁰)

= 16 + 5

= **21₁₀**

### D. Hexadecimal to Decimal

Multiply each digit by its corresponding power of 16.

Example:

`1A₁₆`

= (1 × 16¹) + (10 × 16⁰)

= 16 + 10

= **26₁₀**

### E. Binary to Octal

Group binary digits into sets of three, starting from the right. Add leading zeros if required.

Example:

`110101₂`

Group: `110 101`

- `110₂` = 6
- `101₂` = 5

**Answer: `110101₂ = 65₈`**

### F. Binary to Hexadecimal

Group binary digits into sets of four, starting from the right. Add leading zeros if required.

Example:

`10101111₂`

Group: `1010 1111`

- `1010₂` = A
- `1111₂` = F

**Answer: `10101111₂ = AF₁₆`**

## 9. Bits and Bytes

A bit is the smallest basic unit of digital information.

A byte is a group of 8 bits.

| Unit | Meaning |
|---|---|
| 1 bit | One binary digit |
| 1 nibble | 4 bits |
| 1 byte | 8 bits |
| 1 KB | Commonly 1,024 bytes in binary-based memory measurements |
| 1 MB | 1,024 KB |
| 1 GB | 1,024 MB |

**Example:**

`10101010` contains 8 bits, so it represents one byte.

Note: Storage manufacturers and some network systems also use decimal units, where 1 KB = 1,000 bytes.

## 10. Why Number Systems Matter in Computer Science

Number systems are important because they help us understand:

- How computers represent data.
- How binary arithmetic works.
- How memory stores information.
- How data is represented at a low level.
- How hexadecimal values are used in debugging and programming.
- How digital systems process information.

## 11. Common Mistakes

1. Confusing the base of a number system.
2. Reading decimal-to-binary remainders from top to bottom instead of bottom to top.
3. Forgetting that positions start from zero on the right.
4. Using digits that are invalid for a particular base.
5. Forgetting leading zeros when grouping binary digits into sets of three or four.
6. Confusing bits with bytes.

## 12. Practice Questions

Try solving these without looking at the answers first.

1. Convert `25₁₀` into binary.
2. Convert `10110₂` into decimal.
3. Convert `73₈` into decimal.
4. Convert `2A₁₆` into decimal.
5. Convert `111100₂` into octal.
6. Convert `11011110₂` into hexadecimal.
7. How many bits are present in 5 bytes?
8. Why do computers use binary representation?

## 13. Solutions

1. `25₁₀ = 11001₂`
2. `10110₂ = 22₁₀`
3. `73₈ = 59₁₀`
4. `2A₁₆ = 42₁₀`
5. `111100₂ = 74₈`
6. `11011110₂ = DE₁₆`
7. 5 bytes = 40 bits.
8. Computers use binary because digital electronic circuits can represent two distinguishable states reliably.

## 14. Key Takeaways

- Computers represent information using binary digits.
- A bit is a binary digit; a byte contains 8 bits.
- Decimal uses base 10.
- Binary uses base 2.
- Octal uses base 8.
- Hexadecimal uses base 16.
- Positional value depends on the digit, base, and position.
- Number conversion is a fundamental computer science skill.

## 15. Lesson Completion

**Domain:** 1 — Programming & Computer Science Foundation

**Lesson:** 03 — Data Representation & Number Systems

**Status:** Learning notes prepared; personal understanding should be verified through independent practice.

**Next Lesson:** Lesson 04 — Boolean Algebra & Logic Gates

---

*Learning principle: Understand the method, solve problems independently, and then document what you have learned.*
