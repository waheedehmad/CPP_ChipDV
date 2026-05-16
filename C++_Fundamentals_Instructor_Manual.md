
# C++ Fundamentals for Hardware Design Engineers
### Instructor Manual & Slide Deck — 3-Hour Lecture
**Module:** 01 — C++ Basics  
**Audience:** Mixed background graduates & early-career engineers  
**Prerequisite to:** OOP, Data Structures, Low-Level Programming  
**Delivery:** English | Visual Studio / any C++ compiler

---

> ### 🗺️ HOW TO USE THIS DOCUMENT
> - Each `## SLIDE X` heading = one slide/screen
> - Content under the heading = what goes **on** the slide (keep it concise on screen)
> - `> 📝 INSTRUCTOR NOTE` blocks = your speaking notes — **not shown to students**
> - ⏱️ timings are targets, not hard rules — adjust as needed
> - 💡 tips are suggestions for engagement or common student confusion points

---

## ⏱️ SESSION OVERVIEW

| Block | Topic | Time |
|---|---|---|
| A | Intro + Why C++ + Program Structure + Data Types | 0:00 – 0:40 |
| B | Operators + Control Structures | 0:40 – 1:20 |
| C | Functions | 1:20 – 1:45 |
| — | ☕ Break | 1:45 – 1:55 |
| D | Pointers & References | 1:55 – 2:30 |
| E | Arrays & Strings | 2:30 – 3:00 |

---

---
# 🅐 BLOCK A — Introduction, Program Structure & Data Types
### Target Time: 40 minutes
---

## SLIDE 1 — Welcome & Agenda

**Title:** C++ Fundamentals — Building Blocks of Hardware Software

**Content:**
- 📌 Today's Topics: Syntax · Control Flow · Functions · Pointers · Arrays · Strings
- 📌 Why we're here: C/C++ is the language of chips, drivers, and hardware tools
- 📌 Schedule: 3hr Lecture → 4hr Lab (follow-along · practice · independent · evaluated)

> 📝 INSTRUCTOR NOTE:
> Keep this slide to 2-3 minutes. Set the tone early: "This isn't a CS101 semester — 
> we move fast but we focus on what matters for hardware work."
> Mention that examples are chip-design flavored (register values, memory addresses, etc.)
> Ask a quick show of hands: "Who has written C or C++ before?" — helps you gauge pace.

---

## SLIDE 2 — Why C++ for Chip Design?

**Content:**
- ✅ SystemC (hardware modeling) is built on C++
- ✅ HLS tools (Vivado HLS, Intel HLS) take C++ as input
- ✅ Firmware, embedded drivers, and testbenches are C/C++
- ✅ Performance-critical — close to the metal
- ✅ You will use this **every day** in the modules ahead

> 📝 INSTRUCTOR NOTE:
> This slide matters for motivation. Students with software backgrounds may wonder 
> "why not Python?". The answer is: hardware tools don't speak Python.
> One sentence: "Verilog describes hardware, C++ controls and tests it."
> Don't spend more than 3 minutes here.

---

## SLIDE 3 — Your First C++ Program

**Content:**
```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello, Hardware World!" << endl;
    return 0;
}
```
- `#include` — brings in a library
- `main()` — every program starts here
- `cout` — print to screen
- `return 0` — tells OS the program ran successfully

> 📝 INSTRUCTOR NOTE:
> Type this LIVE — don't just show it. Ask students to open Visual Studio / their compiler 
> and type along. Compile and run together.
> Point out: semicolons end statements. Curly braces define blocks. Case-sensitive.
> Common mistake: students forget semicolons. Mention this now and they'll remember.
> Chip design link: "return 0 is like an OK status code — hardware engineers will see 
> error codes everywhere."

---

## SLIDE 4 — How C++ Gets Compiled

**Content:**
```
Source Code (.cpp)
      ↓  [Compiler: g++ / MSVC]
Object Code (.obj)
      ↓  [Linker]
Executable (.exe)
```
- You write `.cpp` → compiler checks it → linker builds the final program
- Errors at **compile time** vs errors at **run time** — both are your enemies

