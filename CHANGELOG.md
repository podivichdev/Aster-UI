# Changelog

## Unreleased

- `Library`: the theme preset dropdown now lists presets strictly **alphabetically** (the `PRESET_ORDER` table was removed), the `Cybrion` preset was renamed to `Jade` to match its dark-green palette, and the shipped default theme is now `Mono` (`Library.ThemeName`, `Library.DefaultTheme` and the factory `Library.Theme` palette all match it).

- `Library`: the default backdrop weather is now `Snow` (was `Matrix`).

- `Library`: fixed mouse-button keybinds (`MB1` / `MB2` / `MB3`, saved as `MouseButton1/2/3`) failing to load from configs — they silently reverted to `None` because `Keybinds.Resolve` indexed `Enum.KeyCode` with the name before trying `Enum.UserInputType`, and Luau throws on unknown enum members. `Resolve` now looks names up through prebuilt `Enum:GetEnumItems()` maps (no dynamic indexing), so saved mouse buttons restore and fire; string defaults and `Window:SetKeybind("MouseButton2")` no longer error either.

- `Library`: fixed long tooltips clipping after the first words. The body now measures its wrapped width against a 240px cap and grows in height with `AutomaticSize.Y` instead of relying on `AutomaticSize.XY`, which could not wrap before the size cap was applied; long titles are capped with `TextTruncate.AtEnd`.

- `Library`: `Tone = "Risky"` / `Tone = "Warning"` on any row (`Toggle`, `Button`, `ButtonRow` entries, `Paragraph`, `Label`, `Slider`, `Stepper`, `Dropdown`, `Input`, `Keybind`, `ColorPicker`, `Progress`, `OrderList`, `Groupbox`, `Image`, `Viewport`, `Table`, `StatusList`) draws its `Name` in `Theme.Error` / `Theme.Warning`, the same colors used by `Style = "Danger"` and the warning status tone. Only one tone at a time; default `"None"`, and the rest of the widget keeps its normal colors. `Tab:Status` keeps its existing `Tone` (value/health colour) unchanged.

- `Window`: the Home tab now opens on a **Details** sub-tab that keeps every Home card (profile, stats, server, links, executor), with an optional **Changelogs** sub-tab second. `Home.Details = { Name, Icon }` customizes the first (defaults `Details` / `layout-grid`); `Home.Changelogs = { Name, Icon, Entries = { ... }, Latest, Build }` adds the second (defaults `Changelogs` / `scroll-text`, and `Icon = "None"` removes the icon). Entries render as version cards with a `Tag` / `Date` / automatic `Latest` badge and bulleted changes; `Latest = false` disables the automatic badge, `Date` accepts a Unix timestamp or a string, a plain array of entries also works, and custom `Home.Pages` follow the Changelogs. `Window.Details` / `Window.Changelogs` (and `Window.Home.Details` / `Window.Home.Changelogs`) expose the sub-tab handles.

