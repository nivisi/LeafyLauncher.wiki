## _31.07.2022_

#### Decision

To split the code base into packages:
- `leafy_launcher` — launcher itself;
- `leafy_data` — all the data related stuff;
- `leafy_domain` — domain related things: use cases, services interfaces etc;
- `leafy_localization` — all the translations etc;
- `leafy_resources` — colours, text styles etc.;
- `leafy_ui_kit` — reusable widgets.

#### Why?

- Structures the code base with layers;
- Improves reusability.

#### Decider:

[@nivisi](https://github.com/nivisi)

## _02.05.2022_

#### Decision

To migrate from `Get` to `controllable` + `auto_route` + `get_it`.

#### Why?

- More light weight packages;
- Combination of new packages will allow us to write a lot less boilerplate code;
- To test `controllable` out :)

#### Decider:

[@nivisi](https://github.com/nivisi)
