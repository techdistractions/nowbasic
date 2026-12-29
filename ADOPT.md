# Adopting NowBasic

Want to bring NowBasic to a different computer, operating system or development environment? You can start with a small interpreter, a native compiler, a virtual machine, or a compiler that translates NowBasic into another language. You do not need to reproduce the original Windows implementation.

This guide is for developers working with retro hardware, modern systems, embedded devices, language tools and AI-assisted development. You can adopt the language at a scale that suits your project.

## 1. Start with the language reference

Read [master.langref](LANGREF/master.langref). It is the authoritative description of NowBasic: what valid source looks like, what its types and operations mean, and how programs should behave.

Use its index to find the facilities you need. Read the relevant entries together with their shared rules, particularly those covering types, expressions, procedure calls, scope and errors. Examples illustrate the language; some are fragments that need surrounding declarations or program context.

You do not need to implement everything. Start with a manageable subset and expand when it makes sense. A small machine may support only a few language facilities, while a larger system may support graphical interfaces, files, networking and audio.

## 2. Choose a target

A TARGET identifies the intended compilation environment. The master defines the directive syntax, but your compiler defines which identifiers it accepts and what compilation behaviour they select.

For example, you might choose MYBOARD for a custom computer:

```basic
TARGET MYBOARD

STARTUP SUB Main

SUB Main()
    LOCAL Counter AS INTEGER
    FOR Counter = 1 TO 10
        ' Application logic goes here.
    NEXT Counter
END SUB
```

MYBOARD is an illustrative identifier, not a registered NowBasic Project target. This example requires support for the facilities it uses.

Choose a name that makes sense to your users. Document the hardware, operating system or execution environment it represents. A compiler can support one target or several. Different targets may share the same compiler and runtime.

## 3. Decide what to support

Think about the applications you want people to build. A useful starting point might include INTEGER variables, assignments, expressions, conditional statements, loops and procedures. Add strings, arrays, functions, error handling and other facilities as appropriate.

For a graphical system, consider forms, buttons, labels and events. For a machine without a window manager, you can provide your own implementation of those abstractions if you choose to support them.

These are suggestions, not mandatory adoption requirements. Check each selected facility against the master before implementing it, including its dependencies. Do not assume that behaviour from another BASIC dialect applies to NowBasic.

## 4. Build it your way

The language does not prescribe a processor, executable format, implementation language or compiler architecture.

You might emit native machine code, interpret source, execute bytecode or translate into another language. You can use operating-system services, a custom runtime or a combination of both.

The important distinction is between how a feature is implemented and what a NowBasic program observes. For example, an INTEGER must retain the meaning defined by the master even if the host uses a different native integer size. A button can use a native widget or a custom drawing routine, provided its supported behaviour follows the language reference.

If a facility is too expensive or unavailable, leave it out of your supported subset rather than silently changing its meaning. Reject unsupported source constructs. For supported constructs whose runtime facilities are unavailable, follow the applicable documented error behaviour.

Independent implementations may offer extensions, but identify them separately from standard NowBasic. Official NowBasic Project profiles do not redefine the master or introduce new language facilities.

## 5. Describe your implementation

Give users a practical programming reference for your compiler, not just a list of supported features. A developer should be able to learn the supported language, look up a facility and compile an example without having to guess which parts of the master apply. Start with these details:

| Topic | What to document |
| --- | --- |
| Master reference | Git commit hash or release tag identifying the exact master.langref used, preferably with a permanent link |
| Target | Accepted TARGET identifiers and intended environments |
| Execution | How to build, launch and run a program |
| Language | Supported, restricted, unsupported and unverified facilities |
| Capacity | Practical limits on strings, arrays, procedures, memory and other resources |
| Dependencies | Required hardware, operating-system services, libraries and tools |
| Examples | Small, complete programs that can actually run on your target |

A restriction should describe the implementation's capacity or supported subset, not replace canonical language semantics. Distinguish features that are not implemented from features that have not yet been verified.