> 📝 INSTRUCTOR NOTE:
> Don't go deep here — one minute max. The point is that C++ is compiled, not interpreted.
> This matters later when discussing pointers (no safety net at runtime).
> You can skip the diagram if time is tight and just mention it verbally.

---

## SLIDE 5 — Variables & Data Types

**Content:**

| Type | Size (typical) | Example Use |
|---|---|---|
| `int` | 4 bytes | Register index, loop counter |
| `unsigned int` | 4 bytes | Memory address offset |
| `float` | 4 bytes | Analog sensor value |
| `double` | 8 bytes | Precision calculations |
| `char` | 1 byte | Single character / byte of data |
| `bool` | 1 byte | Flag / enable signal |

```cpp
int registerAddress = 0xFF;
bool chipEnabled = true;
char status = 'A';
```

> 📝 INSTRUCTOR NOTE:
> Emphasize the hardware angle: "In chip work, you ALWAYS care about type sizes. 
> A 4-byte int in software corresponds to a 32-bit register in hardware."
> Mention unsigned int: "When dealing with memory addresses, values are never negative
> — so unsigned is the right choice." This will matter a lot in low-level programming module.
> 
> Live coding: declare a few variables, print them with cout. Show that int can hold hex:
>   int addr = 0x1A2B;
>   cout << addr << endl;  // prints 6699
>   cout << hex << addr << endl;  // prints 1a2b

---

## SLIDE 6 — Variable Declaration & Initialization

**Content:**
```cpp
// Declaration
int x;          // declared but UNDEFINED — dangerous!

// Initialization (always do this)
int x = 10;
int y = 0x1F;   // hex value
float voltage = 3.3;
bool active = false;

// Multiple declarations
int a = 1, b = 2, c = 3;

// Constants — value cannot change
const int MAX_PINS = 64;
```

> 📝 INSTRUCTOR NOTE:
> KEY POINT: Uninitialized variables are a famous source of bugs in C++. 
> "Declaring without initializing is legal but dangerous — the compiler will not 
> always warn you, and you'll read garbage from memory."
> 
> const is important — in hardware code, pin counts, register sizes, and 
> clock frequencies are constant. Good practice to declare them as const.
> 
> Live: show what happens when you print an uninitialized int — it shows garbage.
> Students find this surprising and memorable.

---

## SLIDE 7 — Input and Output

**Content:**
```cpp
#include <iostream>
using namespace std;

int main() {
    int pinNumber;

    cout << "Enter pin number: ";
    cin >> pinNumber;

    cout << "You selected pin: " << pinNumber << endl;
    return 0;
}
```
- `cout <<` → output (print)
- `cin >>` → input (read)
- `<<` and `>>` are the **stream operators**

> 📝 INSTRUCTOR NOTE:
> This is simple but important for labs. Students will need cin/cout in every exercise.
> Demo: run this live, enter a number, show the output.
> Useful tip: "endl flushes the output buffer and moves to a new line. 
> You can also use '\n' for just a newline — it's faster."

---

---
# 🅑 BLOCK B — Operators & Control Structures
### Target Time: 40 minutes (0:40 – 1:20)
---

## SLIDE 8 — Operators

**Content:**

| Category | Operators | Example |
|---|---|---|
| Arithmetic | `+ - * / %` | `addr + offset` |
| Comparison | `== != < > <= >=` | `pin == 5` |
| Logical | `&& \|\| !` | `on && ready` |
| Bitwise | `& \| ^ ~ << >>` | `0xFF & mask` |
| Assignment | `= += -= *= /=` | `x += 4` |
| Increment | `++ --` | `i++` |

```cpp
int mask = 0xFF;
int reg = 0xAB;
int result = reg & mask;  // bitwise AND → 0xAB
```

> 📝 INSTRUCTOR NOTE:
> The BITWISE operators are the most important ones for hardware students.
> Spend at least 5 minutes on these.
>
> Explain with register examples:
>   - AND (&)  : masking bits  →  0b10110101 & 0b00001111 = 0b00000101
>   - OR  (|)  : setting bits  →  0b10110000 | 0b00000001 = 0b10110001
>   - XOR (^)  : toggling bits →  0b10110101 ^ 0b11111111 = 0b01001010
>   - Left shift (<<): multiply by 2^n, equivalent to shifting a bus
>   - Right shift (>>): divide by 2^n
>
> Tell them: "You will use bitwise operators constantly when reading/writing hardware 
> registers. This is not optional knowledge."
>
> Don't dwell on all operator categories — comparison and logical are familiar.
> Focus time on bitwise.

