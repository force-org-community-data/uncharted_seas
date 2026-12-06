# Adding a faction

1. **Create the file.** Copy `factions/iron-dwarves.json` to `factions/<faction-id>.json` and replace its units, weapons, equipment and faction rules. Shared Model Assigned Rules (Iron Ram, Lethal Strike…) live in `game.json`; add a new one there if another race may use it. The faction id is a slug (`[a-z0-9]+(-[a-z0-9]+)*`) and must equal the file's `id`.
2. **Point it at the game.** `game` holds the game's `id` and a version range, for example `{ "id": "uncharted-seas", "versions": ">=0.1.0 <1.0.0" }`, matching `game.json`.
3. **Add records.** `units`, `weapons`, `equipment`, `upgrades`, `specialRules`, `groups`. Every record's `id` equals the key it sits under. Roles, unit types, stat templates and resources must be declared in `game.json` first; factions only refer to them.
4. **Check references.** A unit's `role` (always `model`), `type` (its Size Class), `profiles[].template`, and the weapons and equipment it names must all exist. The validator reports dangling references.
5. **List the file.** Add its path to `factions` in `forceorg.json`. A file that isn't listed isn't loaded.
6. **Validate.** `npm run validate`.

## Sub-factions

A sub-faction modifies one faction (an order, regiment, sponsor). Put it in `sub-factions/<id>.json` with a `parent` naming the faction, and list it under `subFactions` in the manifest. Records that collide with the parent's replace it only when listed in `overrides`. Details: [authoring guide §6](https://github.com/Force-Organization-Army-Builder/fo_data_validator/blob/v2.16.0/docs/data_authoring_guide.md).

## Ids never change

Saved army lists refer to ids. Once merged, don't rename them; add new records instead.

## Beyond the basics

The authoring guide covers more than the placeholder shows. Look in [section 5 of the guide](https://github.com/Force-Organization-Army-Builder/fo_data_validator/blob/v2.16.0/docs/data_authoring_guide.md) for:

- composition blocks (how many models of each profile a unit has and how it grows)
- how upgrade picks are controlled (`perModel` caps, `multiSelect`, `min`/`max`) and `swapFrom`
- slots filled from another faction
- several sub-factions per faction (sub-faction groups)

Newer features need a validator version that supports them (this repo pins one in `package.json`) and a Force Org app that supports them too. The validator's [CHANGELOG](https://github.com/Force-Organization-Army-Builder/fo_data_validator/blob/v2.16.0/CHANGELOG.md) lists which version added each feature.

## Further reading

- [Data authoring guide](https://github.com/Force-Organization-Army-Builder/fo_data_validator/blob/v2.16.0/docs/data_authoring_guide.md)
- [Data schema spec](https://github.com/Force-Organization-Army-Builder/fo_data_validator/blob/v2.16.0/docs/specs/data_schema_spec_2026-10-17.md)
- [Expression language spec](https://github.com/Force-Organization-Army-Builder/fo_data_validator/blob/v2.16.0/docs/specs/expression_language_spec_2026-10-17.md)
