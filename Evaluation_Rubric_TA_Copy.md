
# Evaluation Rubric — C++ Fundamentals Module
### For TA / Assistant Use Only — Do Not Distribute to Students

**Total Marks: 100**  
**Grading Time Target:** ~15–20 min per student  
**Files to collect:** `eval_task1.cpp`, `eval_task2.cpp`, `eval_task3.cpp`, `eval_task4.cpp`

---

## ⚙️ GRADING PROCESS

1. **Compile each file first.** If it does not compile, apply the compilation penalty (see below) and grade what you can from the source code.
2. **Run the program** with at least 2 test scenarios.
3. **Score each criterion** independently — do not let one bad area drag down an unrelated one.
4. **Add inline comments** on the student's code for feedback if time allows.
5. Record scores on the **Summary Sheet** at the end of this document.

---

## ✅ TASK 1 — Register Status Dashboard (20 marks)

### Compilation & Runtime (5 marks)
| Criteria | Marks |
|---|---|
| Code compiles without errors | 3 |
| Program runs without crashing | 2 |
| Code compiles with warnings only (not errors) | 1 (partial) |
| Does not compile | 0 for this section, continue grading logic |

### Correctness (10 marks)
| Criteria | Marks |
|---|---|
| Array of 8 unsigned int values declared and used | 2 |
| Correct hex output using `hex` manipulator | 2 |
| ACTIVE/INACTIVE status correctly determined (non-zero = ACTIVE) | 3 |
| Summary line printed with correct counts | 3 |

### Code Quality (5 marks)
| Criteria | Marks |
|---|---|
| Uses a loop (not 8 manual cout lines) | 2 |
| Output is formatted and readable (headers, alignment) | 1 |
| Meaningful variable names (not a, b, c) | 1 |
| No obvious redundant code | 1 |

### Common Issues to Watch For:
- Using `==` to check for ACTIVE then `!=` to check for INACTIVE in two separate ifs (redundant, but not wrong — deduct 0.5 from code quality)
- Using `printf` instead of `cout` — acceptable, no deduction
- Hardcoding "6 active, 2 inactive" instead of computing — deduct 2 from correctness

---

## ✅ TASK 2 — Bit Inspector (25 marks)

### Compilation & Runtime (5 marks)
| Criteria | Marks |
|---|---|
| Code compiles without errors | 3 |
| Program runs without crashing | 2 |

### `printBinary` function (6 marks)
| Criteria | Marks |
|---|---|
| Function exists with correct signature | 1 |
| Correctly extracts all 8 bits | 3 |
| Prints in correct format `0b10110101` | 2 |

> ✅ Reference implementation:
> ```cpp
> void printBinary(unsigned int value) {
>     cout << "0b";
>     for (int i = 7; i >= 0; i--) {
>         cout << ((value >> i) & 1);
>     }
>     cout << endl;
> }
> ```

### `toggleBit` function (7 marks)
| Criteria | Marks |
|---|---|
| Function exists with correct signature (returns unsigned int) | 1 |
| Correctly uses XOR to toggle | 4 |
| Returns the modified value (does not modify in-place if passed by value) | 2 |

> ✅ Reference: `return value ^ (1 << bit);`

### `countSetBits` function (5 marks)
| Criteria | Marks |
|---|---|
| Function exists | 1 |
| Correctly counts bits (any valid method) | 3 |
| Limits to lower 8 bits | 1 |

> ✅ Reference:
> ```cpp
> int countSetBits(unsigned int value) {
>     int count = 0;
>     for (int i = 0; i < 8; i++) {
>         if ((value >> i) & 1) count++;
>     }
>     return count;
> }
> ```

### `main()` Integration (2 marks)
| Criteria | Marks |
|---|---|
| All three functions called correctly in main | 1 |
| Results printed clearly | 1 |

### Common Issues:
- Using `value & (1 << bit)` for toggle (wrong operator — XOR needed): deduct 3 from toggleBit
- Printing bits in wrong order (LSB first): deduct 2 from printBinary
- Off-by-one in bit indexing: partial credit, deduct 1–2

---

## ✅ TASK 3 — Sensor Data Processor (30 marks)

### Compilation & Runtime (5 marks)
| Criteria | Marks |
|---|---|
| Code compiles without errors | 3 |
| Program runs without crashing | 2 |

