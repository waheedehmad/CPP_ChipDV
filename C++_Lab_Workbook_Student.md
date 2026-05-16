
# C++ Fundamentals — Lab Workbook
### Module 01 | Duration: 4 Hours

**Name:** ___________________________  
**Date:** ___________________________

---

> **Lab Overview**
>
> | Phase | Time | Description |
> |---|---|---|
> | Phase 1 | 1 hour | Follow-along with instructor |
> | Phase 2 | 1 hour | Guided practice (help available) |
> | Phase 3 | 1 hour | Independent practice (no help) |
> | Phase 4 | 1.5 hours | Evaluated tasks (graded) |
>
> **Tools:** Visual Studio / g++ / any C++ compiler  
> **Save your work:** Create one `.cpp` file per task, named as instructed.

---

---
# 🅐 PHASE 1 — Follow Along with Instructor
### ⏱️ 1 hour | Instructor writes, you type along and run

> **Instructions:** Type every program exactly as shown. Compile and run each one.
> Ask questions freely during this phase.

---

### Program 1.1 — Variables and Output
**File:** `p1_variables.cpp`

```cpp
#include <iostream>
using namespace std;

int main() {
    // Hardware-themed variables
    int chipID = 42;
    float supplyVoltage = 3.3;
    bool powerOn = true;
    char grade = 'A';
    unsigned int registerValue = 0xFF;

    cout << "Chip ID: " << chipID << endl;
    cout << "Supply Voltage: " << supplyVoltage << "V" << endl;
    cout << "Power On: " << powerOn << endl;
    cout << "Grade: " << grade << endl;
    cout << "Register Value (decimal): " << registerValue << endl;
    cout << "Register Value (hex): 0x" << hex << registerValue << endl;

    return 0;
}
```

**Try it:** After running, change `registerValue` to `0b10101010` (binary literal in C++14+).  
What decimal number does it print?

**Answer:** ___________

---

### Program 1.2 — Bitwise Operations
**File:** `p1_bitwise.cpp`

```cpp
#include <iostream>
using namespace std;

int main() {
    unsigned int reg = 0b10110101;   // 8-bit register value
    unsigned int mask = 0b00001111;  // lower 4-bit mask

    cout << "Register:     " << (int)reg  << endl;
    cout << "Mask:         " << (int)mask << endl;
    cout << "AND (mask):   " << (int)(reg & mask)  << endl;  // extract lower nibble
    cout << "OR (set bit): " << (int)(reg | 0b01000000) << endl;  // set bit 6
    cout << "XOR (toggle): " << (int)(reg ^ 0b11111111) << endl;  // invert all bits
    cout << "Left shift:   " << (int)(reg << 1) << endl;  // multiply by 2
    cout << "Right shift:  " << (int)(reg >> 1) << endl;  // divide by 2

    return 0;
}
```

---

### Program 1.3 — Control Structures
**File:** `p1_control.cpp`

```cpp
#include <iostream>
using namespace std;

int main() {
    // Chip temperature monitor
    int temp;
    cout << "Enter chip temperature (°C): ";
    cin >> temp;

    if (temp > 100) {
        cout << "STATUS: CRITICAL — Emergency shutdown" << endl;
    } else if (temp > 80) {
        cout << "STATUS: WARNING — Reduce clock frequency" << endl;
    } else if (temp > 60) {
        cout << "STATUS: CAUTION — Monitor closely" << endl;
    } else {
        cout << "STATUS: OK — Normal operation" << endl;
    }

    // Mode selector using switch
    int mode = 2;
    switch (mode) {
        case 0: cout << "Mode: Deep Sleep" << endl; break;
        case 1: cout << "Mode: Standby" << endl; break;
        case 2: cout << "Mode: Active" << endl; break;
        case 3: cout << "Mode: Turbo" << endl; break;
        default: cout << "Mode: Unknown" << endl; break;
    }

    return 0;
}
```

---

### Program 1.4 — Loops and Arrays
**File:** `p1_loops_arrays.cpp`

```cpp
#include <iostream>
using namespace std;

int main() {
    // Simulated register bank: 8 registers
    int regBank[8] = {0xFF, 0x0A, 0x00, 0x1B, 0xFF, 0x00, 0x23, 0x1F};
    int size = 8;

    cout << "=== Register Bank Status ===" << endl;
    for (int i = 0; i < size; i++) {
        cout << "REG[" << i << "] = 0x" << hex << regBank[i];
        if (regBank[i] == 0x00) {
            cout << "  <-- INACTIVE";
        }
        cout << endl;
    }

    // Count active registers
    int active = 0;
    for (int i = 0; i < size; i++) {
        if (regBank[i] != 0x00) active++;
    }
    cout << dec << "\nActive registers: " << active << " / " << size << endl;

    return 0;
}
```

---

### Program 1.5 — Pointers
**File:** `p1_pointers.cpp`

