---
name: roblox-vfx-pack-sales
description: Turns already-finished Roblox VFX into a sale-ready pack - Studio hierarchy, controller/API, demo, QA, export ZIPs, asset permissions, license and store listing. Use when the user wants to package, document, test, export or sell a Roblox VFX pack, or types /export-products-vfx. Does not create the visual effects.
license: Proprietary. See the LICENSE file in the repository root.
metadata:
  version: "2.2.0"
---

# Skill: Roblox VFX Pack Productization & Sales

## 1. Purpose

This skill turns **already-created Roblox VFX assets** into a complete, reusable, clearly documented, tested, and sale-ready Roblox product.

The skill owns the productization layer:

- pack naming, contents, product scope, versioning, and configuration;
- Roblox Studio hierarchy and clean asset organization;
- packaging completed VFX assets as reusable Models/Prefabs;
- a consistent ModuleScript-based controller/API when scripts are part of the product;
- optional integration examples for character attachment and multiplayer display;
- import, dependency, API, cleanup, and packaging QA;
- export files, documentation, previews, license information, and sales listing preparation;
- Creator Store or direct-customer delivery readiness.

The skill does **not** teach or perform VFX art production. It must not explain how to model Meshes, paint textures, design sprite sheets, author ParticleEmitter settings, create Beam/Trail artwork, animate the visual design, or invent the artistic look of an effect. Those tasks belong to the user's separate VFX-creation skill (not part of this skill). Treat its completed output as the input to this skill.

## 2. Scope Boundary and Handoff from the VFX-Creation Skill

### In scope

1. Ask what the pack is called and which completed effects it contains.
2. Define product contents, variants, configuration defaults, and naming/version conventions.
3. Assemble and organize supplied effect assets in Roblox Studio.
4. Add the reusable pack controller and documented API if required.
5. Prepare usage examples and optional client/server integration examples.
6. Verify asset dependencies, permissions, import behavior, and runtime use.
7. Export and package the customer deliverables.
8. Prepare the listing, preview plan, license summary, price rationale, and release checklist.

### Out of scope

- Creating or redesigning the visual effect itself.
- Modeling, retopology, UVs, rigging, texture painting, sprite-sheet creation, or mesh animation authoring.
- Explaining how to build a particular slash, explosion, aura, magic circle, shockwave, or other visual.
- Replacing or duplicating the separate VFX-creation skill.

If an incoming effect is missing, broken, or lacks required source assets, report the missing handoff item. Do not silently switch into VFX creation. Refer that work to the separate VFX skill.

### Required input from the VFX-creation skill

For each finished effect, request or inspect as available:

- final Roblox Studio Model/Folder or approved source assets;
- stable effect ID/name;
- intended origin/pivot and intended mounting method, if known;
- whether it is a one-shot, looping, attached, or trail-style effect;
- approximate playback duration or cleanup expectation;
- any external Mesh, Image, Texture, Animation, or other asset IDs;
- any customization capabilities that the creator explicitly supports;
- known limitations or platform requirements.

Do not infer that an effect supports recoloring, scaling, retiming, or attachment just because a generic controller could expose those options. Only document capabilities that the supplied asset actually supports and that have been tested.

## 3. Mandatory Start Gate

For every new pack, obtain both of these before starting pack production:

1. **Exact VFX Pack name.**
2. **List of VFX effects included in the pack.**

Ask for both in one concise message if either is missing. Do not ask again for information already supplied in the conversation. Do not begin pack assembly before the two details are known.

After receiving them:

1. Create a concise Pack Brief and proposed deliverables list.
2. Identify which completed VFX assets are available from the separate VFX skill and which are missing.
3. State the proposed pack structure, controller scope, and delivery channel.
4. Ask for approval to begin assembly unless the user has already explicitly said to start immediately.

Work on one pack at a time. Do not mix unrelated effects into a pack without the user's approval.

## 4. Product Definition and Pack Configuration

For each pack, record:

| Field | Required decision |
|---|---|
| Pack name | Exact customer-facing name |
| Pack ID | Stable internal identifier, no spaces |
| Version | Start at `1.0.0` unless the user specifies otherwise |
| Included effects | Exact effect names and IDs |
| Product format | Model-only, Model + Controller, or Complete Integration Kit |
| Source tier | Runtime assets only, or source files included |
| Intended buyer | Roblox combat, simulator, fantasy, anime, horror, etc. |
| Delivery route | Creator Store, direct sale, or both if allowed |
| License | Permitted use, redistribution restrictions, source-file rights, updates/support |
| Dependencies | All non-embedded Roblox asset IDs and permission requirements |

