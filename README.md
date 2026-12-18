# KCisSICKnasty

Fallout 4 modding, native F4SE tooling, automated QA pipelines, and MO2/Wabbajack utilities.

## Flagship Repositories

| Repository | Focus | License |
| --- | --- | --- |
| `KCisSICKnasty/LIBnasty` | Zero-comment reusable Fallout 4 script library (`assets/`, `plugins/`, `papyrus/`, `qa/`, `ops/`, `config/libnasty_paths.py`) | MIT (isolated GPL-3.0 `gpl/`) |
| `KCisSICKnasty/CURATEnasty` | MO2 instance curation, safety, changelog, and Wabbajack setup suite (.NET 10 + Python) | MIT |
| `KCisSICKnasty/STAGEnasty` | Standalone game-free Fallout 4 screenshot and scene staging studio (Blender + PyNifly + BA2) | MIT |
| `KCisSICKnasty/MERGEnasty` | Standalone Fallout 4 plugin merge, FormID remap, and ESL eligibility toolkit | MIT |
| `KCisSICKnasty/Coyote-Tobacco-Chew` | Native F4SE engine-fix plugin (`coyotetobaccochew.dll`) & 254 full-plugin limit research | MIT |

## Core Fork Stack (`sicknasty` branch)

11 customized `core_edit` forks maintained on dedicated `sicknasty` branches (upstream `main`/`master` untouched):

- **Agent & Script Tooling:** [AgentCreationKit](https://github.com/KCisSICKnasty/AgentCreationKit), [xEditScripts](https://github.com/KCisSICKnasty/xEditScripts), [xeditlib](https://github.com/KCisSICKnasty/xeditlib), [pyro](https://github.com/KCisSICKnasty/pyro)
- **CommonLibF4 & F4SE:** [CommonLibF4AE](https://github.com/KCisSICKnasty/CommonLibF4AE), [CommonLibF4OG](https://github.com/KCisSICKnasty/CommonLibF4OG), [CommonLibF4RD](https://github.com/KCisSICKnasty/CommonLibF4RD), [CommonLibF4RD-ExamplePlugin](https://github.com/KCisSICKnasty/CommonLibF4RD-ExamplePlugin), [GiddyUp2](https://github.com/KCisSICKnasty/GiddyUp2), [RobCo-Patcher](https://github.com/KCisSICKnasty/RobCo-Patcher)
- **Runtime & Performance:** [Faster-Papyrus](https://github.com/KCisSICKnasty/Faster-Papyrus)

## Standards

- Zero inline/block comments across authored scripts (enforced via GitHub Actions CI in `LIBnasty`).
- Read-only handling of live game/MO2 installs and SHA-256 verification for workspace migrations.
- Strict MIT vs. GPL-3.0 license boundaries.
