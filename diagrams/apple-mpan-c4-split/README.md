# Apple MPAN C4 PlantUML diagrams

This bundle contains the C4 PlantUML source files for a PSP that already supports standard Apple Pay and is adding Apple MPAN / merchant-token support.

Files:
- `apple-mpan-system-context.puml`
- `apple-mpan-containers.puml`
- `apple-mpan-containers-onboarding.puml`
- `apple-mpan-containers-cit.puml`
- `apple-mpan-containers-mit.puml`
- `apple-mpan-components-orchestrator-cit.puml`
- `apple-mpan-components-orchestrator-mit.puml`

Notes:
- The original combined orchestrator component view has been split into separate CIT and MIT diagrams.
- The container view now has onboarding, CIT, and MIT flow-specific variants.
- These are PlantUML source files and can be rendered with PlantUML plus the C4-PlantUML library.
