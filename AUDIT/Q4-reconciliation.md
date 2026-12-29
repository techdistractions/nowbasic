# Q4 reconciliation register

Baseline: 61f417374fef0a383e2a1321531470ccbac7030b

All 183 unresolved ledger records mapped exactly once to 19 correction groups. This is a triage register, not final semantic qualification. No master changes. Group decisions require exact source cross-check and requalification; unresolved policy choices must not be silently invented. Earlier PASS entries affected by corrections must be rechecked, including E110. Earlier E1–E14 evidence requires independent verification.

## R01 — Resource contracts

Records: E7 E26 E83 E109 E153 E154 X4 X81 X82 X83 X86 X87 X112 X118 X119

Remove undeclared-name boilerplate and dangling built-in phrase; unify whole resource IDs and consumers; declare example fixtures. Missing ID is explicitly harmless, so X83 is demonstration defect, not startup failure.

## R02 — Network numeric interfaces

Records: E18 X20

Align Sessions/Timeout and session handles across declaration, methods and events; preserve TCP port domain; verify runtime configuration.

## R03 — Geometry and control mutability

Records: E28 E29 E35 E39 E88 E130 E131 E132 E133 E134 E144 E145 X105

Unify family and common properties; preserve flat vs nested coordinate origin; verify fixed tab fit on resize, non-input focus restrictions and explicit enum exceptions. X105 omits required Orientation and geometry in SCROLLBAR syntax; repair example.

## R04 — Editor family contracts

Records: E30 E31 E111 E116 E117 E118 E120 E121 E122 E123 E124 E125 E126 E127 E128 E129 E156 E157 E158 E159 E160 E161 E283 E284 X33 X121 X238

Resolve direct contradictions in Multiline/VScroll (both writable and forbidden); retain creation-only unless owner-approved runtime semantics exist. Apply approved MaxLength, WordWrap, AcceptTab and TabWidth changes; distinguish fixed ENHTEXT flags, read-only TREE.Text and editor operations. Define line semantics, load/save and fixture.

## R05 — Selection and events

Records: E32 E33 E40 E48 E50 E60 E61 E102 E137 E155 X35 X59

Align LONG indexes and family-specific Boolean values; reconcile event ownership, selection on shrink/collapse, focus eligibility and menu caption. Guard invalid TREE selection in example.

## R06 — Native paths and volumes

Records: E36 E37 E38 E113 E115 E270 E271 E277 X38 X92 X225 X258 X266

Remove DOS-only requirements; clarify directory enumeration and side effects; use native paths and explicit volume prerequisites. Preserve legitimate DOS examples only when clearly identified.

## R07 — Buttonstrip resource cells

Records: X30

Common Icons entry explicitly requires Separators for zero ID; family says zero alone sufficient. Correct common entry and fixture; include E110 in requalification despite earlier PASS.

## R08 — Expressions and procedures

Records: E64 E181 E189 E192 E205 E226 X14 X151 X152 X154 X253 X256

Align general expressions and typed arrays; END expression alias; clarify loop tests and CASE ordering. ON ERROR explicitly invocation-local and EXIT SUB explicitly current SUB; wrap ambiguous top-level handler examples in named SUBs rather than invent implicit scope.

## R09 — Audio

Records: E179 E182 E184 X43 X114 X135 X136

Separate format-defined bank limits from implementation ceilings; portable tone output and unavailable behavior; explicit audio fixtures.

## R10 — File channels and binary encoding

Records: E208 E211 E212 E213 E215 E235 E236 E237 E238 E279 X171 X234 X235 X236 X237

Remove device-number ceilings; reconcile binary byte order and short reads, text records, seek origin and count validation; specify fixtures. Do not choose new binary representation without canonical evidence.

## R11 — String and numeric functions

Records: E200 E225 E227 E228 E229 E231 E232 E233 E234 E246 E247 E249 E253 E254 E255 E256 E257 E258 E259 E260 X202 X214

Unify LONG count/index results and examples; resolve boundary behavior, formatting and conversions. CINT/CLNG explicitly truncate but range wording is ambiguous; verify intended ordering before edits.

## R12 — Random and host text

Records: E201 E221 E222 E223 E267

Remove bootstrap details; date/time currently only runtime text, random result depends on state. Decide whether portable format/sequence is intended rather than inventing it.

## R13 — Dialogs and file status

Records: E218 E219 E220 E272 E273 E274 E275 E276 X227 X228 X229 X231 X233

Clarify capacity, cancellation, status and overwrite contracts; isolate file fixtures. Do not infer success-code mapping from examples that only display status.

## R14 — System representations

Records: E285 E290 E293 E295 E296 E304 E306 E308 X246 X248 X249

Retain explicit enum representations; clarify host fallback and coordinate type/origin. Pointer DEFAULT=0 explicitly defined; color DEFAULT is contextual, verify color grammar before closing.

## R15 — Clipboard and app messaging

Records: E313 E314 E316

Replace native CF_TEXT/locking/identity-window mechanisms with observable portable behavior.

## R16 — Graphics and enumeration

Records: E319 E325 E326 E330 E331 E333 E334

LONG measurements/counts/indexes; preserve defined masks and color representations; clarify invalid coordinates and enumeration.

## R17 — MDI close semantics

Records: E174 E175

Cross-reference Closing cancellation and close request semantics; avoid inventing synchronous completion.

## R18 — External executable

Records: X159

Explicit fixture already stated; assess syntax separately from availability; native execution not part of specification audit.

## R19 — Runtime slots

Records: X276 X277

Verify template and static-parent LOAD, pre-load geometry, event index and ThisForm against runtime object grammar.
