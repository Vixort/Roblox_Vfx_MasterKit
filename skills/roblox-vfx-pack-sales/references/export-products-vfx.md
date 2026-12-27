# `/export-products-vfx`

Part of the `roblox-vfx-pack-sales` skill.

## Purpose and invocation

Treat the exact user command `/export-products-vfx` as an instruction to run the **post-production export and sales-readiness workflow** for the currently completed VFX Pack. This command is for productization/export only. It does not create, redesign, model, texture, animate, or otherwise author VFX; those tasks remain assigned to the separate VFX-creation skill.

This is a skill-defined chat command. It is not automatically registered as a native slash command in every AI application. In an application without custom slash-command support, the user can type `/export-products-vfx` in the conversation and the assistant must follow this file.

When invoked:

- Start the export workflow immediately; do not ask whether the user wants to begin.
- Reuse the current Pack Brief, pack name, effect list, version, product tier, and sales-channel decisions. Do not ask for details already known.
- If essential export input is missing, ask only for the missing item. Use sensible defaults for nonessential details, and record the assumption.
- Do not start exporting if the VFX handoff is incomplete or the Pack has not been assembled. Return a concise blocker list and mark incomplete checks `NOT TESTED`.
- Never claim to have uploaded assets, changed Creator Hub settings, granted permissions, saved an `.rbxm`, published an asset, or created a local archive unless the required tool or Roblox Studio action actually completed and the resulting artifact/status was verified.

## 1. Pre-export audit

Before exporting, create an export audit for the current pack:

1. Confirm the exact pack name, Pack ID, version, product tier, delivery route (Creator Store, direct delivery, or both), and intended creator ownership (individual account or group).
2. Inventory every effect and every child dependency, including Model, MeshPart, Mesh, Image/Texture, Decal, Animation, Audio/Video if present, ModuleScript, Script, and other referenced assets.
3. Record each cloud asset's asset ID, asset type, current owner, current privacy/access status where visible, moderation/draft/published state where visible, and which effect references it.
4. Identify whether each item is an original local source file, a Roblox cloud asset, an instance embedded in the Model, or a third-party dependency. Do not assume that a cloud asset is embedded in the `.rbxm`.
5. Confirm that the pack's controller and API are the versions actually included in the exported Model. Check every sample code path against the shipped ModuleScript.
6. Check source rights and the chosen license tier. Do not export or distribute third-party or purchased source files unless the creator has explicit redistribution rights.
7. Record unresolved, unowned, inaccessible, Draft, under-review, rejected, or otherwise unverified dependencies as blockers. Do not label the pack sale-ready while a required dependency is unresolved.

Produce `ASSET_DEPENDENCIES.csv` with at least these columns:

```csv
AssetName,EffectID,AssetType,AssetID,Owner,PrivacyStatus,PublicationStatus,UsedBy,PermissionTarget,PermissionStatus,SourceFile,IncludedInCustomerTier,CheckedAt,Notes
```

Use `UNKNOWN` or `NOT CHECKED` rather than guessing. Keep the CSV synchronized with the IDs actually referenced by the exported Model and scripts.

## 2. Export the Roblox Studio deliverables

Prepare both a local Studio export and, when the chosen sales channel requires it, a Roblox cloud Development Item:

**Local Roblox Studio files**

- Save the complete customer-facing Pack Model to `[PackName]_VFX_Pack_v[Version].rbxm` using Roblox Studio's supported Save/Export to File workflow.
- Save the demo place as `[PackName]_Demo.rbxlx` or `.rbxl` from Studio.
- Optionally save a separate clean integration test place if it materially helps QA.
- Re-open the exported `.rbxm` in a clean test place and verify hierarchy, scripts, references, and playback. Re-open the demo place too.
- Do not hand-edit Roblox model/place binary formats.

**Roblox cloud Model**

- In Studio, select the final Pack Model and use **Save to Roblox**.
- Set Content Type to `Development Item` and Asset Category to `Model`.
- Set the intended creator. For paid Creator Store Models, use an eligible individual creator account: Roblox's current documentation says paid Creator Store assets must be owned by an individual account; group-owned assets are ineligible for paid sale.
- Record the created Model asset ID and its owner in the manifest.
- Do not confuse uploading/saving a Development Item with publishing or listing it on the Creator Store. Distribution and pricing are configured separately on the asset's Creator Hub page.
- Before a Creator Store listing, verify the current dependency rules and limits. Roblox's current Model guidance specifies fewer than 15,000 dependencies; dependencies must be Open Use or Restricted assets uploaded by the seller, with the documented audio/video exception for Creator Store-acquired assets. Verify mesh/texture technical requirements against current Roblox documentation before release.