---

## SLIDE 9 — if / else

**Content:**
```cpp
int temperature = 85;  // chip temp in Celsius

if (temperature > 100) {
    cout << "CRITICAL: Overheat shutdown" << endl;
}
else if (temperature > 80) {
    cout << "WARNING: High temperature" << endl;
}
else {
    cout << "OK: Normal operation" << endl;
}
```

**Rules:**
- Condition must be in `( )`
- Body must be in `{ }` (always use braces, even for one line)
- `else if` chains are evaluated top-to-bottom — **first match wins**

> 📝 INSTRUCTOR NOTE:
> The chip temperature example is great — keep it. Students in hardware engineering 
> will immediately relate.
> 
> Common mistake: using = instead of == in condition. Show this:
>   if (x = 5) — this ASSIGNS 5 to x and always evaluates to true. Nasty bug.
>   if (x == 5) — this COMPARES. Always use ==.
>
> Good habit to mention: "Some engineers write conditions as (5 == x) — 
> 'Yoda conditions' — so if you accidentally type = instead of ==, 
> the compiler catches it because you can't assign to a literal."

---

## SLIDE 10 — switch Statement

**Content:**
```cpp
int chipMode = 2;

switch (chipMode) {
    case 0:
        cout << "Mode: Sleep" << endl;
        break;
    case 1:
        cout << "Mode: Standby" << endl;
        break;
    case 2:
        cout << "Mode: Active" << endl;
        break;
    default:
        cout << "Mode: Unknown" << endl;
        break;
}
```

> 📝 INSTRUCTOR NOTE:
> switch is great for register mode flags — very natural hardware context.
> 
> KEY POINT: Don't forget break! Without it, execution "falls through" to the next case.
> Show this by removing a break: students are usually surprised.
> 
> Fallthrough is sometimes intentional (e.g., cases 0 and 1 do the same thing) 
> but must be explicit and commented.
>
> switch only works with: int, char, enum — NOT float or string.

---

## SLIDE 11 — for Loop

**Content:**
```cpp
// Scan 8 pins of a register
for (int pin = 0; pin < 8; pin++) {
    cout << "Checking pin " << pin << endl;
}
```

**Structure:**
```
for ( initialization ; condition ; update ) {
    // body
}
```

**Common patterns:**
```cpp
for (int i = 0; i < n; i++)     // count up
for (int i = n-1; i >= 0; i--)  // count down
for (int i = 0; i < n; i += 2)  // step by 2
```

> 📝 INSTRUCTOR NOTE:
> The "scanning 8 pins" example is excellent for hardware context.
> Walk through the loop manually first: init → check → body → update → check → ...
> 
> Mention: loop variable i is typically an int. Using unsigned int in a countdown 
> loop (i >= 0) is a FAMOUS bug because unsigned can't be negative — the loop 
> runs forever. Tell students now, they'll hit this in the low-level module.

---

## SLIDE 12 — while and do-while Loops

**Content:**
```cpp
// while: check first, then execute
int attempts = 0;
while (attempts < 3) {
    cout << "Polling device... attempt " << attempts + 1 << endl;
    attempts++;
}

// do-while: execute first, then check
char response;
do {
    cout << "Press R to reset, Q to quit: ";
    cin >> response;
} while (response != 'R' && response != 'Q');
```

> 📝 INSTRUCTOR NOTE:
> "Polling a device" is a perfect while loop analogy — you wait for the device 
> to respond before moving on. Hardware engineers will see polling everywhere.
> 
> do-while: use it when the loop body must run at least once (e.g., menu systems, 
> waiting for user input).
>
> break and continue:
>   break — exits the loop entirely
>   continue — skips rest of body, goes to next iteration
> Show a quick example if time allows.

---

---
# 🅒 BLOCK C — Functions
### Target Time: 25 minutes (1:20 – 1:45)
---