```cpp
#include <iostream>
using namespace std;

int main() {
    int voltage = 330;  // in millivolts

    int* ptr = &voltage;

    cout << "Value of voltage:   " << voltage  << " mV" << endl;
    cout << "Address of voltage: " << &voltage << endl;
    cout << "ptr holds address:  " << ptr      << endl;
    cout << "Value via pointer:  " << *ptr     << " mV" << endl;

    // Modify through pointer
    *ptr = 180;
    cout << "\nAfter *ptr = 180:" << endl;
    cout << "voltage = " << voltage << " mV" << endl;  // also changed!

    // Pointer to array
    int readings[5] = {100, 200, 300, 400, 500};
    int* rptr = readings;

    cout << "\nReadings via pointer arithmetic:" << endl;
    for (int i = 0; i < 5; i++) {
        cout << "readings[" << i << "] = " << *(rptr + i) << endl;
    }

    return 0;
}
```

---

### Program 1.6 — Functions and Strings
**File:** `p1_functions_strings.cpp`

```cpp
#include <iostream>
#include <string>
using namespace std;

// Function: check if a register value is valid (non-zero and <= 0xFF)
bool isValidRegister(unsigned int value) {
    return (value > 0 && value <= 0xFF);
}

// Function: describe chip by name and ID
string describeChip(string name, int id) {
    return name + " (ID: " + to_string(id) + ")";
}

int main() {
    // Test register validation
    unsigned int testVals[4] = {0x00, 0xFF, 0xAB, 0x100};
    for (int i = 0; i < 4; i++) {
        cout << "0x" << hex << testVals[i] << " is "
             << (isValidRegister(testVals[i]) ? "valid" : "invalid") << endl;
    }

    // String operations
    string chip = "FPGA-X200";
    cout << "\nChip: " << chip << endl;
    cout << "Length: " << chip.length() << endl;
    cout << "Series: " << chip.substr(0, 4) << endl;
    cout << "Description: " << describeChip(chip, 42) << endl;

    return 0;
}
```

---

---
# 🅑 PHASE 2 — Guided Practice
### ⏱️ 1 hour | You write, instructor/TA available to help

> **Instructions:** Write these programs yourself. Compile and run them.
> You MAY ask the instructor or TA for hints, but try on your own first.
> Look back at Phase 1 programs and the quick reference card if needed.

---

### Exercise 2.1 — FizzBuzz (Hardware Edition)
**File:** `p2_fizzbuzz.cpp`  
**Time estimate:** 10–15 min

Write a program that loops from 1 to 32 (simulating 32 GPIO pins).  
For each pin number:
- If divisible by **3**: print `"Pin X: OUTPUT"`
- If divisible by **4**: print `"Pin X: INPUT"`
- If divisible by both 3 and 4: print `"Pin X: BIDIRECTIONAL"`
- Otherwise: print `"Pin X: UNUSED"`

**Expected output (first 6 lines):**
```
Pin 1: UNUSED
Pin 2: UNUSED
Pin 3: OUTPUT
Pin 4: INPUT
Pin 5: UNUSED
Pin 6: OUTPUT
...
Pin 12: BIDIRECTIONAL
```

> 💡 Hint: Check divisibility by both first (before checking individually).

---

### Exercise 2.2 — Swap Using Pointers
**File:** `p2_swap.cpp`  
**Time estimate:** 10–15 min

Write a function `void swap(int* a, int* b)` that swaps two integer values using pointers.

```
Input:  a = 100, b = 200
Output: a = 200, b = 100
```

Test your function in `main()` with at least two different pairs of values.
Print the values before and after swapping.

> 💡 Hint: You need a temporary variable to hold one value during the swap.

---

### Exercise 2.3 — Register Analyzer
**File:** `p2_register.cpp`  
**Time estimate:** 15–20 min

Write a program that:
1. Declares an array of 10 register values (use any values, mix of 0x00 and non-zero)
2. Writes a function `int countActive(int* arr, int size)` that returns the number of non-zero registers
3. Writes a function `int findMax(int* arr, int size)` that returns the maximum register value
4. Calls both functions and prints the results

---

### Exercise 2.4 — String Parser
**File:** `p2_strings.cpp`  
**Time estimate:** 10 min

Write a program that:
1. Stores a chip model string (e.g., `"FPGA-X200-V3"`)
2. Prints its length
3. Extracts and prints just the series prefix (first 4 characters)
4. Checks if the string contains `"V3"` and prints `"Version 3 confirmed"` or `"Unknown version"`

> 💡 Hint: Use `string.find()` — it returns `string::npos` if not found.

---

---
# 🅒 PHASE 3 — Independent Practice
### ⏱️ 1 hour | No help — work independently

> **Instructions:** Complete these on your own. No asking the instructor or TA.
> You MAY use your Phase 1 programs and the quick reference card.
> Do your best — these are practice, not graded.

---

### Exercise 3.1 — Temperature Array
**File:** `p3_temperature.cpp`

