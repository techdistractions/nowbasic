# NowBasic language specification

`LANGREF.TXT` is the **sole authoritative language specification** for the NOWBASIC Git monorepo (NOWN16, NOWN32 and optional future targets).

Changes require the specification owner's explicit approval, a reviewed diff, and synchronized `NOWVER` / `LANGREF_SHA256` metadata where appropriate. No MAKE or AUDIT step may edit this file.

Consolidated pre-release review revision: **NOWVER 0.01.02 (102)**; `LANGREF_SHA256`: `5ECEE1C592B9D8EC39BFC1094F48CB8584494BA7244C4A6955EA4FF454A4FC7F`.

This revision applies the approved decision review, subject to review of the exact diff. Target names WIN101, WIN300, MICROWIN, MAC128K and OS8088 are recognised. Target-specific `target.langref` documents remain separate implementation references and are not incorporated into the official LANGREF. See the change log for unresolved evidence-dependent items.

The canonical specification is maintained here in `LANGREF/LANGREF.TXT`. Compiler and port repositories reference this specification and record implementation coverage and testing evidence separately. Local migration copies are not alternate editable masters.
