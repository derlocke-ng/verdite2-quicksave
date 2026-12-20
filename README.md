# Verdite 2 Quick Save

Customized from [Acranon's Quick Save mod](https://github.com/Acranon/verdite2-mods),
under the accompanying MIT license. This is for Verdite 2, the US
King's Field (`SLUS-00158`), not Verdite 3.

## Install

1. Download [Verdite2-QuickSave-F5-F9.zip](https://github.com/derlocke-ng/verdite2-quicksave/releases/latest/download/Verdite2-QuickSave-F5-F9.zip).
2. Remove any older copy of `kf2.quicksave` from `mods` first; do not install
   both the original mod folder and this zip.
3. Copy the mod zip, without extracting it, into the game's `mods` folder:
   - Windows: `%LOCALAPPDATA%\Verdite2\mods\`
   - Linux: `${XDG_DATA_HOME:-~/.local/share}/verdite2/mods/`
   - Portable install: `data/mods/` beside the game.
   - If `VERDITE2_DATA` is set, use its `mods/` subfolder instead.
4. Start the game, press **F1** to show the menu, open **Mods > Manage Mods**,
   and enable **Quick Save**. Open its gear button to configure it.

**F5** saves and **F9** loads. Choose different keys in the mod's settings;
F1 and F11 are reserved by the game. Existing settings from the original mod
are kept, so change them there if they still show F2/F4. Other game or mod
bindings may conflict; in particular, Debug Tools also uses F5 by default.
Disable its hotkeys or choose another quicksave key if you use both.

There are three selectable quick slots. Files `quicksave1.kfq` through
`quicksave3.kfq` and their `.bak` backups are in the data folder, separate
from the regular memory cards. Each save replaces the selected slot; the
settings offer **Restore previous save**. Keep normal memory-card saves too.
The game's automatic reload on death still uses a normal memory-card save.

This uses the game's save format, not a complete emulator save state: loading
re-enters the area, and some temporary world or other mods' state may reset.
The optional region-texture restoration is experimental and off by default.
New saves have an integrity check; old v1/v2 quick saves can be loaded but
have no such check. New v3 saves cannot be loaded by the original v2.1 mod.

Target: Verdite 2 **v0.7.0**. The mod was compiled against the release's
runtime APIs, but gameplay has not been tested because a game disc was not
available. Back up saves before trying it.

## Creating a release

Update the version in `mod.json` and `CodeVersion` in `QuickSave.cs`, then
push a matching tag. For example, for version `2.1-custom.2`:

```sh
git tag v2.1-custom.2
git push origin v2.1-custom.2
```

GitHub Actions packages the mod and creates the release automatically.
