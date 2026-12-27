# Delivery and Sales

Part of the `roblox-vfx-pack-sales` skill.

## 1. Customer Export and Delivery Structure

Deliver a clearly named ZIP. Keep customer files separated from internal working files.

Recommended customer ZIP (the only customer layout; the export workflow uses the same one):

```text
[PackName]_CUSTOMER_v[Version].zip
├── 01_ROBLOX_FILES/
│   ├── [PackName]_VFX_Pack_v[Version].rbxm
│   └── [PackName]_Demo.rbxlx
├── 02_DOCUMENTATION/
│   ├── README.md
│   ├── INSTALLATION.md
│   ├── API_REFERENCE.md
│   ├── DEPENDENCIES_AND_PERMISSIONS.md
│   ├── ASSET_DEPENDENCIES.csv
│   ├── LICENSE.txt
│   ├── CHANGELOG.md
│   └── QA_REPORT.md
├── 03_PREVIEWS/
│   ├── Cover.png
│   ├── Preview_01.png
│   └── Showcase.mp4
└── 04_SOURCE_FILES/                 [only if included in the purchased tier/license]
    ├── Blender/
    ├── Meshes/
    └── Textures/
```

The customer copies of the dependency documents must not contain internal seller notes.

Export rules:

- Use Roblox Studio's Save to File/export workflow for the `.rbxm` customer file. Do not hand-edit model binaries.
- Save the demo as `.rbxl` or `.rbxlx` from Studio.
- A `.rbxmx` copy may be included only if useful and verified; do not treat it as a required second format.
- Keep a test copy of the final ZIP and verify the files open after extraction.
- Include original `.blend`, `.fbx`, `.obj`, `.gltf`, `.png`, or other source files only when the user's license tier explicitly includes them and the creator has rights to distribute them.
- If a texture/mesh/animation is stored as a Roblox cloud asset rather than embedded content, list its asset ID and permissions in `ASSET_DEPENDENCIES.csv`. Do not assume a `.rbxm` file contains every dependency locally.
- Never include working files, private notes, unused assets, third-party copyrighted material, or secrets in the customer archive.

### Required documentation contents

`README.md`:
- what the pack contains;
- supported Roblox Studio/product requirements as verified;
- quick-start overview;
- where to place the pack;
- a short “play your first effect” example;
- link to Installation, API, License, and dependency docs.

`INSTALLATION.md`:
- how to insert/import the `.rbxm`;
- where to place the pack in Explorer;
- how to configure and run the demo;
- where client and server example scripts belong;
- how to verify asset permissions and resolve missing dependencies.

`API_REFERENCE.md`:
- exact method signatures;
- arguments/options and defaults;
- returned handle behavior;
- effect IDs and supported capabilities;
- Play/Attach/Stop/Destroy examples that match the shipped controller.

`DEPENDENCIES_AND_PERMISSIONS.md`:
- which assets are Restricted or Open Use, what the buyer must do to get access, and what is blocked.

`ASSET_DEPENDENCIES.csv`:
- asset name, asset type, asset ID, owner, permission status, usage in pack, and validation date.

`LICENSE.txt`:
- allowed use in games;
- whether commercial use is allowed;
- whether use across multiple experiences is allowed;
- whether editing is allowed;
- whether source files are included;
- redistribution/resale restrictions;
- attribution requirements, if any;
- updates/support/refund terms, where applicable and lawful.

`QA_REPORT.md`:
- Studio version/test date;
- test place/device or emulation conditions;
- each QA item and PASS/FAIL/NOT TESTED status;
- known issues and workarounds;
- dependency/permission check result.

## 2. Sales Channel Readiness

Research current platform requirements before recommending a channel. Do not assume seller eligibility, payment availability, or platform approval.

### A. Roblox Creator Store

When preparing for Creator Store:

1. Confirm the current asset category and whether the deliverable should be listed as a Model or Plugin. A reusable VFX asset collection is generally packaged as a Model unless a Plugin is genuinely required.
2. Confirm that the user owns the asset and all required dependencies, or has explicit rights/permissions consistent with Roblox policy.
3. Check current Asset Privacy settings and dependency rules. Do not include Restricted dependencies created by someone else when the current Creator Store policy prohibits distributing them.
4. Verify current seller eligibility, supported countries, identity/account requirements, ownership requirements, payment provider setup, pricing limits, and listing rules at the time of submission.
5. Use Roblox Studio's **Save to Roblox** flow for the Model, selecting the correct Development Item/Model options and the intended creator account. Check current ownership rules before choosing an individual or group creator.
6. Configure the asset details through Creator Hub: title, description, category/genre where applicable, preview images/video where allowed, Try in Roblox/demo experience when available, distribution setting, and USD price if eligible.
   - Price limits documented by Roblox when checked (December 2026): Models $2.99-$49.99, Plugins $4.99-$249.99.
7. Inspect the final public listing from a buyer's perspective. Confirm the asset can be acquired, inserted, and used with all required dependencies.

Roblox currently documents Model and Plugin sales in USD, seller-account requirements, Asset Privacy, dependency requirements, and listing configuration on the [Creator Store documentation](https://create.roblox.com/docs/production/creator-store). Re-check it before every release because requirements can change.

### B. Direct customer delivery

For commissions or direct sales:

1. Deliver the ZIP bundle and a short install note.
2. Provide the `.rbxm` and demo place, plus source files only if included in the license.
3. For Restricted Roblox assets, grant the intended customer, group, or experience the required access through Roblox's current asset-permission workflow. Do not send a private asset ID and assume that alone grants access.
4. Provide a dependency manifest and a clear support contact/channel chosen by the user.
5. State exactly what the buyer may use, edit, share, and redistribute.
6. Keep proof of the delivered version and a copy of the license/terms accepted by the customer.

Asset Privacy controls who can use Restricted assets; do not market it as DRM or as a guarantee that a buyer cannot copy or redistribute a file. License terms and Roblox's rights/reporting processes are separate considerations.

## 3. Product Listing and Sales Materials

Prepare a listing package that is accurate and useful to a Roblox developer.

Required listing content:

- product title with clear use/category;
- short sales summary;
- detailed description;
- exact number and names of included effects;
- whether the product contains Mesh/Models, controller scripts, demo, and source files (only if verified);
- quick-start workflow and API overview;
- asset dependencies and permissions summary;
- supported customization options;
- compatibility/test conditions and limitations;
- license and support/update terms;
- preview images and a short showcase video when useful and allowed;
- price recommendation with rationale, not an invented market average.

For comparison research, use current Creator Store listings, DevForum sales/commission examples, and relevant Reddit discussions. Record the source, publication date, price currency, included deliverables, license terms, and whether the post is still active. Separate asking prices from confirmed sales. Do not represent a few examples as a market average.

### Preview requirements

Prepare a shot list that proves product value:

1. clean cover image showing the pack identity;
2. one preview per important effect or a well-labeled montage;
3. a view of the Explorer hierarchy/controller if it helps buyers understand usability;
4. a short demo clip showing effects in motion and the intended scale/context;
5. optionally a short integration demonstration, without exposing private customer content.

Do not claim a preview is from Roblox Studio unless it is.
