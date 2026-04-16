This page documents day wise progress and the topics covered:
## ✅ Day 1 — Data Types + sizeof + limits.h

### 📘 Theory
**Primitive Types**
- char, short, int, long, long long
- float, double, long double

**Signed / Unsigned**
- Signed → can store negative + positive
- Unsigned → only positive, larger max range

**sizeof Operator**
- Gives size in bytes
- Depends on architecture (32‑bit vs 64‑bit)

**limits.h & float.h**
- INT_MIN, INT_MAX, CHAR_BIT
- FLT_MIN, FLT_MAX, DBL_DIG etc.

### 💻 Coding 
**Program:** `sizes.c`  
**Tasks Completed**
- Printed size of each primitive type
- Printed min/max using limits.h & float.h
- Created a clean table output

### Git Commit: https://github.com/Syndia-Embedded/Embedded_Journey_2026/commit/1f23608361236a24b30f8b77ac93c90de6b12f54
---
## ✅ Day 2 — Memory Layout (Stack, Heap, Data, BSS, Text)

### 📘 Theory 
**Program Memory Sections**
- **Text** → machine code, read‑only
- **Data** → initialized globals/statics
- **BSS** → uninitialized globals/statics
- **Heap** → dynamic memory (malloc)
- **Stack** → function calls, locals, return addresses

**Where Variables Live**
- Global → data/bss
- Static → data/bss
- Local → stack
- malloc → heap
- String literal → read‑only text/rodata

**Stack Frame Basics**
- Created on each function call
- Stores: return address, parameters, local variables
- Destroyed on return

### 💻 Coding
**Program:** `memory_layout.c`  
**Tasks Completed**
- Printed addresses of:
  - global variable
  - static variable
  - local variable
  - heap variable (malloc)
  - string literal
### Git Commit : https://github.com/Syndia-Embedded/Embedded_Journey_2026/commit/fbfe1dcef13531a66b298cf9188a2ea4b68b999d



