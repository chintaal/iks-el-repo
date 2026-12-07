# Working on Kāla

Read `Agent_Start_Here.md` before selecting work. The root implementation plan is the specification; the CSVs are working ledgers derived from it. Keep FR, IKS and source IDs stable. If an original companion backlog later becomes available, reconcile IDs and dependencies explicitly rather than replacing task history.

## Implementation boundaries

- `packages/kala_core` owns deterministic, language-neutral time, astronomy, event, calendar and rule functions. `services/api` validates and exposes them through FastAPI. A CLI and tests must be able to call the same domain without HTTP.
- `apps/web` is a React/TypeScript/Vite workspace on `/`. Use the generated API contract. Cards, timeline, R3F scene and accessible 2D alternative consume one immutable calculation context. Discard stale responses. Never derive authoritative angles from scaled meshes or animation frames.
- `profiles` owns immutable, sourced practice definitions; `content` owns explanations, glossary and curriculum. Keep interface locale, Sanskrit script, observer and practice independent. Label attributed historical hypotheses and symbolic cycles separately from physical astronomy.
- Use local pinned kernels, versioned rules and explicit time/frame/range metadata. Half-open intervals own their start. A missing sunrise is a result. Missing evidence or an unsupported model is a limitation, never a reason to invent a value or widen a tolerance silently.
- `data/manifests` records versions, terms and checksums; `data/fixtures` holds small permitted reference examples with station, convention, precision and tolerance rationale. Private notes belong in `research/private/`; local kernels in `data/kernels/`. Only promote rights-reviewed material to version control.
- Create implementation directories when their first real artifact lands. Do not introduce accounts, billing, another numerical service or a runtime reference-site dependency.

## Closing work

Use the acceptance condition in the task row **and** the relevant spec sections. Calculations need source locators, independent fixtures, boundary/range tests and provenance. UI tasks need live integration, loading/error states, keyboard access and equivalent non-WebGL operation where relevant. Content needs rights, review and honest coverage flags. Never mark your own generated examples as independent references or invent reviewer approval.

Record checks actually run and unresolved limits before handoff. No build/test commands exist at bootstrap; add reproducible commands to the README when tooling lands.
