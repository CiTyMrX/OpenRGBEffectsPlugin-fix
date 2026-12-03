# Hypnotoad: Custom color mode resets to Rainbow on startup (LanguageChange)

## Summary

When OpenRGB starts with an on-open profile that has **Hypnotoad** set to
**Custom** color mode, the effect falls back to **Rainbow** a few milliseconds
after the profile is loaded. Loading the same profile manually through the SDK
after startup works, so the stored settings are correct.

The same reset happens after saving a profile from the GUI, because saving also
reinstalls the translator.

## Environment

- OpenRGB 1.1 (Windows x64)
- OpenRGB Effects Plugin 1.1 (`f211d08afd3382318e60f829348b25c6e15fb0ae`)
- Qt 6.8.3, MSVC 2022
- Windows 11
- UI language: Spanish (`es_ES`)

## Root cause

With DEBUG logging enabled, the startup order is:

```
[62 ms]   [OpenRGBDialog] Changed Language to Español
[846 ms]  [OpenRGBEffectTab] Changed Language to es_ES
[849 ms]  [ProfileManager] Loading open_profile: Concentration
[853 ms]  [OpenRGBEffectsPlugin] Creating effect: Hypnotoad
[854 ms]  [OpenRGBEffectsPlugin] Creating effect Hypnotoad tab
```

The plugin installs its translator while the plugin tab is being created. Qt
posts `LanguageChange` to the existing widgets; because the main window has no
native handle yet, the event is queued and delivered later, after the profile
has created the effect widgets. The plugin tab forwards the event to its
children, so Hypnotoad receives it after `LoadCustomSettings()` has already
applied the profile.

`Hypnotoad::changeEvent()` calls `SetDynamicStrings()`, which rebuilds
`color_mode`, `animation_direction` and `color_rotation_direction` with
`clear()` + `addItems()`. The combos go back to index 0 and their
`currentIndexChanged` slots overwrite the effect state:

```cpp
void Hypnotoad::SetDynamicStrings()
{
    ...
    ui->color_mode->clear();
    ui->color_mode->addItems({tr("Rainbow"), tr("Custom")});
    ui->color_rotation_direction->clear();
    ...
}
```

So `color_mode` becomes `0` (Rainbow) even though the profile stored `1`
(Custom). `animation_direction` is reset the same way.

The `current_i18n_file` guard in `OpenRGBEffectTab::SetLanguage()` only avoids
repeated installs; the first install at startup still emits the event.

Changing the UI language does not avoid it: OpenRGB falls back to the system
locale (`es_ES`) and the plugin installs its translator anyway. Loading the
profile from the command line also does not help, because the profile is
processed before the queued event is delivered.

## Reproduction

1. Create a profile with Hypnotoad in Custom mode, for example
   `color_mode: 1`, `colors: [16711680]`.
2. Set it as the on-open profile.
3. Start OpenRGB normally.
4. Read the effect state through the SDK (or save a profile and inspect it):
   `color_mode` is `0` instead of `1`; `animation_direction` is also reset.

## Suggested fix

Preserve the combo indexes while rebuilding them and restore them afterwards,
blocking signals so the slots do not overwrite the effect state:

```cpp
int color_mode_index          = ui->color_mode->currentIndex();
int color_rotation_index      = ui->color_rotation_direction->currentIndex();
int animation_direction_index = ui->animation_direction->currentIndex();

QSignalBlocker color_mode_blocker(ui->color_mode);
QSignalBlocker color_rotation_blocker(ui->color_rotation_direction);
QSignalBlocker animation_direction_blocker(ui->animation_direction);

/* clear() + addItems() ... */

ui->color_mode->setCurrentIndex(color_mode_index);
ui->color_rotation_direction->setCurrentIndex(color_rotation_index);
ui->animation_direction->setCurrentIndex(animation_direction_index);
```

A build with this patch has been verified on OpenRGB 1.1: after a normal
startup `color_mode=1`, `animation_direction=1`,
`color_rotation_direction=0`, with the 11 zones of the profile, and it also
survives saving a profile.

Patch and win64 build:
https://github.com/CiTyMrX/OpenRGBEffectsPlugin-fix/releases/tag/v1.1.1-hypnotoad-fix
