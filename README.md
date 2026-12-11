# DomainCraft Skills

Agent skills for working on DomainCraft projects — modeling `domain.yaml` and building on the code it generates.

This file is only an install guide and index. Instructions and rules live in each skill (`SKILL.md`).

## Install

- **Marketplace:** via [domaincraft-agent-plugins](https://github.com/Fellmonkey/domaincraft-agent-plugins) — follow that repo's setup instructions.
- **Manual:** copy the `domaincraft-*` folders you need into your agent's skills directory.

**Load order:** `domaincraft-core` first, then the language/framework skill on top — `react/vue → ts → core`, `csharp/go/ts → core`.

## Skills

| Skill | What it covers | Take it when |
|-------|----------------|--------------|
| [`domaincraft-core`](domaincraft-core/) | Domain modeling in `domain.yaml`, the CLI workflow, and the binding rules for generated vs custom code. | Any DomainCraft task: modeling, editing `domain.yaml`, or attaching logic to generated code in any layer. |
| [`domaincraft-csharp`](domaincraft-csharp/) | The generated C# backend API: its architecture and where custom business logic goes. | Implementing or extending business logic in a generated C# API. |
| [`domaincraft-go`](domaincraft-go/) | The generated Go backend API: its layout and where hand-written code goes. | Building, extending, or debugging a generated Go API. |
| [`domaincraft-ts`](domaincraft-ts/) | The framework-agnostic TypeScript data layer and generated client. | Working with the generated TS client, or wiring a frontend to a DomainCraft API. |
| [`domaincraft-react`](domaincraft-react/) | React glue over the TS client, plus recipes for building screens against it. | Building React screens, hooks, or forms on a DomainCraft API. |
| [`domaincraft-vue`](domaincraft-vue/) | Vue glue over the TS client, plus recipes for building screens against it. | Building Vue screens, composables, or forms on a DomainCraft API. |

Bridge IDs and availability are not listed here — see the bridge registry via `domaincraft bridges`.
