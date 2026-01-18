# TACTIC
Project TACTIC (Working Title)

    Philosophy: Control without syntactic friction. Motto: "Clean > Clever > Bloat"

1. Overview

TACTIC is a systems-level programming language designed to bridge the gap between the raw memory control of C and the ergonomic, readable syntax of Go. It rejects the "safety rails" of modern languages in favor of absolute pilot authority.

Core Tenets:

    Manual Memory Management: No Garbage Collector. No Borrow Checker. You own the memory.

    Unified Style: The compiler enforces formatting (Go-style).

    Primitive Transparency: Strings are just numbers; types are explicit.

2. Syntax Specification
2.1 Variable Declaration

Variables follow Go-style declaration (Name then Type). Explicit sizing is mandatory.
Go

// Stack allocation
var health int32 = 100
var position_x float64

// Pointer declaration
var ptr *int32

2.2 Functions (The C-Go Hybrid)

Functions use C-style organization. Prototypes must be declared at the top of the file (header style), with implementation logic at the bottom.

Top of file (Interface):
Go

func calculate_impact(velocity float64, mass int32) float64;
func init_system() void;

Bottom of file (Implementation):
Go

func calculate_impact(velocity float64, mass int32) float64 {
    return velocity * (cast(float64)mass);
}

2.3 Control Flow

There is only one loop. Conditionals require braces.
Go

// The Unified Loop
for var i int32 = 0; i < 10; i++ {
    if i == 5 {
        break;
    } else {
        continue;
    }
}

2.4 Data Structures

Structs define the data layout. Methods are attached via receivers (Go-style).
Go

type Entity struct {
    id   int32
    data *uint8
}

// Method declaration
func (e *Entity) SetID(new_id int32) {
    e.id = new_id;
}

3. The Memory Model (The Danger Zone)
3.1 Allocation

Allocation is manual. The make keyword is used to allocate raw memory for complex types, returning a pointer.
Go

// Allocates memory for 10 int32s on the heap
var numbers *int32 = make([]int32, 10);

// Freeing memory (User responsibility)
free(numbers);

3.2 Pointer Arithmetic

C-style arithmetic is first-class.
Go

var ptr *int32 = make([]int32, 5);
*(ptr + 2) = 50; // Set the 3rd element to 50

3.3 The String Protocol

Strings are primitive slices of integers.

    Under the hood: []int32 (or []uint8 depending on architecture).

    Terminator: Strings are NOT null-terminated (\0). They are Negative-Terminated.

    Rule: A string ends when a -1 value is encountered.

Go

// "ABC" in memory looks like: [65, 66, 67, -1]
var name string = "ABC";

4. Compilation Strategy

    Frontend: Hand-written Parser (or OCaml/Haskell generated).

    Backend: Generates Object files (.o).

    Linking: Uses system linker (ld / gcc) to combine into a binary.

    Package Management: None initially. Future plans for a Git-based decentralized fetcher.



