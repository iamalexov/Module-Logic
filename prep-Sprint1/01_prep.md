# 📘 Logic & Binary Exercises (with Tasks & Solutions)

---

## EXERCISE 1-2: BINARY TO DECIMAL

Convert these numbers, represented in binary, to their decimal equivalents.

10 (binary) = ______ (decimal)  
111 (binary) = ______ (decimal)  
1010 (binary) = ______ (decimal)  

### Solution

10 (binary) = 2 (decimal)  
111 (binary) = 7 (decimal)  
1010 (binary) = 10 (decimal)  

---

## EXERCISE 1-3: DECIMAL TO BINARY

Convert these numbers, represented in decimal, to their binary equivalents.

3 (decimal) = ______ (binary)  
8 (decimal) = ______ (binary)  
14 (decimal) = ______ (binary)  

### Solution

3 (decimal) = 11 (binary)  
8 (decimal) = 1000 (binary)  
14 (decimal) = 1110 (binary)  

---

## EXERCISE 1-4: BINARY TO HEXADECIMAL

Convert these numbers from binary to hexadecimal.

10 (binary) = ______ (hexadecimal)  
11110000 (binary) = ______ (hexadecimal)  

### Solution

10 (binary) = 2 (hexadecimal)  
11110000 (binary) = F0 (hexadecimal)  

---

## EXERCISE 1-5: HEXADECIMAL TO BINARY

Convert these numbers from hexadecimal to binary.

1A (hexadecimal) = ______ (binary)  
C3A0 (hexadecimal) = ______ (binary)  

### Solution

1A (hexadecimal) = 00011010 (binary)  
C3A0 (hexadecimal) = 1100001110100000 (binary)  

---

## EXERCISE 2-1: CREATE YOUR OWN SYSTEM FOR REPRESENTING TEXT

Define a way to represent the uppercase letters A through D as 8-bit numbers,  
and encode the word DAD into 24 bits. Show the hexadecimal representation as well.

### Solution

A → 00001010  
B → 00001011  
C → 00001100  
D → 00001101  

DAD (binary):  
00001101 00001010 00001101  

DAD (hex):  
0D0A0D  

---

## EXERCISE 2-2: ASCII ENCODE AND DECODE

Encode the following words to ASCII:

- Hello  
- 5 cats  

Decode the following:

- 01000011 01101111 01100110 01100110 01100101 01100101  
- 01010011 01101000 01101111 01110000  
- 43 6C 61 72 69 6E 65 74  

### Solution

Hello  
HEX: 48 65 6C 6C 6F  
BINARY:  
01001000 01100101 01101100 01101100 01101111  

5 cats  
HEX: 35 20 63 61 74 73  
BINARY:  
00110101 00100000 01100011 01100001 01110100 01110011  

Decoded:  
Coffee  
Shop  
Clarinet  

---

## EXERCISE 2-3: CREATE YOUR OWN GRAYSCALE SYSTEM

Define a system for representing black, white, dark gray, and light gray.

### Solution

00 → black  
01 → dark gray  
10 → light gray  
11 → white  

16 pixels × 2 bits = 32 bits  

---

## EXERCISE 2-4: REPRESENT SIMPLE IMAGES

Design a system for representing a 4×4 pixel image and encode it.

### Solution

Each pixel uses 2 bits. Total = 32 bits.

Row 1: 11 11 11 00  
Row 2: 11 10 11 00  
Row 3: 11 11 11 00  
Row 4: 00 10 00 00  

Binary:  
11111100 11101100 11111100 00100000  

Full:  
11111100111011001111110000100000  

---

## EXERCISE 2-5: LOGIC TABLE

Complete the truth table for (A OR B) AND C.

### Solution

| A | B | C | Output |
|--|--|--|--------|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

---

## EXERCISE 5-1: BINARY ADDITION

Solve the following:

0001 + 0010 = ______  
0011 + 0001 = ______  
0101 + 0011 = ______  
0111 + 0011 = ______  

### Solution

0001 + 0010 = 0011  
0011 + 0001 = 0100  
0101 + 0011 = 1000  
0111 + 0011 = 1010  

---

## EXERCISE 5-2: TWO’S COMPLEMENT

Find the 4-bit two’s complement of 6.

### Solution

6 = 0110  
Flip bits → 1001  
Add 1 → 1010  

Result: 1010 (−6)

---

## EXERCISE 5-3: SIGNED AND UNSIGNED

Add 1000 and 0110 and interpret as signed and unsigned.

### Solution

1000 + 0110 = 1110  

Unsigned:  
8 + 6 = 14  

Signed:  
−8 + 6 = −2  