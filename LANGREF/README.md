# NowBasic language specification

[`master.langref`](master.langref) is the sole authoritative NowBasic language specification. It defines the language surface and observable semantics independently of compiler implementation and platform.

Official compiler profiles may implement subsets of the master but may not extend its language surface. Target identifiers, implementation limits and platform-specific behaviour are documented separately by each compiler.

Status: Initial release. The language specification remains subject to change as development continues. Compiler conformance is assessed separately. NBR and NFX binary format documentation remains incomplete.

`LANGREF_SHA256`: `8cf2431cabbed26c292eeb59d0464b01ebc77ee53035086438d28af44b9d55aa`.

Changes require the specification owner's explicit approval. Build and test processes must not edit the master. Previous specifications remain available through Git history.

[Core level 1](CORE.md) defines the approved minimum portable language subset, sixteen simultaneous capacity guarantees, and ten conformance test specifications. Core is a conformance level, not a separate dialect.
