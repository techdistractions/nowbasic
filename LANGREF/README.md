# NowBasic language specification

[`master.langref`](master.langref) is the sole authoritative NowBasic language specification. It defines the language surface and observable semantics independently of compiler implementation and platform.

Official compiler profiles may implement subsets of the master but may not extend its language surface. Target identifiers, implementation limits and platform-specific behaviour are documented separately by each compiler.

Status: R026 frozen release candidate. Desk review: 603 of 616 items PASS; three NBR/NFX resource-format entries and ten dependent examples remain open or conditional. Compiler conformance is assessed separately.

`LANGREF_SHA256`: `8cf2431cabbed26c292eeb59d0464b01ebc77ee53035086438d28af44b9d55aa`.

Changes require the specification owner's explicit approval. No MAKE or AUDIT step may edit the master. Previous specifications remain available through Git history.

[Core level 1](CORE.md) defines the approved minimum portable language subset, sixteen simultaneous capacity guarantees, and ten conformance test specifications. Core is a conformance level, not a separate dialect. The unresolved NBR/NFX items do not have fabricated binary-format definitions.