Keep this profile with your compiler. You can use a .langref file or another readable documentation format. There is no requirement to register an independent target with the NowBasic Project.

### Lay out your compiler LANGREF

Use a plain-text, searchable document such as `myboard.langref`. Organise it by language category, with a contents list or index so readers can find an entry by name. Keep the layout consistent. The following is a suggested structure, not a required file format.

| Section | What readers should find |
| --- | --- |
| Introduction | Compiler identity, build or release, master reference, targets and supported environments |
| Getting started | Installation, source files, actual build and run commands, first working program |
| Program structure | Directives, declarations, scope, entry points and source organisation |
| Data types | Supported types, ranges, storage, conversions and arrays |
| Expressions and operators | Supported operators, precedence, operand and result types |
| Statements | Assignment, control flow, procedure calls and other supported statements |
| Functions and procedures | Signatures, parameters, passing modes, return types and behaviour |
| Forms and controls | Supported objects, declarations, styles and relationships |
| Properties | Object applicability, types, defaults, permitted values and read/write access |
| Methods | Object applicability, signatures, arguments, results and side effects |
| Events | Event signatures, triggering conditions and relevant ordering |
| Other facilities | Supported graphics, files, audio, communications and other services |
| Errors and limits | Error handling, diagnostics, resource capacities and unavailable facilities |
| Example programs | Complete, tested applications, with required assets and expected results |
| Index | Alphabetical lookup of documented facilities |

Only include applicable categories, or mark them explicitly unsupported. For example, a compiler for a machine without graphical facilities does not need pages of unused control entries. Where a compiler supports several targets, identify the targets for each facility or provide separate profiles. Make shared rules easy to find rather than repeating them inconsistently.

### A reusable entry template

Use a predictable layout for each statement, type, function, property, method, event or other facility. Omit fields that genuinely do not apply. Write descriptions in your own words and link to the relevant master entry for authoritative semantics.

```text
CATEGORY: [Statement / Type / Function / Property / Method / Event / ...]
NAME: [Canonical name]
MASTER ENTRY: [Heading in master.langref]
TARGETS: [Supported target identifiers]
STATUS: [Supported / Restricted / Unsupported / Unverified]

SYNTAX
    [Canonical syntax supported by this implementation]

DESCRIPTION
    [What the facility does and when to use it]

TYPES AND ARGUMENTS
    [Operand types, parameter modes, accepted values, result type]

BEHAVIOUR
    [Observable behaviour, side effects, defaults or event conditions]

RESTRICTIONS AND DEPENDENCIES
    [Target-specific limits, required objects, services or libraries]

ERRORS
    [Applicable compile-time diagnostics and runtime errors]

EXAMPLE
    [Complete source program, including declarations and startup]

BUILD AND RUN
    [Actual commands or IDE actions, required files and environment]

EXPECTED RESULT
    [Output, state changes or observable user interaction]

VERIFICATION
    [Compiler build, target, example filename and verification status]

SEE ALSO
    [Related entries]
```

For properties, identify the applicable objects and whether a value is readable, writable or declaration-only. For methods and functions, document parameter order, types and return values. For events, show the correct handler declaration and how to trigger it. For types, document representation and conversions where relevant. For statements and directives, explain placement and scope rules. These details help users write valid programs without guessing.

### Make examples copyable and proven

The master contains illustrative fragments; your implementation reference should go further. Wherever practical, provide a complete, standalone program for each supported facility, with all required declarations, startup code and handlers. A reader should be able to copy the source into an .NBS file and build and run it without repairing missing code.

Use the actual compiler and target to compile and execute each example. State what should happen, including any interaction needed to observe the result. If an example needs a resource file, library, include file or hardware service, supply it or give precise setup instructions. Do not describe a dependent example as standalone.

Keep the source examples as real .NBS files in your project and link to them from the reference. Ideally, generate the displayed source from those files or check that the two copies match. Include them in your regression tests so compiler changes cannot quietly invalidate the manual.

