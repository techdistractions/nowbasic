# NowBasic Core — level 1

Owner-approved conformance contract (R025). The master LANGREF defines syntax and semantics; Core defines a minimum portable subset and workload, not a dialect. Official subset profiles need not claim Core; no existing compiler is certified by this document.

## Required facilities

| Area | Required subset | Master reference |
|---|---|---|
| Program structure | Explicit STARTUP SUB, file-scope SUB and INTEGER FUNCTION, INCLUDE, target selection as documented by compiler | STARTUP SUB; INCLUDE; TARGET; SUB; FUNCTION |
| Types and storage | Signed INTEGER, fixed-capacity STRING, scalar GLOBAL/DIM and LOCAL, fixed one-dimensional INTEGER arrays at file scope | GLOBAL / DIM; ARRAY DECLARATION; LOCAL |
| Constants | INTEGER and STRING user constants; TRUE and FALSE | USER-DEFINED CONST; Boolean and dialog results |
| Expressions | INTEGER arithmetic, MOD, comparisons, Boolean and bitwise operators, parentheses; STRING concatenation and comparison | Integer expressions; string expressions; Assignment |
| Control flow | IF/ELSEIF/ELSE, FOR/NEXT, DO/LOOP, EXIT FOR, EXIT DO, SELECT CASE, GOTO and labels | Corresponding statement entries |
| Calls | Nonrecursive nested calls, INTEGER scalar BYVAL (implicit and explicit), INTEGER scalar BYREF including forwarding, INTEGER function results, EXIT SUB/FUNCTION | SUB; FUNCTION; Parameters; Procedure and function calls |
| String operations | Len, Asc, Chr$, Left$, Right$, Mid$, InStr, Str$, Val; fixed STRING operands and assignment destinations | Corresponding function entries |
| Integer helpers | Abs, Sgn, Min, Max | Corresponding function entries |
| Array operations | Indexed reads/writes and LBOUND/UBOUND for fixed INTEGER arrays | ARRAY DECLARATION; UBOUND / LBOUND |
| Errors | ERROR, ON ERROR GOTO label/0, ON ERROR RESUME NEXT, RESUME forms, ERR and Err.Number; checked arithmetic and indexing | ERROR; ON ERROR GOTO; RESUME; error metadata |
| Termination | END, normal return from startup procedure | END; STARTUP SUB |

Fixed STRING variables and ordinary string expressions are required. Dynamic STRING, LONG, SINGLE, recursion, extended storage, DATA, GUI, audio, filesystem, console, networking and host integration are optional. No mandatory I/O or new API is introduced. TARGET identifiers remain compiler-defined. Eligible quantity results may use the master’s existing INTEGER substitution rule. Unsupported facilities must be diagnosed, not silently given different semantics. Supported optional facilities obey the master, including error 28 on activation exhaustion and strict binary32 when SINGLE is supported.

## Minimum simultaneous capacities

| Resource | Minimum guaranteed capacity |
|---|---:|
| File-scope INTEGER scalars | 32 |
| File-scope fixed STRING variables | 4, each 127 characters |
| File-scope fixed INTEGER arrays | 2, each 128 elements (indexes 0–127) |
| User procedures and functions | 32 total, including startup |
| Simultaneously active nonrecursive user invocations | 8, including startup |
| Formal parameters per invocation | 4 INTEGER, any mixture of BYVAL/BYREF |
| Local INTEGER variables per invocation | 8, excluding parameters and function result |
| Local fixed STRING variables per invocation | 1 of capacity 127 |
| Live INTEGER expression intermediates | 8 per invocation |
| Live string expression intermediates | 2 per invocation, each 254 characters |
| Nested structured blocks | 4 per invocation, including four FOR loops |
| Labels and user constants | 32 each per program |
| INCLUDE nesting | 4 included-file levels below root |
| Source identifier length | 31 characters excluding type suffix |
| Source physical line length | 255 characters excluding terminator |
| Expanded source | 512 physical lines, subject to the other stated limits |

The source-line floor includes declarations, comments and blank lines after INCLUDE expansion; it does not imply that 512 lines can exceed the other workload bounds. Identifiers must remain distinguishable under canonical case rules. A program may use every storage floor at once, including active caller storage during a callee's execution and during error handling. Function results, hidden FOR state, BYREF identity, error metadata and compiler/runtime overhead are additional obligations, not deducted from the user-variable counts. Expression capacity refers to values that must be retained for correct evaluation, not a mandated stack algorithm. The string temporary floor permits concatenating two full 127-character strings before assignment clipping. Larger intermediate results are outside the guarantee. The floors do not alter canonical overflow, indexing or string assignment rules.

## Conformance evidence

A claim identifies master checksum, Core level, compiler build, target, supported capacities and optional restrictions. Demonstrate all mandatory facilities and floors on the claimed target using canonical source and a documented state-inspection harness. Record expected/observed results and PASS/FAIL/NOT RUN. Host simulation alone is insufficient. Above-floor workloads are characterization; documented rejection is permitted, not silent semantic changes.

| Test ID | Required workload and expected result |
|---|---|
| C01 | 32 INTEGER globals and four 127-character strings retain independent values; LEN returns 127; concatenation of two full strings produces 254 before clipping to destination capacity. |
| C02 | Two arrays DIM A(127) AS INTEGER and DIM B(127) AS INTEGER; fill and verify every element independently; LBOUND=0, UBOUND=127; invalid index raises error 9. |
| C03 | 32 distinct procedures/functions; eight active nonrecursive invocations including startup; each has eight INTEGER locals and one 127-character local STRING; verify caller values after return. |
| C04 | Four INTEGER parameters mixing BYVAL and BYREF, including forwarding and aliasing; verify BYVAL isolation and BYREF updates. |
| C05 | Expressions retaining eight INTEGER intermediates and two 254-character string intermediates per active invocation; verify evaluation order, values and clipping. |
| C06 | Four nested FOR loops, two iterations each, yield 16 visits; exercise other required structured statements and legal GOTO separately. |
| C07 | Error handling across nested calls, ERROR, ERR/Err.Number, RESUME variants and ON ERROR GOTO 0; verify continuation and preservation on checked overflow. |
| C08 | 32 labels, 32 constants, distinct 31-character identifiers, 255-character physical lines and four nested INCLUDE levels in a 512-line expanded source; verify correct symbol resolution and execution. |
| C09 | Combined workload: all simultaneous storage floors, eight active calls, retained expression values, four nested blocks and enabled error handling; verify independent state and correct return. |
| C10 | Mandatory-surface coverage: additional positive and negative cases for every required syntax and semantic rule in section 1, including string helpers and unsupported source rejection. |

These are test specifications, not executed fixtures. No compiler is qualified by R025. Exact test programs and combined workload evidence remain to be produced by implementation projects.
