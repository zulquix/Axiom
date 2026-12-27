# Axiom

[Axiom](https://github.com/zulquix/Axiom) is a Roblox UI library based on LinoriaLib. Build tabbed windows with sliders, toggles, dropdowns and controls that appear when their dependencies are met.

## Getting started

[Example.lua](Example.lua) loads [Library.lua](Library.lua), [Theme Manager](addons/ThemeManager.lua) and [Save Manager](addons/SaveManager.lua) from the main branch of this repository. Keep the addons folder alongside Library.lua.

The demo uses an environment with game:HttpGet, loadstring and local file access. It stores themes under Axiom and configurations under Axiom/specific-game. Change specific-game in the example to keep settings separate for each project.

## Credits

Axiom builds on LinoriaLib by violin-suzutsuki and contributors. See the [MIT license](LICENSE).

- Inori: Main developer.
- Wally: Cleaning up verbose code, extending library functionality.
- Stefanuk: Extending library functionality.
- matas3535: Creator of Splix.