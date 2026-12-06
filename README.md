# Uncharted Seas data for Force Org

Community-maintained rules data for **Uncharted Seas**, the fantasy naval wargame, in the format read by the Force Org list builder. This repository is one data source: `forceorg.json` at the root lists the game and the faction files it provides.

Unofficial. Uncharted Seas is © Spartan Games; this project is not affiliated with or endorsed by them. See [NOTICE](NOTICE).

> **Made from the template?** Work through [docs/after-creating-from-the-template.md](docs/after-creating-from-the-template.md) first, then delete it and this note.

## What's here

- `game.json`: the Fleet Composition rules (rulebook pp.46–47): size classes, Standard/Variant/Special models, Squadrons, ships of the line, and the Game Type choice (Open, Standard, Campaign). Model Assigned Rules shared between races are game records.
- `factions/iron-dwarves.json`: the Iron Dwarves fleet from their stat cards.
- `factions/ralgard.json`: the Ralgard fleet from their stat cards (2013).
- `factions/dragon-lords.json`: the Dragon Lords fleet from their stat cards (2013).
- `factions/bone-griffons.json`: the Bone Griffons fleet from their stat cards (2013).
- `factions/imperial-humans.json`: the Imperial Humans fleet from their stat cards (2013).
- `factions/shroud-mages.json`: the Shroud Mages fleet from their stat cards (2013).
- `factions/thaniras-elves.json`: the Thaniras Elves fleet from their stat cards (2013).

How the rules are modelled:

- The list holds one Fleet. Each Squadron is a group linked to it; every model is one unit, so Squadron sizes are counted in models.
- A Squadron type exists per Size Class and Function set, so a Mixed Squadron can only hold models that may mix. Squadron types for Special models (for example "Medium Squadron (Special 3)") hold at least one Special model of that tier; the rarity limits count those Squadrons.
- Each model carries its minimum and maximum Squadron Size as sub-types. List rules flag a Squadron that breaks the highest minimum or lowest maximum of its models. Nogdra Dragon Tokens bought on their own form a Tiny Flying Creature Squadron of exactly 3 or 6 Tokens, at 10 pts each.
- Models bought together are one unit with several profiles: a Ralgard Jarak War Balloon comes with its two Kantos Tugs, a Dragon Lords Eyrie Dragon Carrier with its 6 Nogdra Dragon Tokens, a Thaniras Elves Raven Destroyer holds the Frigate hull and Assault Ship it splits into, and a Tervak'Nar Flagship may add one attached Jorarl Light Balloon for +40 pts. The attached Balloon's points count with the Flagship's for the 50% limits.
- Special Attachments (the Dragon Lords Invoker, the Imperial Humans Elemental Class Sloop and Albatross ships) take an optional slot in any Squadron. There they are left out of Squadron size checks, their own Squadron Sizes don't apply, and they count towards their tier's rarity limit as one Squadron, except when they join a Squadron of their own tier, which counts once. An Attachment with a Squadron Size of its own (the Albatross ships) may also form its own Squadron, of its tier's Squadron type. A Special model with no tier (the Dragon Lords Arcane Class Cruiser, the Bone Griffons Banshee Class Cruiser and Plague Class Battleship) can join any Squadron of its class and has no rarity limit.
- The Types on each stat card (Creature, Diving, Flying, Non-Living) are sub-types. Creature, Diving and Flying are Functions, so they decide which Squadrons a model can share; Non-Living doesn't.
- A model whose rules bar it from Mixed Squadrons (the Thaniras Elves Thunderbird Storm Ship, with its Lightning Generator) carries a No Mixed Squadrons sub-type; a list rule flags a Squadron where it sits with models that lack it.
- Rules that apply only to a Standard Game (rarity, ships of the line, Variant ratio, minimum Squadrons, 50% caps) check the Game Type and are off in Open and Campaign games.
- Not modelled yet: Crew Upgrades (rulebook p.39), Special Attachments beyond the ones above, and anything decided at deployment or in play (Admiral, dice, combat rules, which stay as rule text).
- Rule text is each rule restated in full in our own wording, keeping every condition, number and exception (sources: rulebook pp.16 and 42–45, the race stat cards). Notes about how the data models a rule sit in the rule's `description`, apart from its text.

## Use this data in Force Org

In the app, open Sources in settings and add this repository's address:

```
github.com/force-org-community-data/uncharted_seas
github.com/force-org-community-data/uncharted_seas@<tag-or-branch>
```

Pin a tag (`@v1.0.0`) to stay on a fixed release, or leave the ref off to follow the default branch. Nothing is added to the app by default; every player adds the sources they want.

## Contribute

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [docs/getting-started.md](docs/getting-started.md).
2. Edit or add files, run `npm run validate` until it reports `0 errors`.
3. Open a pull request. CI runs the same check and a failing pull request cannot be merged.

## Docs

- [Getting started](docs/getting-started.md)
- [Adding a faction](docs/adding-a-faction.md)
- [Editor setup](docs/editor-setup.md)
- [Using this repo with the app](docs/using-with-the-app.md)
- [Review checklist](docs/review-checklist.md)
- Validator: [data authoring guide](https://github.com/Force-Organization-Army-Builder/fo_data_validator/blob/v2.16.0/docs/data_authoring_guide.md), [data schema spec](https://github.com/Force-Organization-Army-Builder/fo_data_validator/blob/v2.16.0/docs/specs/data_schema_spec_2026-10-17.md), [expression language spec](https://github.com/Force-Organization-Army-Builder/fo_data_validator/blob/v2.16.0/docs/specs/expression_language_spec_2026-10-17.md)

## Shape of the repo

One source per repository. A repo holds one game, or a few closely associated games that share factions. Unrelated games belong in their own repos so each has its own release cadence, and one broken game cannot stop another from loading.

```
forceorg.json     manifest: lists the games and files provided
game.json         the game's vocabulary and shared records
factions/         one file per faction
sub-factions/     one file per sub-faction (optional)
```

Files not listed in `forceorg.json` are not loaded.

Extensions (`extends`: a source that adds to another source's game) validate with the CLI but are not loaded by the app yet.