Do not select a different creator account merely for convenience. Ownership, seller eligibility, and dependency ownership must be consistent with the product's distribution plan.

## 3. Export local source and working assets

Create a seller-side local archive containing the original files that are actually available in the working project. Typical formats may include `.blend`, `.fbx`, `.obj`, `.gltf`, `.png`, `.tga`, `.psd`, `.wav`, and project/configuration files, depending on the assets and licenses.

Rules:

- Preserve original filenames and organize by effect or asset type. Do not convert, flatten, overwrite, or delete the only original source file during export.
- Keep a copy of the final Roblox-ready exports separately from editable authoring sources.
- Do not claim that a Roblox cloud asset has been downloaded or reconstructed as a source file unless that exact file is available and verified.
- If the user has no original source file for a cloud asset, record the asset ID and mark the local source as `NOT PROVIDED`; do not fabricate a replacement.
- The seller's internal source archive and the customer's delivery archive must be separate.
- Include editable source files in the customer ZIP only when the selected tier/license explicitly includes them. Otherwise retain them in the internal archive and exclude them from customer delivery.
- Never include credentials, API keys, private account data, private customer projects, temporary files, unused drafts, or unrelated third-party assets.

## 4. Roblox Asset Privacy, permissions, and player visibility

This section is mandatory. The command must produce a clear, per-asset permission plan and a list of Roblox dashboard actions the user must complete.

### A. Understand the two access states

Roblox Asset Privacy has two states for supported asset types:

- **Open Use** — any creator/experience can use the asset without an individual permission grant.
- **Restricted** — a creator or experience must have permission, or must have acquired the content through the Creator Store, before it can use the asset.

Important rules that must be stated in the export report:

- Setting an asset to Open Use is irreversible; Roblox does not let the owner switch that asset back to Restricted. Never recommend Open Use as a routine fix for a paid product.
- The account-level Asset Privacy switch controls the default for newly created Images, Decals, and Meshes. It does not control all asset types.
- Under Roblox's current Asset Privacy rules, Model, MeshPart, Package, and other listed asset types have their own defaults, and the Asset Privacy setting does not change them. Check the current official documentation for any changes.
- Asset Privacy controls use permissions, not whether the asset's metadata (such as name/description) is visible. It is not DRM and does not prevent copying or redistribution of files a customer has legitimately obtained.
- Open Use and Restricted are not the same thing as Creator Store listing visibility. Distribution must be configured separately on the Creator Store listing page.

### B. Recommended route for a paid Creator Store Model

For a paid Model that contains Mesh/Texture dependencies:

1. Before importing new dependencies, consider enabling Asset Privacy for the individual creator account in Creator Dashboard. The current navigation is **Profile > Settings > Advanced > Asset Privacy**. This makes newly created Images, Decals, and Meshes Restricted by default; verify the switch and actual status for every uploaded asset.
2. Keep the paid Model and its MeshParts Restricted. Never set them to Open Use.
3. It is acceptable for a Creator Store Model to contain Restricted dependencies that the seller created and uploaded. Do not include Restricted dependencies uploaded by another creator. Use Open Use third-party dependencies only when the rights and Creator Store rules permit their inclusion.
4. Buyers who acquire the composite content through the Creator Store can use its Restricted dependencies under Roblox's current Asset Privacy rules. Do not tell buyers that they must make all dependencies Open Use.
5. Upload/save the parent Model as a Development Item, then open its Configure page in Creator Hub. Verify the dependency requirements, complete the product details and previews, enable **Distribute on Creator Store**, set USD pricing only if the seller account is approved, and save changes.
6. Confirm the listing is public/visible and test acquisition/insertion from a buyer perspective where possible.

Do not confuse the Asset Privacy setting with the setting that makes a Model purchasable/listed. They are separate controls.

### C. Direct customer sale or commission

For direct delivery of an `.rbxm` or a private cloud Model:

