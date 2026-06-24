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