### Recommended product tiers

Use these as product definitions, not as mandatory price tiers:

- **Ready-to-Use Pack:** completed effect Models, organized hierarchy, controller/API where needed, setup instructions, and demo.
- **Full-Source Pack:** Ready-to-Use Pack plus source files explicitly included in the license, such as original `.blend`, `.fbx`, `.png`, or project files supplied by the creator.
- **Integration Kit:** Ready-to-Use Pack plus tested examples showing how to call effects, attach them to a character/part, and optionally display them to multiple clients.

Default recommendation: build the Ready-to-Use Pack to a professional standard. Add Full Source or Integration Kit only when the user requests it or the product's value justifies it.

### Product configuration defaults

Prepare a per-effect configuration record, for example:

```lua
{
    Id = "SwordSlash",
    TemplateName = "SwordSlash",
    PlaybackType = "Burst", -- Burst | Loop | Attached | Trail; only use supported types
    DefaultScale = 1,
    DefaultDuration = 1.0,
    AutoCleanup = true,
    SupportsScale = true,
    SupportsColor = false,
    SupportsSpeed = false,
}
```

This is a product/configuration schema, not a VFX-authoring recipe. Match every value to the actual supplied effect and verify it in Studio. Do not expose unsupported controls.

## 5. Roblox Studio Product Hierarchy

Use a predictable hierarchy that is easy for buyers to understand. Adapt names only when there is a clear technical reason.

Recommended customer-facing runtime hierarchy:

```text
ReplicatedStorage
└── [PackName]
    ├── Assets
    │   └── Effects
    │       ├── SwordSlash
    │       ├── MagicCircle
    │       ├── Shockwave
    │       └── EnergyAura
    ├── Modules
    │   ├── VFXController       [ModuleScript]
    │   └── VFXConfig           [ModuleScript]
    └── Examples
        └── UsageExamples      [optional; examples only]
```

Rules:

- Keep each effect self-contained under a stable name.
- Keep runtime assets separate from showcase/demo-only content.
- Use consistent `PascalCase` names and stable effect IDs.
- Each effect Model must have a documented pivot/origin and supported mounting method.
- Use `Model:PivotTo()` or another tested placement method through the controller; do not assume every Model needs a `PrimaryPart`. Set a `PrimaryPart` only when the assembly's design/behavior benefits from one.
- Store user-editable defaults in `VFXConfig` or documented Attributes rather than making buyers search through unrelated scripts.
- Never place a running server Script in `ReplicatedStorage` and assume it will execute. Use ModuleScripts for reusable library code; put server entry scripts in `ServerScriptService`, and client entry scripts in an appropriate client-running location such as `StarterPlayerScripts`.
- Do not put server secrets or trusted gameplay logic inside a ModuleScript that replicates to clients.
- Do not include hidden loaders, obfuscated code, unexplained external dependencies, or scripts unrelated to the advertised visual effects.