1. Treat the exported `.rbxm` as a container that may reference cloud Asset IDs. The file alone does not guarantee the buyer's experience has permission to load every Restricted dependency.
2. Ask the buyer for the Roblox creator account/group details or the target Experience's **Universe ID** before granting access. Do not request passwords, cookies, API keys, or account recovery data.
3. For each Restricted Model, MeshPart, Mesh, Image, Decal, Animation, or other dependency, determine the correct permission method supported for that asset type.
4. Where appropriate, use the asset's Creator Hub **Permissions** page. For collaborator sharing, add the buyer's creator account or group under **Collaborators**. Individual collaborators may need to be a Roblox friend; group sharing requires the relevant group experience-edit permission. Explain that collaborator sharing can allow the buyer to use the asset in their own or group experiences, not merely inspect a single file.
5. Where direct Experience access is the correct method, use **Permissions > Experiences > Add experiences** and enter the buyer's exact Universe ID. The buyer's experience must be editable by the asset owner or an eligible group member for this workflow.
6. Apply permissions to the parent Model and every Restricted dependency that the buyer's experience needs. Do not assume that granting access to the parent Model automatically grants all child Mesh/Image/Animation dependencies.
7. Test in the buyer's target experience or a controlled test experience owned by the buyer, checking Studio Output and runtime visibility.
8. Roblox currently states that once an Experience has permission to use a Restricted asset, that Experience permission cannot be revoked. Therefore, before any direct permission grant, present the exact asset list and exact target Universe ID and obtain the user's explicit confirmation. Do not grant permanent Experience permissions autonomously.

If the buyer cannot provide a Universe ID or the seller cannot satisfy the required collaboration/experience access conditions, mark permissions `BLOCKED` and explain that the customer must complete the Roblox permission step before the effects can load in their published game. Do not claim that sending the `.rbxm` or asset IDs alone grants rights.

### D. Ensure players can actually see the assets

Before a product is described as usable in a published game, verify all applicable conditions:

- The uploaded cloud asset version is **Published**, not only `Draft`.
- Roblox moderation is complete and has not rejected/blocked the asset.
- The target Experience has permission to load every Restricted asset dependency, or the customer acquired the asset through the Creator Store under the applicable rules.
- If a script loads an asset by ID at runtime, verify that the referenced asset is Published; do not assume publishing the place automatically publishes every ID loaded only by scripts.
- The Experience/place itself is published and the shipped Model/Controller references the correct IDs.
- Test at runtime, not only in the seller's Studio session. Check the Output window for permission errors, missing asset warnings, or moderation-related messages.

Draft Status is a beta feature that requires Asset Privacy. If it is enabled, a `Draft` version loads in Studio only for the owner/Team Create collaborators and does not load for players. Sharing or exposing a draft can publish its latest version, so finish and validate the asset before granting access or listing it. Re-check the current Draft Status documentation because the feature is subject to change.

## 5. Export folder structure and two separate ZIPs

Prepare an internal archive and a customer archive. Never bundle private seller working files into the customer ZIP by default.

Recommended seller-side export folder:

```text
[PackName]_EXPORT_v[Version]/
├── 00_EXPORT_REPORT/
│   ├── EXPORT_SUMMARY.md
│   ├── ASSET_DEPENDENCIES.csv
│   ├── ASSET_PERMISSION_MATRIX.csv
│   ├── FILE_MANIFEST.csv
│   └── QA_REPORT.md
├── 01_ROBLOX_STUDIO/
│   ├── [PackName]_VFX_Pack.rbxm
│   ├── [PackName]_Demo.rbxlx
│   └── [PackName]_Integration_Test.rbxlx   [optional]
├── 02_LOCAL_SOURCE_ASSETS_INTERNAL/
│   ├── Blender/
│   ├── Meshes/
│   ├── Textures/
│   ├── Images/
│   └── Other_Source/
├── 03_CUSTOMER_DOCUMENTATION/
│   ├── README.md
│   ├── INSTALLATION.md
│   ├── API_REFERENCE.md
│   ├── LICENSE.txt
│   ├── CHANGELOG.md
│   └── DEPENDENCIES_AND_PERMISSIONS.md
├── 04_MARKETING/
│   ├── Cover.png
│   ├── Previews/
│   └── Showcase.mp4
└── 05_STORE_LISTING/
    ├── TITLE.txt
    ├── SHORT_DESCRIPTION.txt
    └── FULL_DESCRIPTION.md
```