## SLIDE 13 — Why Functions?

**Content:**
- ✅ Avoid repeating code
- ✅ Break complex problems into smaller pieces
- ✅ Reusable across programs
- ✅ In hardware code: every peripheral usually gets its own init/read/write function

```
main()
  ├── initChip()
  ├── readRegister()
  ├── writeRegister()
  └── shutdown()
```

> 📝 INSTRUCTOR NOTE:
> This structure (one function per hardware action) is how real firmware is organized.
> Students with industry exposure will recognize this pattern immediately.

---

## SLIDE 14 — Function Syntax

**Content:**
```cpp
// Function declaration (prototype)
int readRegister(int address);

// Function definition
int readRegister(int address) {
    cout << "Reading from address: " << address << endl;
    return 42;  // simulated register value
}

// Calling a function
int main() {
    int value = readRegister(0xFF);
    cout << "Value: " << value << endl;
    return 0;
}
```

**Structure:**
```
returnType functionName(paramType paramName, ...) {
    // body
    return value;
}
```

> 📝 INSTRUCTOR NOTE:
> Key concepts to emphasize:
> 1. Return type — what comes back. void means nothing is returned.
> 2. Parameters — inputs to the function.
> 3. Declaration vs Definition — declare before main, define after, OR define before main.
>
> Common mistake: forgetting return statement when return type is not void.
> Compiler usually warns, but behavior is undefined — another nasty bug.

---

## SLIDE 15 — Pass by Value vs Pass by Reference

**Content:**
```cpp
// Pass by VALUE — function gets a copy
void doubleValue(int x) {
    x = x * 2;  // original is NOT changed
}

// Pass by REFERENCE — function gets the actual variable
void doubleRef(int &x) {
    x = x * 2;  // original IS changed
}

int main() {
    int voltage = 10;
    doubleValue(voltage);
    cout << voltage << endl;  // still 10

    doubleRef(voltage);
    cout << voltage << endl;  // now 20
}
```

