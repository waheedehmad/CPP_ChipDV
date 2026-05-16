---
marp: true
theme: default
paginate: true
size: 16:9
title: Foundations of Systems Programming & Memory Thinking
description: A starting point for hardware engineers
style: |
  section {
    font-family: 'Aptos', 'Segoe UI', 'Helvetica', sans-serif;
    font-size: 28px;
    line-height: 1.3;
    background: #f8fafc;
    color: #0f172a;
    padding: 40px;
  }

  h1 {
    color: #0b3b66;
    font-size: 1.8em;
    margin-bottom: 0.2em;
  }

  h2, h3 {
    color: #124e78;
  }

  code, pre {
    font-family: 'Consolas', 'Courier New', monospace;
    font-size: 0.9em;
  }

  table {
    font-size: 0.72em;
  }

  section.lead {
    background: linear-gradient(135deg, #0b3b66, #2563eb);
    color: white;
  }

  section.lead h1,
  section.lead h2,
  section.lead h3,
  section.lead strong,
  section.lead em {
    color: white;
  }

  section.divider {
    background: linear-gradient(135deg, #1e293b, #334155);
    color: white;
    text-align: center;
    justify-content: center;
  }

  section.divider h1,
  section.divider h2,
  section.divider h3 {
    color: white;
  }

  .accent {
    color: #2563eb;
    font-weight: 700;
  }

  .small {
    font-size: 0.8em;
  }

  .tiny {
    font-size: 0.68em;
  }

  .muted {
    color: #475569;
  }

  .box {
    background: #e2e8f0;
    border-left: 8px solid #2563eb;
    padding: 16px 18px;
    border-radius: 8px;
    margin: 14px 0;
  }

  .warn {
    background: #fff7ed;
    border-left: 8px solid #f97316;
    padding: 16px 18px;
    border-radius: 8px;
    margin: 14px 0;
  }

  .good {
    background: #ecfdf5;
    border-left: 8px solid #10b981;
    padding: 16px 18px;
    border-radius: 8px;
    margin: 14px 0;
  }

  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    align-items: start;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 18px;
    align-items: start;
  }

  .card {
    background: white;
    border: 1px solid #cbd5e1;
    border-radius: 12px;
    padding: 18px;
    box-shadow: 0 4px 12px rgba(15, 23, 42, 0.08);
  }

  .center {
    text-align: center;
  }

  .big {
    font-size: 1.2em;
    font-weight: 700;
  }

  .pill {
    display: inline-block;
    padding: 6px 12px;
    border-radius: 999px;
    background: #dbeafe;
    color: #1d4ed8;
    font-size: 0.65em;
    font-weight: 700;
    margin-right: 8px;
  }

  .memory {
    color: #7c3aed;
    font-weight: 700;
  }

  .build {
    color: #dc2626;
    font-weight: 700;
  }

  .hardware {
    color: #0f766e;
    font-weight: 700;
  }
---

<!-- _class: lead -->

# Foundations of Systems Programming & Memory Thinking
## A starting point for hardware engineers

<div class="box">
<strong>Audience:</strong> Beginner hardware engineers<br>
<strong>Duration:</strong> 3 hours<br>
<strong>Focus:</strong> C, compilation, firmware, and memory awareness
</div>

**Goal:** Build the habit of connecting code to hardware behavior and memory effects.

<!--
Speaker notes:
- Welcome learners and set expectations: this is not advanced C.
- Emphasize that the class is about mental models.
- Tell them the key skill is learning to “see memory” behind the code.
-->

---

# Why this topic matters

<div class="grid-2">
<div>

### Hardware engineers already think in:
- signals
- timing
- buses
- registers
- interfaces

</div>
<div>

### Systems programmers also think in:
- bytes
- addresses
- memory layout
- lifetime
- control flow

</div>
</div>

<div class="good">
<strong>Bridge idea:</strong> Systems programming is where software meets hardware reality.
</div>

<div class="warn">
Many embedded bugs are really <strong>memory thinking</strong> bugs, not syntax bugs.
</div>

<!--
Speaker notes:
- Connect to what the audience already knows.
- Reinforce that this is not a foreign discipline; it's an extension of hardware reasoning.
- Mention examples like wrong register width, buffer overwrite, uninitialized values.
-->

---

# Learning outcomes

By the end of this class, you should be able to:

- Explain **firmware vs application software**
- Describe the **compilation pipeline**
- Read and write simple **C code**
- Use variables, types, operators, and control structures
- Explain **stack vs heap**
- Describe **basic memory layout**
- Understand **variable lifetime and scope**

<div class="box">
<strong>Success criterion:</strong> You should be able to look at a small C program and ask, “What memory does this use, where does it live, and how long does it exist?”
</div>

<!--
Speaker notes:
- Read outcomes quickly.
- Emphasize practical literacy, not mastery.
- Mention that learners should leave with debugging vocabulary too.
-->

---

# Class roadmap

<div class="grid-3">
<div class="card">
<span class="pill">Part 1</span>

### Systems mindset
- software close to hardware
- why memory thinking matters
</div>

<div class="card">
<span class="pill">Part 2</span>

### Build pipeline
- preprocessing
- compilation
- linking
- executable generation
</div>

<div class="card">
<span class="pill">Part 3</span>

### Core C
- variables
- types
- operators
- control flow
</div>
</div>

<br>

<div class="grid-3">
<div class="card">
<span class="pill">Part 4</span>

### Memory
- stack vs heap
- layout
- lifetime
- scope
</div>

<div class="card">
<span class="pill">Part 5</span>

### Exercises
- mini reading tasks
- debugging questions
</div>

<div class="card">
<span class="pill">Outcome</span>

### Mental model
Code → machine behavior → memory effects
</div>
</div>

<!--
Speaker notes:
- Give a map so students know where they are going.
- Mention a short break around the compilation/C transition.
-->

---

<!-- _class: divider -->

# Part 1
## Firmware, applications, and systems thinking

<!--
Speaker notes:
- Use this as a section reset.
- Transition from motivation into definitions.
-->

---

# Big picture

<div class="center big">
<span class="hardware">Hardware</span> → Firmware → Operating System → Applications
</div>

<br>

<div class="grid-2">
<div class="card">
### Hardware
- CPU
- memory
- peripherals
- buses
- registers
</div>

<div class="card">
### Software layers
- firmware initializes and controls hardware
- OS abstracts hardware resources
- applications solve user problems
</div>
</div>

<div class="box">
For many devices, <strong>firmware is the first useful software layer</strong>.
</div>

<!--
Speaker notes:
- Explain the stack of abstraction.
- Say firmware is often the layer that makes a board “come alive.”
-->

---

# Firmware vs application software

<div class="grid-2">
<div class="card">

### Firmware
- close to hardware
- often no full OS
- timing-sensitive
- memory constrained
- explicit hardware control

</div>

<div class="card">

### Application software
- runs on top of OS
- more abstraction
- more libraries/frameworks
- usually more portable
- often more memory available

</div>
</div>

<div class="warn">
<strong>Key difference:</strong> Firmware engineers must care much more about <span class="memory">memory</span>, timing, and exact behavior.
</div>

<!--
Speaker notes:
- Use examples: bootloader, sensor interface, motor control vs desktop app, mobile app.
- Stress resource constraints.
-->

---

# Why C is common in firmware

<div class="grid-2">
<div>

### C is useful because it is:
- small
- efficient
- predictable
- portable
- close to machine behavior

</div>
<div>

### C lets you work with:
- addresses
- buffers
- registers
- bits and flags
- exact integer widths

</div>
</div>

<div class="box">
<strong>C gives power and control — but also responsibility.</strong>
</div>

<!--
Speaker notes:
- Mention that C is not magic; it simply exposes more of what the machine is doing.
- Tie it to memory-mapped IO and embedded SDKs.
-->

---

# Systems programming mindset

When reading low-level code, ask:

- Where is this variable stored?
- How many bytes does it use?
- How long does it live?
- Who owns this memory?
- What happens if it is uninitialized?
- What is the runtime cost of this choice?

<div class="good">
<strong>Habit to develop:</strong> Always connect source code to runtime behavior and memory effects.
</div>

<!--
Speaker notes:
- This slide is foundational.
- Encourage students to keep these questions visible during labs.
-->

---

<!-- _class: divider -->

# Part 2
## The compilation pipeline

<!--
Speaker notes:
- Transition into how source code becomes something the machine can run.
-->

---

# From source code to executable

<div class="center big">
Source → Preprocess → Compile → Link → Executable / Firmware Image
</div>

<br>

<div class="grid-2">
<div class="card">
### Inputs
- `.c` files
- header files
- libraries
</div>

<div class="card">
### Outputs
- object files
- executable
- ELF / BIN / HEX / UF2
</div>
</div>

<div class="box">
This pipeline matters because different errors happen at different stages.
</div>

<!--
Speaker notes:
- Keep the flow simple first.
- Mention that build systems automate this, but engineers still need the model.
-->

---

# Stage 1: Preprocessing

<div class="grid-2">
<div>

### Handles directives like:
- `#include`
- `#define`
- `#ifdef`
- `#if`

</div>
<div>

### What it does:
- inserts header contents
- expands macros
- applies conditional compilation

</div>
</div>

```c
#include <stdio.h>
#define LED_PIN 13
```

<div class="warn">
Preprocessing changes the code <strong>before</strong> the compiler sees it.
</div>

<!--
Speaker notes:
- Explain that macros are textual substitution, not typed variables.
- Mention embedded builds often use many preprocessor flags.
-->

---

# Preprocessing example

<div class="grid-2">
<div class="card">

### Original code
```c
#define LED_PIN 13

int main() {
    return LED_PIN;
}
```

</div>
<div class="card">

### Conceptual result
```c
int main() {
    return 13;
}
```

</div>
</div>

<div class="box">
Actual preprocessed output can be much larger because included headers expand heavily.
</div>

<!--
Speaker notes:
- Keep this conceptual.
- Don't dive into full preprocessed output unless live-demoing.
-->

---

# Stage 2: Compilation

<div class="grid-2">
<div>

### Compiler checks:
- syntax
- types
- language rules

</div>
<div>

### Compiler produces:
- assembly or object code
- warnings
- errors
- optimized machine instructions

</div>
</div>

<div class="good">
Compilation usually works on source files individually.
</div>

<!--
Speaker notes:
- Clarify that compilation does not usually combine separate source files yet.
- Good place to mention warnings are valuable.
-->

---

# Stage 3: Linking

<div class="grid-2">
<div class="card">

### Linker combines
- object files
- libraries
- startup code

</div>
<div class="card">

### Linker resolves
- external symbols
- function references
- final addresses

</div>
</div>

<div class="box">
If one file calls a function defined in another file, the linker connects them.
</div>

<!--
Speaker notes:
- Explain symbols at a beginner-friendly level: names that must be matched to definitions.
-->

---

# Final output: executable generation

Outputs can include:

- `.exe`
- `ELF`
- `.bin`
- `.hex`
- `.uf2`

<div class="grid-2">
<div class="card">
### Desktop view
An executable file is launched by the OS.
</div>

<div class="card">
### Embedded view
A firmware image is programmed into flash and run on the target.
</div>
</div>

<div class="warn">
For embedded systems, the final artifact is often what gets flashed onto the device.
</div>

<!--
Speaker notes:
- Relate the output to the real target board.
- Mention ELF is especially useful for debugging.
-->

---

# Build pipeline visual

<div class="center">

`main.c` + `driver.c` + `utils.c`  
⬇  
Preprocessing  
⬇  
Compiled object files: `main.o`, `driver.o`, `utils.o`  
⬇  
Linking  
⬇  
Final executable / firmware image

</div>

<div class="good">
<strong>Debugging rule:</strong> Know which stage is failing before trying to fix it.
</div>

<!--
Speaker notes:
- Pause and reinforce the sequence.
- Ask students where a missing semicolon fails vs missing function definition.
-->

---

# Compile error vs link error

<div class="grid-2">
<div class="card">

### Compile error
```c
int main() {
    x = 5;
}
```

**Problem:** `x` is not declared

</div>
<div class="card">

### Link error
```c
int main() {
    blink_led();
}
```

**Problem:** definition is missing at link time

</div>
</div>

<div class="warn">
Not all build failures are the same.
</div>

<!--
Speaker notes:
- Distinguish “compiler does not understand this code” from “compiler accepted it, but final program cannot be assembled.”
-->

---

<!-- _class: divider -->

# Part 3
## Core C fundamentals

<!--
Speaker notes:
- Transition from build process to reading and writing basic C.
-->

---

# Why learn C first?

- C exposes how software uses memory
- Embedded APIs are often written in C
- Registers and buffers are commonly handled in C
- It builds strong systems intuition

<div class="box">
<strong>Today’s goal:</strong> Not full C mastery — enough to read, write, and reason about simple low-level programs.
</div>

<!--
Speaker notes:
- Reassure beginners.
- Focus on literacy and reasoning, not all language features.
-->

---

# Structure of a simple C program

```c
#include <stdio.h>

int main() {
    printf("Hello, world!\n");
    return 0;
}
```

<div class="grid-2">
<div>

### Key parts
- `#include`
- `main`
- braces
- statements

</div>
<div>

### Important idea
Every line maps to some action, memory use, or control flow.

</div>
</div>

<!--
Speaker notes:
- Walk line by line.
- Clarify that functions are units of behavior and blocks create scope.
-->

---

# Variables = named storage

```c
int temperature = 25;
```

<div class="grid-2">
<div class="card">

### This means
- reserve memory
- give it a name
- store a value

</div>
<div class="card">

### Ask immediately
- what type?
- how many bytes?
- where stored?
- how long alive?

</div>
</div>

<div class="good">
A variable is not just a label — it is a memory commitment.
</div>

<!--
Speaker notes:
- This is a key mental shift.
- Say “declaration is a memory and type decision.”
-->

---

# Common data types in C

| Type | Typical meaning | Typical size* |
|---|---|---|
| `char` | character / small integer | 1 byte |
| `short` | smaller integer | often 2 bytes |
| `int` | integer | often 4 bytes |
| `long` | larger integer | 4 or 8 bytes |
| `float` | single-precision decimal | 4 bytes |
| `double` | double-precision decimal | 8 bytes |

<div class="warn">
\* Sizes depend on platform and compiler. Never assume blindly.
</div>

<!--
Speaker notes:
- Mention LP64 vs ILP32 if appropriate, but keep it light.
- Emphasize `sizeof()` as a way to inspect.
-->

---

# Data type awareness matters

<div class="grid-2">
<div>

### Why size matters
- limited RAM
- register widths
- protocol fields
- overflow behavior

</div>
<div>

```c
uint8_t counter = 255;
counter = counter + 1;
```

**Result:** wraps to `0`

</div>
</div>

<div class="box">
Type choice affects correctness, memory use, and hardware compatibility.
</div>

<!--
Speaker notes:
- Explain overflow in simple terms.
- Connect to 8-bit counters and ADC/register widths.
-->

---

# Fixed-width integers

Use:
- `uint8_t`
- `uint16_t`
- `uint32_t`
- `int8_t`
- `int16_t`
- `int32_t`

```c
#include <stdint.h>
```

<div class="good">
Best practice for hardware-facing code: use fixed-width integer types when size matters.
</div>

<!--
Speaker notes:
- Tie directly to hardware registers, packet formats, sensor data widths.
-->

---

# Operators in C

<div class="grid-3">
<div class="card">

### Arithmetic
`+ - * / %`

</div>
<div class="card">

### Comparison
`== != < > <= >=`

</div>
<div class="card">

### Logical
`&& || !`

</div>
</div>

<br>

<div class="grid-2">
<div class="card">

### Assignment
`= += -= *= /=`

</div>
<div class="card">

### Bitwise
`& | ^ ~ << >>`

</div>
</div>

<div class="box">
Bitwise operators are especially important in firmware for flags, masks, and registers.
</div>

<!--
Speaker notes:
- Explain why bitwise matters more in hardware contexts than many beginners expect.
-->

---

# Control flow: if / else

```c
if (temperature > 80) {
    printf("Too hot\n");
} else {
    printf("Normal\n");
}
```

<div class="grid-2">
<div>

### Used for
- thresholds
- decisions
- error paths
- state checks

</div>
<div>

### Think like hardware
- sensor over limit?
- voltage in range?
- ready flag set?

</div>
</div>

<!--
Speaker notes:
- Give physical examples instead of abstract ones.
-->

---

# Control flow: loops

<div class="grid-2">
<div class="card">

### `for`
```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}
```

</div>
<div class="card">

### `while`
```c
while (ready == 0) {
    // wait
}
```

</div>
</div>

<div class="warn">
Bad loop conditions can lock up systems.
</div>

<!--
Speaker notes:
- Mention polling loops and timing-sensitive waits.
- Good moment to discuss infinite loops intentionally used in embedded main loops.
-->

---

# Control flow: switch-case

```c
switch (command) {
    case 0:
        printf("Stop\n");
        break;
    case 1:
        printf("Start\n");
        break;
    default:
        printf("Unknown\n");
        break;
}
```

<div class="box">
Common use cases: state machines, command decoding, protocol parsing, menus.
</div>

<!--
Speaker notes:
- Mention that switch-case often maps well to finite state machines.
-->

---

# Read C like a hardware engineer

```c
uint8_t mode = 1;
uint16_t speed = 300;

if (mode == 1) {
    speed = speed + 50;
}
```

<div class="warn">
Do not stop at “I understand the syntax.”
</div>

Ask:
- how many bytes?
- could it overflow?
- where does it live?
- what is the lifetime?
- why these types?

<!--
Speaker notes:
- This is a mindset reinforcement slide.
- Ask learners to answer verbally.
-->

---

# Quick checks

<div class="grid-2">
<div class="card">

### Mini exercise 1
```c
int x = 3;
int y = 2;

if (x > y) {
    printf("A\n");
} else {
    printf("B\n");
}
```

**Answer:** `A`

</div>
<div class="card">

### Mini exercise 2
```c
for (int i = 0; i < 3; i++) {
    printf("%d ", i);
}
```

**Answer:** `0 1 2`

</div>
</div>

<!--
Speaker notes:
- Invite participation.
- Use this as a checkpoint before moving to memory.
-->

---

<!-- _class: divider -->

# Part 4
## Memory fundamentals

<!--
Speaker notes:
- Transition into the most important concept area for embedded beginners.
-->

---

# Why memory thinking matters

<div class="grid-3">
<div class="card">Size</div>
<div class="card">Location</div>
<div class="card">Alignment</div>
<div class="card">Lifetime</div>
<div class="card">Ownership</div>
<div class="card">Initialization</div>
</div>

<br>

<div class="warn">
In systems programming, memory is not abstract.
</div>

<div class="good">
Many bugs are memory bugs in disguise.
</div>

<!--
Speaker notes:
- Explain each term briefly.
- You can note that alignment becomes more important later, but mention it now as part of the bigger picture.
-->

---

# Memory as bytes

<div class="grid-2">
<div>

Memory is a sequence of addressed bytes:

- `0x1000`
- `0x1001`
- `0x1002`
- `0x1003`

</div>
<div>

A variable occupies one or more adjacent bytes.

Examples:
- `char` → 1 byte
- `int` → often 4 bytes
- `uint16_t` → 2 bytes

</div>
</div>

<div class="box">
Thinking in bytes is the foundation of systems programming.
</div>

<!--
Speaker notes:
- Relate memory addresses to hardware address maps.
- Emphasize contiguous storage for multi-byte types.
-->

---

# Basic memory layout

<div class="grid-2">
<div class="card">

### Program memory regions
- Code / Text
- Data
- BSS
- Heap
- Stack

</div>
<div class="card">

### What they store
- instructions
- initialized globals/statics
- uninitialized globals/statics
- dynamic allocations
- local call frames

</div>
</div>

<div class="warn">
Exact layout depends on platform, OS, linker, and target.
</div>

<!--
Speaker notes:
- If audience is embedded-focused, mention linker scripts and memory maps.
-->

---

# Stack

<div class="grid-2">
<div>

### Usually used for
- local variables
- function parameters
- return addresses
- call frames

</div>
<div>

### Characteristics
- automatic
- fast
- limited
- tied to function execution

</div>
</div>

```c
void func() {
    int x = 10;   // usually on stack
}
```

<!--
Speaker notes:
- Explain “automatic storage duration” in simple language.
- Mention that exact placement can vary, but stack is the right model for beginners.
-->

---

# Heap

<div class="grid-2">
<div>

### Used for
- dynamic memory
- flexible runtime allocation
- objects that outlive a function

</div>
<div>

### Managed manually in C
- `malloc`
- `calloc`
- `free`

</div>
</div>

```c
int *p = malloc(sizeof(int));
```

<div class="warn">
Heap misuse can cause leaks, corruption, fragmentation, and crashes.
</div>

<!--
Speaker notes:
- Mention that many embedded systems avoid heap or use it carefully.
- Good place to explain ownership briefly.
-->

---

# Stack vs heap

| Stack | Heap |
|---|---|
| Automatic management | Manual management |
| Usually faster | Usually slower |
| Limited size | More flexible |
| Local variables common | Dynamic objects common |
| Lifetime tied to scope/call | Lifetime until freed |

<div class="good">
Choose based on lifetime, size, and system constraints.
</div>

<!--
Speaker notes:
- Stress that “heap is not better” — it is just different.
-->

---

# Variable lifetime

**Lifetime = how long a variable exists in memory**

<div class="grid-2">
<div class="card">

### Examples
- local variable → during function execution
- global variable → whole program
- heap allocation → until freed

</div>
<div class="card">

### Ask:
- when is it created?
- when is it destroyed?
- who is responsible?

</div>
</div>

<!--
Speaker notes:
- Use this to prepare for the bad pointer example next.
-->

---

# Scope

**Scope = where a variable name is visible in code**

```c
int global_var = 5;

int main() {
    int local_var = 10;
}
```

<div class="grid-2">
<div class="card">

### `global_var`
broader visibility

</div>
<div class="card">

### `local_var`
visible only inside `main`

</div>
</div>

<div class="box">
Scope is about visibility. Lifetime is about existence.
</div>

<!--
Speaker notes:
- This distinction is very important.
- Ask the audience to repeat it if helpful.
-->

---

# Lifetime vs scope

| Concept | Meaning |
|---|---|
| Scope | Where a name can be accessed |
| Lifetime | How long memory exists |

<div class="warn">
A variable can have limited scope but longer lifetime — for example, a `static` local variable.
</div>

<!--
Speaker notes:
- This is the conceptual payoff.
- Transition to static/global example next.
-->

---

# Dangerous example: returning a local address

```c
int *bad_function() {
    int x = 10;
    return &x;
}
```

<div class="warn">
**Problem:** `x` is local, usually on the stack, and becomes invalid after the function returns.
</div>

<div class="good">
Rule: Never return a pointer to a local stack variable.
</div>

<!--
Speaker notes:
- This is a classic beginner error.
- Explain dangling pointer in simple terms.
-->

---

# Global and static memory example

```c
int global_counter = 0;

void func() {
    static int call_count = 0;
    call_count++;
}
```

<div class="grid-2">
<div class="card">

### `global_counter`
- program lifetime
- broader visibility

</div>
<div class="card">

### `call_count`
- program lifetime
- scope limited to `func`

</div>
</div>

<!--
Speaker notes:
- This is the clearest example of scope vs lifetime being different.
-->

---

# Common beginner memory bugs

- using uninitialized variables
- writing past array bounds
- returning pointers to local variables
- forgetting to free memory
- freeing memory twice
- assuming type sizes incorrectly
- mixing signed and unsigned carelessly

<div class="warn">
These bugs can look random because memory corruption spreads.
</div>

<!--
Speaker notes:
- Tell learners that weird behavior often means earlier memory damage.
-->

---

# Embedded perspective on memory

<div class="grid-2">
<div>

### Embedded memory may include
- RAM
- flash
- EEPROM
- memory-mapped peripherals

</div>
<div>

### Embedded constraints include
- small memory budgets
- linker-controlled placement
- DMA interaction
- alignment sensitivity

</div>
</div>

<div class="box">
On microcontrollers, memory is part of system design — not just programming.
</div>

<!--
Speaker notes:
- Tie back strongly to hardware engineering.
- Mention register maps and fixed memory regions.
-->

---

# Practical debugging questions

When code behaves strangely, ask:

- Is the variable initialized?
- Is the type correct?
- Did it overflow?
- Is the memory still valid?
- Is this stack or heap?
- Did something write out of bounds?
- Is this a compile-time or link-time issue?

<div class="good">
These questions form a strong beginner debugging checklist.
</div>

<!--
Speaker notes:
- Encourage learners to use this checklist before guessing.
-->

---

<!-- _class: divider -->

# Part 5
## Summary, exercises, and discussion

<!--
Speaker notes:
- Transition to wrap-up.
-->

---

# Summary

We covered:

- firmware vs application software
- preprocessing, compilation, linking, executable generation
- core C fundamentals
- data types and memory size awareness
- control structures
- stack vs heap
- memory layout, lifetime, and scope

<div class="box">
The central skill is not memorizing syntax — it is learning to connect code with memory and machine behavior.
</div>

<!--
Speaker notes:
- Re-emphasize the core theme.
-->

---

# Key takeaways

<div class="grid-2">
<div class="card">

### Build thinking
- know the pipeline
- know the stage of failure
- know what artifact you produce

</div>
<div class="card">

### Memory thinking
- types have sizes
- variables have lifetimes
- scope is not lifetime
- stack and heap behave differently

</div>
</div>

<div class="good">
Good embedded engineers think about bytes, layout, ownership, and consequences.
</div>

<!--
Speaker notes:
- This is the final conceptual anchor.
-->

---

# Suggested in-class exercise

Write a small C program that:

- declares variables of different types
- uses `if/else`
- uses a loop
- prints values
- identifies likely stack variables
- explains lifetime and scope of each variable

<div class="warn">
Discussion prompt: Which variables would be dangerous to reference after a function returns?
</div>

<!--
Speaker notes:
- If time allows, run this live in class.
-->

---

# Suggested homework

1. Write a C program using:
   - `int`
   - `uint8_t`
   - `float`
   - `if/else`
   - `for`
   - `switch-case`

2. Explain:
   - probable memory size of each variable
   - stack vs heap
   - why fixed-width integers matter

3. Bonus:
   - compile the program
   - inspect build artifacts

<!--
Speaker notes:
- Encourage them to actually compile and inspect intermediate files if possible.
-->

---

<!-- _class: lead -->

# Q&A

### Questions?
### Discussion?
### What feels most useful so far?

<div class="box">
Possible prompts:
- Which part of the build process feels least clear?
- Which memory concept feels most important for embedded work?
- What C feature do you want to practice first?
</div>

<!--
Speaker notes:
- End with reflection rather than only factual questions.
-->