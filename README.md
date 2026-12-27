# Roblox VFX Master Kit

An AI agent skill that turns **finished Roblox VFX** into a product you can sell: a clean Studio hierarchy, a controller API, a demo, QA results, export ZIPs, asset permissions, a license, and a store listing.

> The skill does not create visual effects. Bring effects that are already built.

## What is inside

| Path | Purpose |
|---|---|
| `skills/roblox-vfx-pack-sales/SKILL.md` | The skill: scope, start gate, pack definition, hierarchy, controller API, QA, release gate |
| `skills/roblox-vfx-pack-sales/references/delivery-and-sales.md` | Customer ZIP layout, customer documents, sales channels, listing materials |
| `skills/roblox-vfx-pack-sales/references/export-products-vfx.md` | Export workflow, Asset Privacy and permissions, Creator Hub checklist |
| `commands/export-products-vfx.md` | The `/export-products-vfx` command |
| `MASTER_PROMPT.md` | Optional standalone prompt (Thai) covering the whole pipeline, including VFX creation |
| `.claude-plugin/` | Plugin and marketplace manifests for Claude Code |

The skill instructions are written mainly in English.

## Install

### Claude Code (plugin)

Run these inside Claude Code:

```text
/plugin marketplace add Vixort/Roblox_Vfx_MasterKit
/plugin install roblox-vfx-masterkit@roblox-vfx-masterkit
```

Plugin commands are namespaced, so the export command is `/roblox-vfx-masterkit:export-products-vfx`.

### Claude Code (manual copy)

Use this if you want the short `/export-products-vfx` name.

macOS or Linux:

```bash
git clone https://github.com/Vixort/Roblox_Vfx_MasterKit.git
cd Roblox_Vfx_MasterKit
mkdir -p ~/.claude/skills ~/.claude/commands
cp -r skills/roblox-vfx-pack-sales ~/.claude/skills/
cp commands/export-products-vfx.md ~/.claude/commands/
```

Windows PowerShell:

```powershell
git clone https://github.com/Vixort/Roblox_Vfx_MasterKit.git
cd Roblox_Vfx_MasterKit
New-Item -ItemType Directory -Force "$HOME\.claude\skills", "$HOME\.claude\commands"
Copy-Item -Recurse skills\roblox-vfx-pack-sales "$HOME\.claude\skills\"
Copy-Item commands\export-products-vfx.md "$HOME\.claude\commands\"
```

### Other tools

- **Agents that support [Agent Skills](https://agentskills.io/specification):** copy the whole `skills/roblox-vfx-pack-sales/` folder into the tool's skills directory.
- **Claude on the web or desktop:** compress the `roblox-vfx-pack-sales` folder to a ZIP and upload it in the Skills settings.
- **Chat assistants without skills:** paste `MASTER_PROMPT.md` into the project or system instructions.

Without native slash commands, type `/export-products-vfx` as a normal message.

## Usage

1. Build your VFX first.
2. Ask the assistant to package them, for example:

   ```text
   Package my finished effects into a pack called "Ember Blade":
   Fire Slash, Ember Impact, Heat Aura.
   ```

3. Review the Pack Brief, hierarchy, and controller plan, then approve assembly.
4. Test the pack in Roblox Studio and report the results.
5. Run `/export-products-vfx` to prepare the export files, permission plan, and listing.

### Release status labels

The assistant reports progress with fixed labels such as `BRIEF READY`, `PACK ASSEMBLED`, `STUDIO VERIFIED`, `LISTING READY`, and `PUBLISHED`. It must not claim a status without evidence.

## Limitations

- The assistant cannot operate Roblox Studio or Creator Hub unless your tool gives it that access. Otherwise you perform those steps and confirm the results.
- Roblox rules, prices, and dashboard menus change. The skill links to the official pages; check them before each release.
- This repository contains instructions only. It ships no `.rbxm` files, controller code, or VFX assets.

## License

All rights reserved. You may use the files to produce your own packs, but you may not resell or redistribute the files themselves. See [LICENSE](LICENSE).

Not affiliated with Roblox Corporation or Anthropic.
