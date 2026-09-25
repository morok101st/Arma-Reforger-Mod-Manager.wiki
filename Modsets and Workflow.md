# Modsets and Workflow

## Basic principle

ARMM does not manage mods globally. It manages them per modset.

A modset can be:

- private
- `shared`

## Ownership and sharing

- a private modset is visible and editable only to its owner
- a `shared` modset can also be seen and edited by other users

## Typical workflow

### Production modset

- stable modset
- conservative version handling
- usually the main target for Discord alerts

### Test or working modset

- used to try newer versions
- allows changes without affecting the production modset

## Duplication

Modsets can be duplicated.

Rules:

- name receives suffix ` (copy)`
- copy is created as **not shared**
- existing Discord webhooks do **not** automatically include the new copy in their modset selection

## Deletion

- non-empty modsets may be deleted
- the last remaining modset is protected

## Export

A modset can be exported as JSON.

Only mods with a defined installed version are included in the export.

The dashboard shows a collapsible export-order editor for the active modset. It is collapsed by default to keep the overview compact.

The preview includes:

- order value
- mod name
- mod ID
- installed version

## Export load order

Arma Reforger uses the order of entries in the exported `mods` array as the server load order.

ARMM stores a numeric export load order per tracked mod in each modset:

- default value is `500`
- lower values load earlier
- higher values load later
- duplicate values are allowed
- duplicate values fall back to mod name and mod ID for stable ordering

Example:

```text
100  Framework
500  Regular content mod
510  Override or "load last" mod
```

The normal mod list sorting is for browsing. The exported JSON always uses the stored export load order.

The dashboard export-order editor uses the same ordering as the generated JSON, so it can be used to adjust and check the effective server load order before exporting.