> 📝 INSTRUCTOR NOTE:
> This is a critical concept and sets up the pointer section perfectly.
> Analogy: "Pass by value is like giving someone a photocopy of your document.
> Pass by reference is giving them the original."
>
> In hardware code, pass-by-reference is used heavily for large data structures 
> (you don't want to copy a full 4KB register map just to pass it to a function).
>
> The & symbol here is NOT the address-of operator — clarify this when you get 
> to pointers or students will be confused.

---

## SLIDE 16 — Function Overloading (Brief)

**Content:**
```cpp
// Same name, different parameters — C++ picks the right one
void setVoltage(int millivolts) {
    cout << "Setting " << millivolts << " mV" << endl;
}

void setVoltage(float volts) {
    cout << "Setting " << volts << " V" << endl;
}

int main() {
    setVoltage(3300);    // calls int version
    setVoltage(3.3f);    // calls float version
}
```

> 📝 INSTRUCTOR NOTE:
> Keep this brief — 3 minutes max. Just show that C++ allows it.
> This is a teaser for the OOP module (polymorphism).
> Don't go deeper into it now.

---

## ☕ BREAK — 10 MINUTES (1:45 – 1:55)

> 📝 INSTRUCTOR NOTE:
> Good break point. Before break, say:
> "We just covered the foundations — syntax, control flow, functions.
> After the break: pointers. This is the topic everyone says is hard. 
> It's not hard if you think about memory correctly. I'll show you."
> This primes them for the next block.

---

---
# 🅓 BLOCK D — Pointers & References
### Target Time: 35 minutes (1:55 – 2:30)
---

## SLIDE 17 — What is Memory?

**Content:**
```
Memory = a long row of boxes, each with an ADDRESS

Address:  1000   1001   1002   1003   1004
          ┌────┬──────┬──────┬──────┬──────┐
Value:    │ 25 │  0   │  99  │  12  │  0   │
          └────┴──────┴──────┴──────┴──────┘
```

- Every variable you declare lives at a memory address
- `int x = 25;` → value 25 is stored at some address (e.g., 1000)
- A **pointer** stores that address — it "points" to where data lives

> 📝 INSTRUCTOR NOTE:
> Draw this on the board if possible. Physical drawing makes memory tangible.
> Chip design hook: "In hardware, memory-mapped registers ARE at specific addresses.
> You will literally write to address 0x40020000 to toggle a GPIO pin.
> Pointers are how you do that in C++."
>
> This motivation is VERY effective for this audience. Use it.

---

## SLIDE 18 — Pointer Basics

**Content:**
```cpp
int voltage = 330;        // regular variable

int* ptr = &voltage;      // ptr holds the ADDRESS of voltage
                          // & = "address-of" operator

cout << voltage << endl;  // 330     (the value)
cout << &voltage << endl; // 0x...   (the address)
cout << ptr << endl;      // 0x...   (same address)
cout << *ptr << endl;     // 330     (dereference: value AT that address)
```

**Two key operators:**
- `&` — address-of: "give me the address of this variable"
- `*` — dereference: "give me the value at this address"

> 📝 INSTRUCTOR NOTE:
> Type this LIVE and go slowly. This is where students start getting confused.
>
> The * symbol is overloaded — used in declaration AND dereferencing.
>   int* ptr  — here * means "this is a pointer type"
>   *ptr      — here * means "give me what's at this address"
> Tell students this explicitly: "The star means two different things depending on context."
>
> Common mistake: students try to print ptr expecting a readable number.
> Show them the hex address that prints — it's not scary.
>
> After showing, modify the value through the pointer:
>   *ptr = 500;
>   cout << voltage << endl;  // now prints 500!
> This is the "wow" moment — they just changed a variable through its address.

---

## SLIDE 19 — Pointer Declaration & Null Pointer

**Content:**
```cpp
int*   iPtr;        // pointer to int
float* fPtr;        // pointer to float
char*  cPtr;        // pointer to char

// ALWAYS initialize pointers
int* safePtr = nullptr;   // null pointer — points to nothing (safe)

// Checking before use
if (safePtr != nullptr) {
    cout << *safePtr << endl;
}
else {
    cout << "Pointer is null — not safe to dereference" << endl;
}
```

> 📝 INSTRUCTOR NOTE:
> nullptr was introduced in C++11. It's safer than the old NULL or 0.
> 
> CRITICAL RULE to tell students:
> "Never dereference a null pointer or an uninitialized pointer.
> Your program will crash — segmentation fault. 
> In embedded systems, it can corrupt hardware registers or lock up the chip."
>
> This is the most common C++ beginner mistake after semicolons.

---

## SLIDE 20 — Pointer Arithmetic

**Content:**
```cpp
int registers[4] = {10, 20, 30, 40};
int* ptr = registers;  // points to first element

cout << *ptr << endl;       // 10
ptr++;                       // move to next int (advances 4 bytes)
cout << *ptr << endl;       // 20
ptr++;
cout << *ptr << endl;       // 30

// Or using offsets
cout << *(registers + 0) << endl;  // 10
cout << *(registers + 1) << endl;  // 20
cout << *(registers + 3) << endl;  // 40
```

> 📝 INSTRUCTOR NOTE:
> This is GOLD for hardware students. Memory-mapped registers are arrays of 
> addresses. You increment a pointer to move from one register to the next.
>
> Explain: "When you do ptr++, it doesn't add 1 byte — it adds sizeof(int) bytes.
> So for an int pointer, it jumps 4 bytes. For a char pointer, it jumps 1 byte."
> 
> Chip design: "This is exactly how you'd walk through a block of hardware registers:
>   volatile int* regBank = (volatile int*)0x40020000;
>   *(regBank + 0) = 0x01;  // write to first register
>   *(regBank + 1) = 0xFF;  // write to second register"
> (Just mention this — don't go deep, it's the low-level module's territory.)

---

## SLIDE 21 — References vs Pointers (Quick Comparison)

**Content:**

| | Reference (`int& r`) | Pointer (`int* p`) |
|---|---|---|
| Must initialize | ✅ Yes | ❌ No (but should) |
| Can be null | ❌ No | ✅ Yes |
| Can be reassigned | ❌ No | ✅ Yes |
| Syntax to access value | `r` directly | `*p` |
| Use case | Function params | Dynamic memory, arrays |

```cpp
int x = 10;
int& ref = x;   // ref IS x (just another name)
ref = 20;       // x is now 20

int* ptr = &x;  // ptr holds x's address
*ptr = 30;      // x is now 30
```

> 📝 INSTRUCTOR NOTE:
> References are safer and easier — use them when you just want to avoid copying.
> Pointers are more powerful — use them when you need to navigate memory.
> 
> For hardware/chip work: pointers are unavoidable. References are a courtesy.
> 
> Don't over-explain — 5 minutes max. The table tells the story.

---

---
# 🅔 BLOCK E — Arrays & Strings
### Target Time: 30 minutes (2:30 – 3:00)
---

## SLIDE 22 — Arrays

**Content:**
```cpp
// Declaration and initialization
int pinStatus[8] = {1, 0, 1, 1, 0, 0, 1, 0};
//                  pin0 pin1 pin2 ... pin7

// Access by index (0-based!)
cout << pinStatus[0] << endl;  // 1 (pin 0 is HIGH)
cout << pinStatus[4] << endl;  // 0 (pin 4 is LOW)

// Modify
pinStatus[3] = 0;  // set pin 3 to LOW

// Array size
int size = sizeof(pinStatus) / sizeof(pinStatus[0]);  // = 8
```

> 📝 INSTRUCTOR NOTE:
> "Pin status register" — perfect hardware example. A register is literally an array of bits.
>
> CRITICAL: Arrays are 0-indexed. Common mistake: accessing index 8 on an 8-element array.
> This is "out of bounds" — C++ won't stop you, but you'll read garbage or crash.
> "The compiler won't catch this. You will suffer for it at runtime."
>
> sizeof trick for size: mention it but tell them there are better ways in modern C++.
> For now, just remember the array size and pass it separately to functions.

---

## SLIDE 23 — Arrays and Loops (Natural Pair)

**Content:**
```cpp
int registers[8] = {0xFF, 0x0A, 0x1B, 0x00, 0xFF, 0x23, 0x00, 0x1F};

// Print all register values
for (int i = 0; i < 8; i++) {
    cout << "Register[" << i << "] = 0x" << hex << registers[i] << endl;
}

// Count how many registers are non-zero
int active = 0;
for (int i = 0; i < 8; i++) {
    if (registers[i] != 0) {
        active++;
    }
}
cout << "Active registers: " << active << endl;
```

> 📝 INSTRUCTOR NOTE:
> Live code this. It combines for loops, arrays, and conditionals — a good review.
> Students are surprised by how natural the "for + array" pattern feels.
> The hex output trick is useful — they'll use it in real hardware work.

---

## SLIDE 24 — 2D Arrays (Brief)

**Content:**
```cpp
// 4 chips, each with 4 registers
int chipRegs[4][4] = {
    {0x01, 0x02, 0x03, 0x04},   // chip 0
    {0x10, 0x20, 0x30, 0x40},   // chip 1
    {0x11, 0x22, 0x33, 0x44},   // chip 2
    {0xFF, 0x00, 0xFF, 0x00}    // chip 3
};

// Access: [row][column] = [chip][register]
cout << chipRegs[1][2] << endl;  // chip 1, register 2 → 0x30

// Nested loops for 2D arrays
for (int chip = 0; chip < 4; chip++) {
    for (int reg = 0; reg < 4; reg++) {
        cout << chipRegs[chip][reg] << " ";
    }
    cout << endl;
}
```

> 📝 INSTRUCTOR NOTE:
> Keep brief — 5 minutes. The concept is intuitive once 1D arrays are clear.
> Chip register bank is the perfect 2D model: row = chip, column = register.
> Don't do 3D arrays — not needed today.

---

## SLIDE 25 — Arrays and Pointers Connection

**Content:**
```cpp
int data[5] = {10, 20, 30, 40, 50};

// Array name IS a pointer to first element
int* ptr = data;  // no & needed

cout << data[2] << endl;    // 30 — array notation
cout << *(ptr + 2) << endl; // 30 — pointer notation  (same thing!)

// Passing array to function
void printArray(int* arr, int size) {
    for (int i = 0; i < size; i++) {
        cout << arr[i] << " ";
    }
}

printArray(data, 5);
```

> 📝 INSTRUCTOR NOTE:
> This is the "connecting the dots" slide — pointers and arrays are deeply related.
> The main point: "When you pass an array to a function, you're passing a pointer.
> The function can modify the original array — there's no copy."
>
> This is why passing size separately is necessary — the function can't know 
> the array size from the pointer alone.
>
> For hardware students: "Functions that operate on register arrays always take 
> a pointer and a size (or start + end address)."

---

## SLIDE 26 — Strings

**Content:**
```cpp
#include <iostream>
#include <string>
using namespace std;

// std::string (modern C++ — prefer this)
string chipName = "FPGA-X200";
string status = "Active";

// Concatenation
string info = chipName + " | " + status;
cout << info << endl;  // FPGA-X200 | Active

// Common operations
cout << chipName.length() << endl;         // 9
cout << chipName.substr(0, 4) << endl;     // FPGA
cout << chipName.find("X200") << endl;     // 5

// Comparison
if (chipName == "FPGA-X200") {
    cout << "Correct chip model" << endl;
}
```

> 📝 INSTRUCTOR NOTE:
> Focus on std::string — it's safer and easier than C-style char arrays.
> Briefly mention that C-style strings (char[]) exist and they'll see them 
> in older code and firmware — but for now, use std::string.
>
> Key methods worth knowing: length(), substr(), find(), append().
> Just show them — they don't need to memorize, just know they exist.

---

## SLIDE 27 — C-Style Strings (Brief Mention)

**Content:**
```cpp
#include <cstring>  // for C string functions

// C-style string = char array ending with '\0'
char model[] = "FPGA";   // stored as: F P G A \0

cout << strlen(model) << endl;   // 4 (doesn't count \0)

// Comparison — DON'T use ==
if (strcmp(model, "FPGA") == 0) {    // 0 = equal
    cout << "Match!" << endl;
}

// Note: model == "FPGA" compares addresses, NOT content!
```

> 📝 INSTRUCTOR NOTE:
> 5 minutes max. The key warning: you cannot use == to compare C-style strings.
> This is a classic bug that trips up everyone.
> 
> They WILL see char arrays in firmware and legacy code. Knowing this exists is enough.
> Point to the next module (low-level programming) for deeper string/char manipulation.

---

## SLIDE 28 — Session Summary & What's Next

**Content:**

✅ **Covered Today:**
- Program structure, compilation, data types
- Operators (especially bitwise) + control structures
- Functions, pass-by-value, pass-by-reference
- Pointers — addresses, dereferencing, arithmetic
- Arrays — 1D, 2D, connection to pointers
- Strings — std::string and C-style

🔜 **Next Modules:**
- **OOP** — Classes, objects, inheritance (builds on functions + data types)
- **Data Structures** — Uses everything from today
- **Low-Level Programming** — Pointers + bitwise ops are the foundation

> 📝 INSTRUCTOR NOTE:
> Last 5 minutes. Keep it energetic — lab is next!
> Tell them: "Everything you learned today is a tool. The lab is where 
> you turn tools into skills."
> 
> Preview lab structure:
> Phase 1 (1hr): I write — you follow along
> Phase 2 (1hr): You try with help available
> Phase 3 (1hr): You work independently
> Phase 4 (1.5hr): Evaluated tasks — graded
>
> Take 2-3 questions. Defer deep questions to lab.

---

## 📎 APPENDIX — Quick Reference Card

### Data Types
```cpp
int, unsigned int, long, float, double, char, bool, void
```

### Control Structures
```cpp
if (cond) { } else if (cond) { } else { }
switch (x) { case n: ... break; default: ... }
for (init; cond; update) { }
while (cond) { }
do { } while (cond);
```

### Pointers
```cpp
int* ptr = &var;   // declare and point
*ptr = value;      // dereference (write)
int x = *ptr;      // dereference (read)
ptr++;             // advance by sizeof(int)
int* p = nullptr;  // null pointer
```

### Arrays
```cpp
int arr[5] = {1,2,3,4,5};
arr[i];                            // access
int* p = arr;                      // pointer to array
```

### Strings
```cpp
string s = "hello";
s.length(); s.substr(i,n); s.find("x"); 
```