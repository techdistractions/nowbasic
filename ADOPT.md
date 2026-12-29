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
    Counter = 1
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

Give users a short, readable profile that answers these questions:

| Topic | What to document |
| --- | --- |
| Target | Accepted TARGET identifiers and intended environments |
| Execution | How to build, launch and run a program |
| Language | Supported, restricted, unsupported and unverified facilities |
| Capacity | Practical limits on strings, arrays, procedures, memory and other resources |
| Dependencies | Required hardware, operating-system services, libraries and tools |
| Examples | Small, complete programs that can actually run on your target |

A restriction should describe the implementation's capacity or supported subset, not replace canonical language semantics. Distinguish features that are not implemented from features that have not yet been verified.

Keep this profile with your compiler. You can use a .langref file or another readable documentation format. There is no requirement to register an independent target with the NowBasic Project.

## 6. Check that it works

Start with small programs that exercise one feature at a time. Compare their observable results with the master, then test combinations of features, boundary values and error cases.

For example, check numeric ranges and conversions, procedure parameters, array indexes, string capacities and unsupported constructs. If you support graphical facilities, check events, focus, properties and user interaction on the intended environment.

Where practical, run the programs on the actual target or a suitable emulator. Successful compilation alone does not establish correct runtime behaviour. Be clear about what has been tested and what remains unverified.

## 7. Working with AI agents

You can use an AI coding assistant to help design and implement your compiler. Give it the complete master reference, your intended target, your chosen subset, hardware constraints and existing source code. Ask it to consult the relevant language entries before making changes.

Here is a starting prompt you can adapt:

> Build a NowBasic implementation for [target and environment]. Use master.langref as the authoritative language reference. Implement [chosen facilities] using [implementation approach and toolchain]. Preserve canonical syntax and observable semantics. Reject unsupported constructs and document implementation limits. Do not invent keywords, types or behaviour to fill gaps. Add small runnable examples and tests, build and run them where possible, and report actual results and unverified behaviour. Ask for clarification when the reference does not resolve a language question.

Keep the reference available throughout development. Review generated code and test results rather than relying on an agent's assertion of compatibility. If a language question is unclear, raise it with the project instead of having the agent silently choose a new rule.

## 8. NowBasic Project profiles and UNIWIN

The NowBasic Project may publish additional .langref files describing its own compilers and targets. These are implementation profiles, not competing definitions of the language. The master remains authoritative.

[UNIWIN](LANGREF/uniwin.langref) is a planned minimum compatibility profile for compilers supported by the NowBasic Project. Its exact facilities and capacity guarantees are not yet defined. It is intended to help programmers write source that can be used across those compilers.

Independent developers are welcome to adopt UNIWIN when it is defined, but it is not a condition of adopting NowBasic. No universal compatibility guarantee is made for independent implementations.

## 9. Licensing and participation

The master language reference is published under CC BY-ND 4.0, with the additional terms stated in the document. Independent implementations are permitted; the document licence does not prescribe the licence of your compiler or runtime. Do not distribute a modified master as the official reference. Keep your implementation documentation separate.

For questions, suggestions or to share your implementation, use the [NowBasic Project repository](https://github.com/techdistractions/nowbasic).

Start small, document what works, and build on it. The aim is to make NowBasic useful on different systems without requiring them to work the same way internally.
