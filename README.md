# NowBasic — A modern BASIC for classic computers

NowBasic (New Old Windows BASIC) is a structured BASIC programming language designed for graphical and general-purpose applications on resource-constrained computers.

Originally developed for the earliest versions of Microsoft Windows, NowBasic has evolved into a platform-independent language specification supporting a growing family of compilers and development environments.

Its design emphasises compact applications, efficient execution, accessible programming and the ability to develop software directly on classic hardware.

**Project status:** Experimental, pre-release. The language specification is available; compiler implementations vary in maturity and coverage.

## The language

NowBasic combines familiar BASIC syntax with a declarative graphical interface and event-driven programming. The language specification includes:

- Structured procedures, functions, typed variables, arrays and error handling.
- Forms, controls, menus, dialogs and multiple-document interfaces.
- Graphics, colours, fonts, images and audio.
- File handling, serial communications and networking.
- Reusable source files through `INCLUDE`.

Implementations can support subsets appropriate to their hardware and operating systems. Native compilation is a central goal of the Windows compiler projects, but the language does not prescribe a particular implementation technique.

### A small example

A form with a button that changes its caption when clicked:

```basic
STARTUP FORM MainForm

FORM MainForm
    Caption = "Hello, NowBasic!"
    Width = 240
    Height = 120

    BUTTON ActionButton
        Caption = "Press me"
        Left = 12
        Top = 12
        Width = 100
        Height = 22
    END BUTTON
END FORM

SUB ActionButton.Click()
    MainForm.Caption = "Hello from NowBasic!"
END SUB
```

NowBasic source files use the `.NBS` extension. This example illustrates the language syntax; execution requires a compiler supporting the relevant form and control facilities.

## Language specification

**[Read the official NowBasic language reference — master.langref](LANGREF/master.langref)**

The master is the authoritative definition of NowBasic syntax, types, properties, methods, events and observable behaviour. It is independent of operating system, processor, executable format and compiler architecture.

Official implementations may support subsets of the master, but may not introduce language surface absent from it. Compiler-specific capabilities, target identifiers and restrictions belong in implementation documentation.

See [specification metadata and governance](LANGREF/README.md).

## Compilers and development environments

| Project | Focus | Status |
| --- | --- | --- |
| NOWN16 | Native 8086 compiler for early 16-bit Windows | In development |
| NOWN32 | Compiler for Windows 3.1 with Win32s, with NE and PE output goals | In development |
| [NBMICRO](https://github.com/techdistractions/NBMICRO) | Compact compiler and integrated IDE for Windows 1.01, 2.03 and 3.0 real mode | Public work-in-progress release |
| NBNANO | Compact NowBasic compiler and editor for early Windows | Experimental |
| NBATOM | Minimal, primitive-oriented NowBasic compiler research | Research |
| NBMOD | NowBasic Modern compiler development | In development |
| TIDE | Lightweight visual development environment for early Windows | In development |
| SIDE | More extensive development environment for Win32s | In development |

The original Windows development effort aims to support the complete development cycle on XT-class hardware, including editing, visual form design, compilation and execution.

NBMICRO has an initial public work-in-progress release tested on physical hardware. See [NBMICRO releases](https://github.com/techdistractions/NBMICRO/releases).

The table describes project goals and maturity, not verified conformance with every feature of the current master.

## Experimental platforms

Research explores NowBasic implementations beyond Windows, including Atari ST, Macintosh 128K, Commodore 64 GEOS, MS-DOS GEM/3 and OS8088.

These are experimental directions rather than promises of released compilers or complete language support.

## Design philosophy

- **Small systems first:** make productive programming possible on computers with limited memory and processing power.
- **Accessible development:** combine familiar BASIC syntax with declarative interfaces and event-driven programming.
- **Efficient applications:** favour compact native executables where appropriate.
- **Portable language, independent implementations:** define behaviour without requiring a particular operating system or compiler architecture.
- **Develop on the target:** retain the ability to create software directly on classic hardware where practical.

## Supporting tools

Build instructions and implementation details belong with the individual compiler and tool projects.

- [NOWBAT](https://github.com/techdistractions/NOWBAT) — native testing and development automation.
- [NBJWLINK](https://github.com/techdistractions/NBJWLINK) — Windows linker derived from Open Watcom JWLINK, extended for early Windows NE output.
- NBLINKNE — purpose-built NowBasic NE linker.

## Licensing

NowBasic uses component-specific licensing.

| Component | Licence |
| --- | --- |
| Language specification | [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) |
| NBJWLINK | [Sybase Open Watcom Public License 1.0](https://opensource.org/license/Watcom-1.0) |
| Other original NowBasic components | [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) |

The language specification remains controlled. Its copyright holder waives personal author attribution as described in the specification licence notice. Independent implementations are permitted. Third-party dependencies retain their respective licences.

## Development background

NowBasic began in 2026 as an experiment in bringing BASIC programming to the earliest versions of Microsoft Windows. It has evolved through interpreted, P-code and native machine-code compiler experiments into a broader language and compiler ecosystem.

Artificial intelligence has played a significant role in development, including contributions from ChatGPT, OpenAI Codex and Qwen Coder to compiler implementations, tooling, testing and debugging. Development remains human-directed, with language requirements and technical priorities established by the project maintainer.

The project remains experimental, with an emphasis on reproducible builds, regression testing and native compatibility testing.