### Data Setup (3 marks)
| Criteria | Marks |
|---|---|
| Two parallel arrays declared correctly (float + string) | 3 |

### `calcAverage` function (7 marks)
| Criteria | Marks |
|---|---|
| Function accepts pointer and size | 2 |
| Correctly sums all values | 2 |
| Divides by size (as float, not int) | 2 |
| Returns float | 1 |

> ⚠️ Watch for: `sum / size` where sum is float but size is int — this works in C++ 
> due to implicit conversion. Accept it. If they do `(float)sum / size` — full marks.

### `findHottestIndex` function (7 marks)
| Criteria | Marks |
|---|---|
| Function accepts pointer and size | 2 |
| Correctly tracks max value and its index | 3 |
| Returns index (not the value itself) | 2 |

### `main()` Output (8 marks)
| Criteria | Marks |
|---|---|
| All 8 sensor name/value pairs printed | 2 |
| Average temperature printed correctly | 2 |
| Hottest sensor name and value printed | 2 |
| WARNING sensors (>60°C) identified and marked | 2 |

### Common Issues:
- Returning the max value instead of max index: deduct 3
- Not using functions (computing everything in main): deduct 5 (functions are required)
- Off-by-one in average (dividing by 7 instead of 8): deduct 2

---

## ✅ TASK 4 — Chip Configuration Manager (25 marks)

### Compilation & Runtime (5 marks)
| Criteria | Marks |
|---|---|
| Code compiles without errors | 3 |
| Program runs without crashing | 2 |

### Menu Loop (5 marks)
| Criteria | Marks |
|---|---|
| Menu displayed correctly | 1 |
| Loop runs until option 5 selected | 2 |
| All 5 menu options implemented | 2 |

### Correctness of Each Operation (10 marks)
| Criteria | Marks |
|---|---|
| Option 1 — View registers: displays all 4 values | 2 |
| Option 2 — Set register: index + value input, stored correctly | 2 |
| Option 3 — Clear register: sets selected register to 0 | 2 |
| Option 4 — Bitmask: reads mask, ANDs with all registers | 2 |
| Option 5 — Exit: exits cleanly | 2 |

### Input Validation (4 marks)
| Criteria | Marks |
|---|---|
| Index validated to 0–3 range | 2 |
| Value validated to 0–255 range | 2 |

### Code Structure (6 marks)
| Criteria | Marks |
|---|---|
| At least one helper function defined and used | 3 |
| Function takes pointer/array — not global variable dependency | 2 |
| Code is organized and readable | 1 |

### Common Issues:
- Using global variables and no function parameters — deduct 2 from structure
- No input validation — deduct full 4 marks from that section
- switch vs if/else for menu — both acceptable, no deduction

---

## 📊 STUDENT SCORE SUMMARY SHEET

| Student Name | Task 1 /20 | Task 2 /25 | Task 3 /30 | Task 4 /25 | Total /100 | Grade |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |

### Grading Scale
| Score | Grade | Description |
|---|---|---|
| 90–100 | A+ | Exceptional — all tasks complete and well-written |
| 80–89 | A | Strong — minor issues only |
| 70–79 | B | Good — most requirements met |
| 60–69 | C | Satisfactory — partial completion or significant issues |
| 50–59 | D | Needs improvement — attempted but significant gaps |
| < 50 | F | Incomplete or does not compile |

---

## 🛑 GENERAL GRADING POLICIES

1. **Does not compile but logic is clearly correct:** award up to 60% of correctness marks
2. **Copy/paste identical code between students:** flag for instructor review — 0 for both until resolved
3. **Comments copied from Phase 1 programs verbatim:** acceptable, do not deduct
4. **Uses C-style arrays vs std::string — or vice versa:** acceptable unless the task specifically requires one
5. **Alternative correct approaches:** if the logic is correct and the program works, award full marks even if the approach differs from the reference implementation
6. **Partial completion of Task 4 (menu):** if they implement 3 out of 5 options correctly and the loop works, award proportional marks

---

## 📝 FEEDBACK TEMPLATE FOR STUDENTS

Use this template when returning work:

```
Student: _______________   Total: _____ / 100

Task 1 (___/20): 
Task 2 (___/25): 
Task 3 (___/30): 
Task 4 (___/25): 

Strengths:
- 
- 

Areas to improve for next module (OOP):
- 
- 

Ready for OOP module: [ ] Yes  [ ] With review  [ ] Needs extra practice
```