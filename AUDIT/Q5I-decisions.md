# Q5I decisions

New specification decisions, not verified compiler behavior: runtime tab fit error 5; TREE invalid ID error 9 and collapse selects ancestor; DIRLIST changes CURDIR, FILELIST does not; unavailable path or volume error 5; INTEGER mouse coordinates saturate; GRID selection clamps and invalid cell indexes raise error 9; hidden/disabled focus requests preserve focus; read-only Cut preserves clipboard; CloseAll considers each initial child once; ISO local date and 24-hour time; ScreenDepth INTEGER bits per pixel; global mouse coordinates screen-relative INTEGER. Compiler compatibility and independent semantic requalification remain required.

Remaining open:
E144	entry	7525	PROPERTY: Control.BlitMode	PASS	AMBIGUOUS	BUTTON applicability not explained by PICTUREBOX-only syntax and destination behavior.
E179	entry	8691	METHOD: PlayFX	PASS	AMBIGUOUS	16-effect bank domain may be format-defined; valid index and invalid index behavior need verification.
E201	entry	9393	STATEMENT: RANDOMIZE	PASS	AMBIGUOUS	Seed type and reproducibility contract unspecified here.
E211	entry	9648	STATEMENT: INPUT #	PASS	AMBIGUOUS	DOS CRLF wording should specify portable record handling; EOF behavior defined for final value. Q5C portability or fixture correction applied; remaining semantic cross-reference open.
E213	entry	9696	STATEMENT: GET #	PASS	AMBIGUOUS	Binary scalar representation and short-read behavior require cross-reference.
E225	entry	9989	FUNCTION: Str$	PASS	AMBIGUOUS	SINGLE notation thresholds and rounding not precise enough for deterministic text qualification.
E267	entry	10869	FUNCTION: Rnd	PASS	AMBIGUOUS	INTEGER random result; output range and seed reproducibility need cross-reference.
E285	entry	11349	PROPERTY: System.Windows execution mode and CPU class	PASS	AMBIGUOUS	Windows mode fallback clear; CPUCLASS for modern/non-x86 hosts unspecified.
E290	entry	11494	PROPERTY: System.WINVER	PASS	AMBIGUOUS	Host Windows version code representation and non-Windows sentinel unspecified.
E304	entry	12072	CONSTANT: Boolean and dialog results	PASS	AMBIGUOUS	Dialog result numeric values need cross-reference; Boolean values defined elsewhere.
E306	entry	12120	CONSTANT: Keyboard constants	PASS	AMBIGUOUS	Fixed logical key values but numeric mapping and legacy bank scope need cross-reference.
X119	example	7893	Methods Loadpicture	PASS	AMBIGUOUS	Requires DLL resource320 and DEMO.BMP; portable resource source contract unresolved.
X121	example	8034	Methods TextBox Editor Core	PASS	AMBIGUOUS	Selection yields One; pipe-separated text is not necessarily multiline; clipboard availability and line semantics need verification.
