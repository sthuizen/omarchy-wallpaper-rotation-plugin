# Wallpaper Rotation for Omarchy

A native Omarchy Quattro bar plugin for previewing, selecting, and automatically rotating the active theme's wallpapers.

![Wallpaper Rotation 1.1.0 displaying all 20 Quattro Sunset wallpapers on a Framework laptop](preview.png)

The screenshot shows [Quattro Sunset](https://github.com/sthuizen/omarchy-quattro-sunset-theme). The gallery follows the active theme.

## What changed in 1.1.1

- **Faster previews.** The panel loads images near the visible rows as you scroll. It keeps the existing grid when the wallpaper list is unchanged.
- **Shuffle remembers manual picks.** If you select a wallpaper in the panel during a shuffle round, the plugin removes that image from the queue and keeps the others in order. The timer starts a full interval from your selection.
- **Less work per wallpaper.** The controller resolves paths in batches and builds the catalogue in one pass. It reads the shuffle queue without starting a separate decoder for every path.

### Performance with 90 wallpapers

On a Framework Laptop 13 (AMD Ryzen 7040 Series) running Omarchy 4.6.3-1, the controller produced the same catalogue and selected the same next wallpaper from a saved [Divine Presence](https://github.com/sthuizen/omarchy-divine-presence-theme) queue.

| Controller operation | 1.1.0 | 1.1.1 |
| --- | ---: | ---: |
| Build the wallpaper catalogue | 446 ms | 16 ms |
| Choose the next shuffled wallpaper and save the queue | 731 ms | 59 ms |

Each figure is the median of seven local runs with the two versions tested in alternating order. The shuffle test restored the same queue before each run and used a stand-in for the desktop command. These timings exclude image rendering and the desktop transition. Results will vary with hardware and collection size.

## Features

- Sequential rotation or a shuffled queue that avoids repeats within a round
- Configurable intervals from 5 minutes to 24 hours
- Clickable previews of the active theme’s wallpapers
- Shell restarts and plugin reloads preserve the existing countdown
- Scheduled runs check whether the plugin is enabled and read the current theme and wallpaper
- No network access, elevated privileges or changes to packaged files during rotation

A user-level systemd timer runs independently of the shell. Sequential rotation uses `omarchy theme bg next`. Shuffle and manual selections use `omarchy theme bg set`.

See the [changelog](CHANGELOG.md) and the [1.1.0 validation report](docs/bare-metal-validation.md) for earlier timer and recovery tests.

## Install

```bash
omarchy plugin add https://github.com/sthuizen/omarchy-wallpaper-rotation-plugin.git --enable --yes
omarchy bar move thenailedone.wallpaper-rotation --section right
```

The default is an hourly sequential rotation. Open the bar widget to change the interval or select shuffle mode. Middle-click the widget to advance immediately.

Settings are owned by this plugin's panel and saved in its dedicated `config.json`.
The manifest does not advertise separate inline bar settings, which would create
a second, unsynchronized source of preferences.

## Timing and lifecycle

The timer uses systemd's monotonic `OnActiveSec` scheduling and rearms after each
service run finishes. A non-blocking `ExecStopPost` restart avoids waiting on a
timer job ordered before that same service. Using a single timing baseline also
prevents a previous scheduled run from shortening a manual wallpaper reset.
Reloading an unchanged plugin does not restart the timer. Changing the interval
or choosing a wallpaper manually starts a fresh interval. Suspend pauses the
countdown, and starting a new user session after a reboot starts a new interval;
missed rotations are not replayed. `AccuracySec=1min` allows systemd to group
wakeups, so the interval is not a second-precise deadline.
See the [systemd timer reference](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
for monotonic scheduling and the calendar-only `Persistent` option.

The scheduled helper checks the plugin's ID in Omarchy's `shell.json`, including
bar placement, shelved entries in `plugins[]`, and `disabledPlugins[]`. Disabled
plugins do not change the wallpaper. If the checkout is removed without cleanup,
the service's path condition skips the missing helper instead of repeatedly
failing to execute it. Use the removal procedure below to remove the timer too.

## Update

```bash
omarchy plugin update thenailedone.wallpaper-rotation
```

The service refreshes its unit files when it loads. An unchanged reload keeps
the current due time; the first update from 1.0.x rewrites the unit and restarts
the interval once.

## Commands

```bash
omarchy-shell thenailedone.wallpaper-rotation status
omarchy-shell -q thenailedone.wallpaper-rotation next
omarchy-shell -q thenailedone.wallpaper-rotation enable
omarchy-shell -q thenailedone.wallpaper-rotation disable
```

## Files created at runtime

```text
~/.config/omarchy/wallpaper-rotation/config.json
~/.config/systemd/user/omarchy-wallpaper-rotation.service
~/.config/systemd/user/omarchy-wallpaper-rotation.timer
~/.local/state/omarchy/wallpaper-rotation/
```

## Remove

Remove the user timer and service before removing the plugin:

```bash
~/.config/omarchy/plugins/thenailedone.wallpaper-rotation/WallpaperRotation.sh uninstall
omarchy plugin remove thenailedone.wallpaper-rotation --yes
```

The configuration and shuffle-state directories are intentionally retained so
reinstalling preserves your preferences. No root access is required.

## Test

```bash
./tests/test-control.sh
omarchy plugin validate .
```

The tests use isolated directories and mocked Omarchy/systemd commands. They
never change the real desktop wallpaper or enable a real timer. They cover manual picks during shuffle, duplicate symlinks and filenames containing spaces, quotes and line breaks. Generated unit
files are checked with `systemd-analyze --user verify`.

## License

MIT
