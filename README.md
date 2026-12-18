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

25 active forks maintained on dedicated `sicknasty` branches (upstream `main`/`master`/`the-one` untouched):

- **Agent & Script Tooling:** `AgentCreationKit`, `xEditScripts`, `xeditlib`, `pyro`, `papyrus-index`, `papyrus-lint`, `papyrus-lint-action`, `CK-Git-Bridge`, `fallout4-1` (LOOT Fallout 4 masterlist)
- **CommonLibF4 & F4SE:** `CommonLibF4AE`, `CommonLibF4OG`, `CommonLibF4RD`, `CommonLibF4RD-ExamplePlugin`, `F4SEMenuFrameworkExample`, `FO4_Overlays`, `HookMap`, `KeyRouter`, `Addictol`
- **Modding, Runtime & QA:** `GiddyUp2`, `RobCo-Patcher`, `Faster-Papyrus`, `ResaverPP`, `Robo-Voice-Pipeline`, `blender-agent-studio`, `mod-description-workbench`

## Standards

- Zero inline/block comments across authored scripts (enforced via GitHub Actions CI in `LIBnasty`).
- Read-only handling of live game/MO2 installs and SHA-256 verification for workspace migrations.
- Strict MIT vs. GPL-3.0 license boundaries.
