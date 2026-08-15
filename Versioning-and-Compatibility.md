# Versioning & Compatibility

## Current

| | |
|---|---|
| Accelerator version | **0.6.0** |
| Model version | 2.0.0 |
| Package spec | 2.0.0 |
| Platform compatibility | Fuuz 2026.8.0+ |
| Source dictionary | Plex developer portal, 2026-08-05 |

## What the versions mean

**Accelerator version** (`0.6.0`) is the published package. **Model version** (`2.0.0`) is stamped on every data model version in the tenant — it is what tells you which generation of the schema a tenant is actually running, and it is what the deploy tooling compares against.

They move independently: a documentation-only release bumps the accelerator and not the models.

## Upgrade behaviour

Models are upgraded by deploying a **new model version**, not by editing the live one. Existing rows are preserved; the migration expression is the identity mapping.

Two platform behaviours are worth knowing before you upgrade:

- **A model's own description is set at creation and is not carried by a version.** Field descriptions travel with each version; the header description does not. Tooling must push it explicitly or a model's description freezes at whatever the first install said.
- **A reverse collection is silently dropped if its child model is not deployed when the parent deploys.** The definition claims the field, the schema does not have it, and nothing errors. Verifying an upgrade means introspecting the live schema, not reading the deploy log.

## Breaking changes in 0.6.0

**0.6.0 removed 106 relations.** They pointed a `*Code` or `*No` column at a model keyed on its `id` — a reference that can never match. Because references are enforced, those were not dud edges; they were **rejected writes**. Any row carrying a `supplierCode` would have been refused.

The same change **restored 8 real relations** that had been suppressed by a name collision with those bad ones.

| | 0.5.0 | 0.6.0 |
|---|---|---|
| Forward relations | 507 | 465 |
| Reverse collections | 325 | 283 |
| `*Id` foreign keys typed String | 8 | 0 |

**If you installed 0.5.0 or earlier, upgrade.** The relation count going down is the correction — what was removed could not have worked.

## Compatibility with a changed Plex API

The models are generated from Plex's published dictionary. When Plex adds or changes endpoints, regenerate rather than hand-patch. The `sourceVersion` column on every row records which dictionary stamp produced the model that wrote it, so a vendor schema change shows up in the data before it shows up as a bug.
