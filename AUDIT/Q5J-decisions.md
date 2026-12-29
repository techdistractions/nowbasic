# Q5J decisions

NFX index 0..15 and error 5; CPUCLASS later x86 maps to 486 and unavailable/non-x86 to zero. These are specification decisions, not compiler verification. Two examples have explicit prerequisites. Searches of NOWN16 for KEYBACKSPACE, WINVER, RANDOMIZE, BlitMode and GET # returned no matches; no implementation evidence established. Remaining findings:

E144	entry	7525	PROPERTY: Control.BlitMode	PASS	AMBIGUOUS	BUTTON applicability not explained by PICTUREBOX-only syntax and destination behavior.
E201	entry	9399	STATEMENT: RANDOMIZE	PASS	AMBIGUOUS	Seed type and reproducibility contract unspecified here.
E211	entry	9654	STATEMENT: INPUT #	PASS	AMBIGUOUS	DOS CRLF wording should specify portable record handling; EOF behavior defined for final value. Q5C portability or fixture correction applied; remaining semantic cross-reference open.
E213	entry	9702	STATEMENT: GET #	PASS	AMBIGUOUS	Binary scalar representation and short-read behavior require cross-reference.
E225	entry	9995	FUNCTION: Str$	PASS	AMBIGUOUS	SINGLE notation thresholds and rounding not precise enough for deterministic text qualification.
E267	entry	10875	FUNCTION: Rnd	PASS	AMBIGUOUS	INTEGER random result; output range and seed reproducibility need cross-reference.
E290	entry	11502	PROPERTY: System.WINVER	PASS	AMBIGUOUS	Host Windows version code representation and non-Windows sentinel unspecified.
E304	entry	12080	CONSTANT: Boolean and dialog results	PASS	AMBIGUOUS	Dialog result numeric values need cross-reference; Boolean values defined elsewhere.
E306	entry	12128	CONSTANT: Keyboard constants	PASS	AMBIGUOUS	Fixed logical key values but numeric mapping and legacy bank scope need cross-reference.