Record the compiler build and target used for verification. Distinguish compiled-only examples from examples successfully executed and checked against their expected behaviour. Label unverified examples clearly; do not present them as proven. For unsupported facilities, explain the restriction instead of supplying a supposedly runnable example.

A single complete example may demonstrate several related entries; link to it from each relevant entry rather than duplicating large programs. Prefer small focused examples for lookup and larger examples for learning how facilities work together.

### Keep the reference useful to people and tools

A good implementation LANGREF is both a human programming manual and a reliable input for code generation tools. Use stable headings, explicit signatures, clear target labels and consistent support status. Keep implementation extensions in a separately labelled section. Update the reference and examples alongside compiler changes.

When asking an AI agent to write an application, provide the implementation LANGREF as the guide to available facilities and the master as the authority for their meaning. Ask it to use only facilities supported by the selected target, respect documented limits, and build and test the generated program. A feature appearing in the master does not mean that a particular compiler implements it.

## 6. Check that it works

Start with small programs that exercise one feature at a time. Compare their observable results with the master, then test combinations of features, boundary values and error cases.

For example, check numeric ranges and conversions, procedure parameters, array indexes, string capacities and unsupported constructs. If you support graphical facilities, check events, focus, properties and user interaction on the intended environment.

Where practical, run the programs on the actual target or a suitable emulator. Successful compilation alone does not establish correct runtime behaviour. Be clear about what has been tested and what remains unverified.

## 7. Working with AI agents

You can use an AI coding assistant to help design and implement your compiler. Give it the complete master reference, your intended target, your chosen subset, hardware constraints and existing source code. Ask it to consult the relevant language entries before making changes.

Here is a starting prompt you can adapt:

> Build a NowBasic implementation for [target and environment]. Use master.langref as the authoritative language reference. Implement [chosen facilities] using [implementation approach and toolchain]. Preserve canonical syntax and observable semantics. Reject unsupported constructs and document implementation limits. Do not invent keywords, types or behaviour to fill gaps. Create an implementation LANGREF with indexed entries, supported signatures, target restrictions and complete copyable examples. Keep the example source files alongside the compiler, build and run them where possible, and report actual results and unverified behaviour. Ask for clarification when the reference does not resolve a language question.

Keep the reference available throughout development. Review generated code and test results rather than relying on an agent's assertion of compatibility. If a language question is unclear, raise it with the project instead of having the agent silently choose a new rule.

## 8. NowBasic Project profiles and UNIWIN

The NowBasic Project may publish additional .langref files describing its own compilers and targets. These are implementation profiles, not competing definitions of the language. The master remains authoritative.

[UNIWIN](LANGREF/uniwin.langref) is a planned minimum compatibility profile for compilers supported by the NowBasic Project. Its exact facilities and capacity guarantees are not yet defined. It is intended to help programmers write source that can be used across those compilers.

Independent developers are welcome to adopt UNIWIN when it is defined, but it is not a condition of adopting NowBasic. No universal compatibility guarantee is made for independent implementations.

Once UNIWIN is defined, a compiler claiming UNIWIN compatibility must accept `TARGET UNIWIN` and satisfy the completed profile's required facilities and minimum capacities. This is a future compatibility rule, not a claim that any compiler supports UNIWIN today.

## 9. Licensing and participation

The master language reference is published under CC BY-ND 4.0, with the additional terms stated in the document. Independent implementations are permitted; the document licence does not prescribe the licence of your compiler or runtime. Do not distribute a modified master as the official reference. Keep your implementation documentation separate. Prefer links to canonical entries and independently written explanations. Verbatim extracts may be quoted subject to the existing licence, its applicable notice requirements and applicable quotation rights; do not redistribute adapted master text contrary to the licence.

For questions, suggestions or to share your implementation, use the [NowBasic Project repository](https://github.com/techdistractions/nowbasic).

Start small, document what works, and build on it. The aim is to make NowBasic useful on different systems without requiring them to work the same way internally.