Create a separate customer ZIP named `[PackName]_CUSTOMER_v[Version].zip`, using the layout in [delivery-and-sales.md](delivery-and-sales.md).

The customer archive must not contain `02_LOCAL_SOURCE_ASSETS_INTERNAL` or internal permission notes. Only include source files in `04_SOURCE_FILES` when the purchased tier grants those files. If a file is absent, do not create an empty placeholder and imply that it is included; instead record `NOT PROVIDED` in the export summary.

## 6. Creator Hub action checklist

Generate a task checklist tailored to the selected delivery channel. Link the relevant official Roblox help page in the report.

For a Creator Store release, list actions such as:

- Check the creator account and seller eligibility.
- Check that the paid Model is owned by an eligible individual creator account, not a group.
- Verify every dependency's asset ID, owner, Restricted/Open Use state, and permitted use.
- Confirm no third-party Restricted dependency is included.
- Confirm asset versions are Published and moderation-approved.
- Open the Model's Creator Hub Configure page; complete title, description, category/genre, preview media, and Try in Roblox demo where available.
- Enable Creator Store distribution and set USD price only if the approved seller account allows it.
- Confirm the listing is visible and inspect the buyer acquisition/insertion flow.

For direct customer delivery, list actions such as:

- Confirm buyer identity through public Roblox account/group identifiers only.
- Confirm the exact target Universe ID if experience-level permission is required.
- List each Restricted asset that must be shared.
- Explain the irreversible nature of Experience permissions.
- Obtain explicit approval before granting access.
- Grant permissions using the supported Creator Hub/Asset Manager UI, then test from the buyer's Experience.

Do not invent exact UI labels if Roblox changes them; verify current instructions from the linked official pages each time `/export-products-vfx` is run.

## 7. Output produced by the command

At the end of the command, return:

1. **Export Summary** — pack name, version, tier, delivery channel, and archive locations/links actually created.
2. **Roblox Studio Files** — exact `.rbxm` and demo file status (`CREATED`, `NOT CREATED`, or `NOT TESTED`).
3. **Local Asset Archive** — list of actual source files included and missing source inputs.
4. **Asset ID & Permission Matrix** — every dependency and its owner/privacy/publication/permission state.
5. **Roblox Actions Required from the User** — exact Creator Hub/Studio steps not performed by the assistant.
6. **Customer Delivery Contents** — what the customer ZIP contains and what it intentionally excludes.
7. **QA Results** — `PASS`, `FAIL`, or `NOT TESTED` with evidence.
8. **Release Status** — one of `EXPORT BLOCKED`, `EXPORT FILES READY`, `PERMISSIONS READY`, `STUDIO VERIFIED`, `LISTING READY`, or `PUBLISHED`.

`EXPORT FILES READY` means the local file bundle has been created and checked. It does not mean the cloud assets have correct permissions, the product is visible to buyers, Creator Store moderation is approved, or the asset is published. Use `PERMISSIONS READY` only after the intended buyer/Experience permissions are verified. Use `PUBLISHED` only after the live listing or published Experience is actually verified.

## Official Roblox References

Re-check these primary references before release:

- [Creator Store: distribute and sell assets](https://create.roblox.com/docs/production/creator-store)
- [Models: create, upload, distribute, and sell](https://create.roblox.com/docs/parts/models)
- [Assets and asset IDs](https://create.roblox.com/docs/projects/assets)
- [Asset Privacy and permissions](https://create.roblox.com/docs/projects/assets/privacy)
- [Draft Status: Draft vs Published](https://create.roblox.com/docs/projects/assets/draft-status)
- [Studio Importer](https://create.roblox.com/docs/studio/importer)
- [Script types and locations](https://create.roblox.com/docs/scripting/locations)
- [ModuleScripts](https://create.roblox.com/docs/scripting/module)
- [Remote events and callbacks](https://create.roblox.com/docs/scripting/events/remote)

Re-check these official pages whenever `/export-products-vfx` is run. Asset Privacy, Draft Status, seller eligibility, Creator Store limits, and Creator Hub UI may change. Use DevForum and Reddit to understand community delivery practices and buyer expectations, not as substitutes for official rules.