Write a program that:
1. Stores temperature readings (in °C) for 8 chips: `{72, 45, 91, 88, 55, 105, 67, 78}`
2. Prints all temperatures with their chip number
3. Prints the **average** temperature (as a float)
4. Prints how many chips are above 80°C (WARNING level)
5. Prints the **highest** temperature and which chip it belongs to

---

### Exercise 3.2 — Bit Manipulation
**File:** `p3_bits.cpp`

Write the following functions and test them in `main()`:
1. `bool isBitSet(unsigned int value, int bit)` — returns true if bit number `bit` is set in `value`
2. `unsigned int setBit(unsigned int value, int bit)` — returns `value` with bit `bit` set to 1
3. `unsigned int clearBit(unsigned int value, int bit)` — returns `value` with bit `bit` cleared to 0

Test with: `value = 0b10110100`, test bits 2, 3, and 7.

> 💡 Reminder: Bit operations — `(value >> bit) & 1` tests a bit. `value | (1 << bit)` sets it.

---

### Exercise 3.3 — Pointer Traverse
**File:** `p3_pointer.cpp`

Given the array `int data[6] = {5, 3, 8, 1, 9, 2}`:
1. Use a pointer (not array indexing) to traverse the array
2. Find the minimum and maximum values
3. Print them along with their positions (index) in the array
4. Reverse the array in-place using pointer arithmetic and print the result

---

---
# 🅓 PHASE 4 — Evaluated Tasks
### ⏱️ 1.5 hours | Graded Assessment

> **IMPORTANT:**
> - Work **completely independently** — no help, no internet search for solutions
> - You MAY use your own Phase 1–3 programs and the quick reference card
> - Save each task as a separate `.cpp` file with the name given
> - Code must **compile and run** to receive full marks
> - Partial credit is given — submit what you have even if incomplete

---

### ✅ Task 1 — Register Status Dashboard
**File:** `eval_task1.cpp` | **Marks: 20**  
**Estimated time: 20 min**

Write a program that simulates a chip register monitoring dashboard.

**Requirements:**
1. Declare an array of **8 register values** (choose any unsigned int values — include at least 2 zeros)
2. Print a formatted table showing:
   - Register index
   - Value in **hexadecimal**
   - Status: `"ACTIVE"` if non-zero, `"INACTIVE"` if zero
3. At the end, print a summary line:
   `"Summary: X active, Y inactive out of 8 registers"`

**Expected output format:**
```
=== Register Status Dashboard ===
REG[0] = 0xff  | ACTIVE
REG[1] = 0x00  | INACTIVE
...
=================================
Summary: 6 active, 2 inactive out of 8 registers
```

---

### ✅ Task 2 — Bit Inspector
**File:** `eval_task2.cpp` | **Marks: 25**  
**Estimated time: 25 min**

Write a program with the following functions:

1. `void printBinary(unsigned int value)` — prints the 8 least significant bits of `value` as `0b10110101` format
2. `unsigned int toggleBit(unsigned int value, int bit)` — returns value with bit `bit` toggled
3. `int countSetBits(unsigned int value)` — counts how many bits are 1 in the lower 8 bits

In `main()`:
- Start with `unsigned int reg = 0b10110101`
- Print the binary representation
- Toggle bit 3, print the result
- Count and print the number of set bits in the original value

---

### ✅ Task 3 — Sensor Data Processor
**File:** `eval_task3.cpp` | **Marks: 30**  
**Estimated time: 30 min**

You are given the following sensor data (hardcode it in your program):
```
Sensor readings (°C): {23.5, 45.2, 67.8, 89.1, 55.0, 42.3, 91.7, 38.9}
Sensor names: {"Temp_A", "Temp_B", "Temp_C", "Temp_D", 
               "Temp_E", "Temp_F", "Temp_G", "Temp_H"}
```

Write a program that:
1. Uses **two parallel arrays** — one `float` for values, one `string` for names
2. Writes a function `float calcAverage(float* arr, int size)` that returns the average
3. Writes a function `int findHottestIndex(float* arr, int size)` that returns the **index** of the highest value
4. In `main()`:
   - Print all sensor name + value pairs
   - Print the average temperature
   - Print which sensor is the hottest and its value
   - Print all sensors above 60°C and mark them as `"[WARNING]"`

---

### ✅ Task 4 — Chip Configuration Manager
**File:** `eval_task4.cpp` | **Marks: 25**  
**Estimated time: 30 min**

Write a menu-driven program that manages a simulated chip configuration.

**Setup:** Declare 4 configuration registers as global or local variables initialized to 0.

**Menu:**
```
=== Chip Config Manager ===
1. View all registers
2. Set register value (enter index and value)
3. Clear register (set to 0)
4. Apply bitmask to all registers (AND with a mask you enter)
5. Exit
```

**Requirements:**
1. Menu runs in a loop until option 5 is chosen
2. Input validation: register index must be 0–3, values must be 0–255
3. Write at least one helper function (e.g., `void displayRegisters(int* regs, int size)`)
4. After each operation, display the updated register values

---