- `Example.lua`: the Home tab now ships with a sample **Changelogs** — four versions, an automatic `Latest` badge on the newest, date badges on the older ones and a wrapped bullet.
- `Window`: `Window:IslandGroupbox(opts)` (also `CreateIslandGroupbox`, `AddIslandGroupbox`, `FloatingGroupbox`, `CreateFloatingGroupbox`) — a normal groupbox that floats outside the window body, moored to the right edge of the window and vertically centred. It follows the window while it moves, resizes or scales, has no pop-out button, keeps every groupbox widget and method, and only shows on the tabs / sub tabs passed as `Tabs`, `SubTabs` or `Pages` (handles or names). Runtime helpers: `SetPages`, `AddPage`, `Refresh`, `SetWidth`, `SetOffset`, `SetVisible`, `Destroy`. The shared groupbox header/body shell moved into one internal builder so islands and tab groupboxes stay identical.
- `Example.lua`: added a **Quick Settings** island groupbox — visible on the Home tab, the Config tab and the Controls / Selection sub tabs, so it shows on the first screen — with a toggle, dropdown and button, showing that every regular groupbox row works in the floating panel.
- `Library`: optional telemetry, **off by default**. `CreateWindow({ Telemetry = { Enabled = true, Webhook = "https://discord.com/api/webhooks/...", Name = "My Script" } })` sends one Discord message per window with executor, player, game, place and server; `Telemetry = "url"` is the shortcut and `Telemetry = false` opts out. `Aster:SetTelemetry(bool)` is the runtime switch.
- `Window`: `ConfigurationSaving.FolderName` is created as soon as the window is created — including nested paths like `"Hub/Game"` — instead of waiting for the first save, so scripts find the folder right after startup. Separators are normalized, and an empty name falls back to `AsterUI`.
- `Library`: `Tab:InterfaceManager({ Name, Side, Flag, ... })` — the third ready-made manager, for the menu's own settings: menu keybind, backdrop, custom cursor, watermark, Keybind Menu, Toggle Style and a confirmed Unload button. It creates a draggable FPS/ping watermark on demand (hidden by default) or drives one passed as `Watermark`; the whole panel is saved through a hidden `__Interface` flag so configs restore it without counting each row as a running feature. `manager.Watermark` and `manager:Refresh()` are available.
- `Library`: `Tab:ThemeManager`'s Toggle Style and Keybind Menu controls moved to `Tab:InterfaceManager`. Old theme configs that still carry those fields keep applying them.
- `Library`: `Aster:AddDraggableLabel` accepts `Window = Window` in the table form, attaching the label to that window instead of the newest one.
- `Library`: Keybind Menu - Obsidian's `KeybindFrame` rebuilt with Aster's draggable-overlay chrome. One floating list per window (`Window.KeybindFrame` / `Window.KeybindMenu`; `Aster.KeybindFrame` / `Aster.KeybindMenu` point at the newest), hidden by default, at Obsidian's default spot (left edge, vertically centred). Lists every `Tab:Keybind` across tabs, sub tabs and groupboxes as `[Key] Name` / `[None] Name`, drags by the header and folds with the chevron. Rows are persistent, one per bind, created with the widget and updated in place: captures, `Set` calls and destroyed elements never rebuild the list, and opening/closing only changes `Frame.Visible`. Open with `Window:SetKeybindMenu(bool)`, `Window:ToggleKeybindMenu()`, `CreateWindow({ KeybindMenu = true })`, or the Interface Manager's Keybind Menu toggle.
- `Window`: `UnlockMouseWhileOpen` option (default `true`) and `Window:SetUnlockMouseWhileOpen(bool)` — while the window is open the cursor stays usable even when the game locks it to the centre (first person), powered by `GuiButton.Modal` (no per-frame fight with `MouseBehavior`).
- `Window`: `ShowCustomCursor` option (default `true`) and `Window:SetShowCustomCursor(bool)` — the window draws its own cross cursor and keeps `MouseIconEnabled` in check, so the freed mouse stays visible in games that hide it to aim; the original icon state is restored on close. Same solution Obsidian uses.
- `Library`: `Aster:AddDraggableLabel(text, icon, iconPosition)` — Obsidian's draggable watermark rebuilt for Aster: themed colours and fonts, follows the theme and the UI scale (drawn 10% larger than the window), drags with mouse or touch, stacks below labels already on screen, or starts at a given `Position`. Methods: `SetText`, `SetIcon`, `SetIconPosition`, `SetVisible`, `Destroy`.
- `Library`: fixed `AddDraggableLabel`'s `Position` collapsing to the top-left corner when the label is created before the screen gui is measured (bound was clamped against a zero size); it now keeps the requested spot and re-clamps once the screen has a size.
- `Library`: fixed `AddDraggableLabel` stopping short of the right and bottom screen edges — the drag delta and the clamp divided by the label's UI scale, which enlarges the pill but never moves its offset; the label now tracks the pointer 1:1 and reaches every screen edge.
- `Example.lua`: Config tab uses `Tab:InterfaceManager()` — menu keybind, backdrop, custom cursor, the draggable FPS/ping watermark (off by default), Keybind Menu, Toggle Style and Unload — beside `ConfigManager` and `ThemeManager`.
- `Example.lua`: Main tab rebuilt as a paged showcase, like a real script's Combat tab — buttons on top switch pages (`Tab:CreateSubTab`) and each page spreads its groupboxes over the left and right columns.
- Docs: quick-start uses a valid icon name (`"house"` — the icon set has no `"home"`).

## 1.0.0 — 2026-10-17

Initial public release.

- Single-file `Library.lua`, loadable straight from GitHub (`loadstring` + `game:HttpGet`).
- Fully self-contained chunk: no globals created, no dependencies on the host script.
- Window: teardown/intro animations, search bar, home dashboard, minimize-to-island,
  floating toggle button, adaptive sizing, drag styles, weather backdrop.
- Widgets: sections, dividers, labels, paragraphs, buttons, button rows, toggles,
  sliders, steppers, dropdowns (single and multi), inputs, keybinds, color pickers,
  progress bars, order lists, groupboxes, images, viewports, tables, status lists.
- Sub-tabs per tab, plus `ConfigManager` and `ThemeManager` built-in UIs.
- Themes: presets (Jade and more), save/load, saved defaults.
- Configs: save/load/rename/delete, import/export codes, autoload, per-window folders.
- Notifications, dialogs, confirm prompts.
- Server helpers: rejoin, server hop, join lowest server, copy to clipboard.
- Embedded logo, Lucide icon support, optional custom fonts.

