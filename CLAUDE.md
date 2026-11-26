# jeanz

jeanz holds what every project needs. One project's facts never go in it.

- pstack is the only reference for how a skill is shaped. `tools/upstream.txt` lists the paths that came from it.
- When an app does not fit a jeanz skill, fix it in that app's generated skill or in the app. Change jeanz only for a flaw any app would hit, and add a fixture case that fails without the change.
- When the user corrects you, turn the correction into a check and add a row to [rule-table.md](rule-table.md), which pairs each rule with what enforces it. Prose is for judgment calls only.
- [The design](docs/design.md) explains the layers, the two tiers, what an app supplies, and what is deliberately not built.