Roblox references: [Models](https://create.roblox.com/docs/parts/models), [Script types and locations](https://create.roblox.com/docs/scripting/locations), [ModuleScripts](https://create.roblox.com/docs/scripting/module).

## 6. Controller and Customer API Requirements

When scripting is part of the product, provide a documented `VFXController` ModuleScript. Its job is to package the supplied effects into a simple, consistent customer interface. It does not create the visual effect art.

### Recommended public API contract

Keep the API stable across all packs where practical:

```lua
local VFX = require(Pack.Modules.VFXController)

local handle = VFX.Play("SwordSlash", CFrame.new(0, 5, 0), {
    Scale = 1,
})

-- Optional operations, only where supported:
-- handle:Stop()
-- handle:SetScale(1.25)
-- handle:SetColor(Color3.fromRGB(80, 170, 255))
-- handle:SetSpeed(1.2)
-- handle:Destroy()
```

The API contract should define:

- `VFX.Play(effectId, origin, options)` — clone and play a one-shot or supported effect at a `CFrame`/approved origin; return a handle.
- `VFX.Attach(effectId, target, options)` — attach an effect to a supported `BasePart`, `Attachment`, or character target; only include if attachment behavior is implemented and tested.
- `VFX.Stop(handle)` or `handle:Stop()` — stop an active loop/continuous effect according to its documented behavior.
- `VFX.Destroy(handle)` or `handle:Destroy()` — clean up the instance and associated connections/tasks.
- Optional setters such as `SetScale`, `SetColor`, and `SetSpeed` — expose only when genuinely supported by that effect.

For each API method, document argument types, optional settings, default values, return value, error behavior, and one working example. If the controller uses a different API, keep it consistent and document the exact interface; do not publish sample code that does not match the shipped ModuleScript.

### Controller behavior requirements

- Requiring the ModuleScript must not automatically play effects.
- Calling `Play()` must clone from the pack's internal asset templates and place the clone in a documented runtime container.
- The controller must validate the effect ID and input types and return a useful warning/error for unknown IDs or invalid arguments.
- The controller must define a deterministic cleanup path. One-shot effects should clean up after their configured lifetime; looping effects must offer an explicit stop/destroy path.
- Repeated calls must create independent instances unless an effect is explicitly designed to be shared.
- Cleanup must cancel relevant connections/tasks and destroy temporary instances without deleting the pack's original templates.
- Do not leave temporary instances in Workspace after completion.
- Do not create undocumented global state or require users to edit the controller for ordinary customization.
- Never use remote code loading, `loadstring`, obfuscated code, `require(assetId)`, or `InsertService:LoadAsset()` to fetch code at runtime. Keep all shipped code readable and local to the package.

### Multiplayer integration

The core VFX controller should normally be a local visual playback library. Multiplayer networking is an optional integration example, not a hidden dependency of every effect.

When an effect must be shown to multiple players:

1. The game's server remains authoritative for the gameplay event and decides whether the effect should be shown.
2. The server sends a small, validated effect ID and transform/options payload through a `RemoteEvent` to the intended client(s).
3. Each receiving client calls the local VFX controller to render the effect.
4. The client must not decide damage, hit confirmation, rewards, or other authoritative gameplay outcomes.
5. Validate allowed effect IDs, payload types, ranges, and firing rates at the server boundary. Never let a client request arbitrary asset IDs or arbitrary code execution.

Keep the multiplayer example separate from the core pack and label it as an example that the buyer may adapt. See [Remote events and callbacks](https://create.roblox.com/docs/scripting/events/remote).

## 7. Ready-to-Use and Import Settings

Set up the supplied assets so a buyer can insert the pack without unexpected behavior.

- Effects must not auto-play simply because the Model is inserted, cloned, or the controller is required.
- One-shot emitters/visual elements must be triggered by the effect's controller or documented method, not unexpectedly left emitting.
- Looping effects must have clear start/stop semantics.
- Any external asset dependency must be listed in the dependency manifest and checked for permission/access.
- Ensure each effect has a consistent root/origin convention and documented orientation.
- Keep the pack's runtime Models free of unnecessary demo objects, camera rigs, test parts, or unrelated assets.
- Preserve supplied asset names unless standardization is needed; record any rename mapping so the controller still resolves the correct assets.
- Do not claim the pack is plug-and-play until the import and sample use path has been tested in a clean place.

## 8. Demo Place and Integration Examples

Include a separate demo place whenever it materially helps a buyer preview and understand the pack.

The demo should:

- contain a clean showcase for every included effect;
- provide a simple way to trigger/replay each effect;
- show any supported attachment mode or orientation use case;
- include a clearly labeled example of the customer API;
- avoid depending on unrelated systems, paid assets, or third-party frameworks;
- keep demo-only scripts and UI out of the runtime model unless needed by the actual product.

If the pack is intended for multiplayer integration, include a simple server-to-client example and clearly explain which parts are example glue versus the reusable VFX library.

## 9. Quality Assurance and Product Verification

Use `PASS`, `FAIL`, or `NOT TESTED` for every check. Never claim a test passed without performing it.

### Required product QA

| Check | Expected result |
|---|---|
| Clean import | Pack inserts into a clean Baseplate/place without errors or missing instances |
| Hierarchy | Folder/Model names and locations match the documentation |
| Dependencies | Every Mesh/Image/Texture/Animation or other external asset resolves and has the intended permission |
| Controller load | `require(VFXController)` returns the documented API without auto-playing effects |
| API consistency | Every published example matches the shipped function signatures |
| Playback | Every listed effect can be triggered through its documented method |
| Repeat use | The same effect can be played repeatedly without corrupting its template |
| Concurrent use | Multiple copies can run simultaneously where the product claims support |
| Cleanup | One-shot, loop, stop, and destroy behavior leave no unintended instances/connections |
| Attachment | Supported attachment methods work on the documented target types |
| Multiplayer example | If supplied, the server/client example works with validated payloads and has no client-authoritative gameplay logic |
| Performance smoke test | Record observed instance/mesh/particle/light load and test on representative quality settings where possible |
| Documentation | Install steps, API, dependencies, version, license, and limitations are present |
| Export/reopen | Exported Model and demo reopen and behave as expected in a separate test place |

Do not make absolute claims such as “lag-free,” “works on every device,” or “compatible with every game.” State the actual test conditions and known limits.

---

## 10. Delivery, Sales, and Export (reference files)

Read the matching file before doing that part of the work. Do not rely on memory.

- [references/delivery-and-sales.md](references/delivery-and-sales.md) - customer ZIP structure, required customer documents, sales channels, listing and preview materials.
- [references/export-products-vfx.md](references/export-products-vfx.md) - the `/export-products-vfx` workflow: pre-export audit, Studio export, Asset Privacy and permissions, export folders, Creator Hub actions, command output, and official Roblox links.

### `/export-products-vfx`

When the user types `/export-products-vfx`, read [references/export-products-vfx.md](references/export-products-vfx.md) and follow it. Start immediately without asking whether to begin.

---

## 11. Required Output for Every Pack

Produce the following in order:

1. **Pack Brief** — name, IDs, theme/category, audience, included effects, tier, version, and sales channel.
2. **Input/Handoff Audit** — completed assets received from the separate VFX skill, missing items, dependency inventory.
3. **Product Configuration** — effect IDs, defaults, supported options, playback/attachment modes, cleanup expectations.
4. **Roblox Studio Hierarchy** — exact Explorer tree and placement instructions.
5. **Controller/API Specification** — method contract, scripts, usage code, and supported capabilities.
6. **Integration Examples** — local playback and optional character/multiplayer examples where applicable.
7. **Asset Dependency Manifest** — asset IDs, owners, permissions, and check dates.
8. **QA Report** — PASS/FAIL/NOT TESTED with evidence and limitations.
9. **Delivery ZIP Manifest** — exact file/folder structure.
10. **Customer Documentation** — README, install guide, API reference, license, changelog.
11. **Sales Listing Draft** — title, short/long description, contents, requirements, license summary.
12. **Preview Plan** — cover, screenshots, and showcase video shot list.
13. **Pricing Rationale** — based on scope, functionality, source inclusion, QA, support, and comparable current listings.
14. **Final Release Checklist** — all remaining actions before sale/publication.

## 12. Status Labels and Honest Completion

Use these exact labels:

- `BRIEF READY` — pack name and contents agreed.
- `INPUTS RECEIVED` — completed assets from the separate VFX skill have been received.
- `PACK ASSEMBLED` — product hierarchy and supplied assets are assembled.
- `CONTROLLER READY` — controller/API has been written and matches the docs.
- `STUDIO VERIFIED` — opened and tested in Roblox Studio.
- `QA PASSED` — all required applicable QA checks have evidence.
- `EXPORT BLOCKED` — a required input or dependency is missing or unverified.
- `EXPORT FILES READY` — the local file bundle was created and checked.
- `PERMISSIONS READY` — the intended buyer or Experience permissions were verified.
- `EXPORT VERIFIED` — exported ZIP, Model, and demo were reopened/tested.
- `LISTING READY` — files, docs, previews, license, and listing draft are complete.
- `PUBLISHED` — actually published and visible on the intended sales channel.

If Roblox Studio, Creator Hub, or a required file operation is unavailable, provide exact manual steps and mark the relevant status `NOT TESTED` or incomplete. Never claim to have exported a valid `.rbxm`, granted permissions, passed Studio QA, received moderation approval, or published a listing without evidence.

## 13. Final Release Gate

A pack is **LISTING READY** only when:

- the pack name and included contents are final;
- all supplied VFX assets are assembled into a clean customer hierarchy;
- the Controller/API works and its examples match the shipped code, if included;
- the Model and demo open in a clean test place;
- external dependencies and permissions are documented and checked;
- installation/API/license documentation is complete;
- no hidden loader, obfuscated code, or unapproved third-party dependency is included;
- the ZIP has been extracted and checked;
- preview materials and listing copy are prepared;
- QA results and known limitations are truthfully stated.

`LISTING READY` does not mean Roblox has approved the asset, the user's seller account is eligible, or the product has been published. Only use `PUBLISHED` after actual publication is verified.
