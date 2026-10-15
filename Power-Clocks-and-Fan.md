How Kettle controls power, CPU and GPU clocks and the fan, from Steam's Performance panel or from the desktop.

`kettle-powerd` (`packages/kettle-power`, root, system bus `org.kettlelinux.Power1`) is the
only thing that writes CPU caps (`scaling_max_freq`, CPU hotplug), GPU caps (devfreq
`min_freq`/`max_freq`), the fan and the charge limit. Every source of a cap goes through it and
the lowest wins, so nothing fights over the same sysfs file. Device description:
`odin2portal.toml` (frequency tables as read on the Portal; the prime core's 3187.2 MHz only
with CPU boost on). State is kept in `/var/lib/kettle-power/state.json`.

**Steam's own controls** (Quick Access > Performance, per-game profiles included). steamos-manager
relays these to kettle-powerd via `remotes.d/kettle-power.toml`. It has no backend of its own
for them on this hardware, and the device config
`devices/ayn-odin2portal.toml` deliberately leaves them out: a local backend would win over
the remote one and write the same files. It matches on DMI when U-Boot's EFI provides SMBIOS
(`ayn` / `AYN Odin 2`: steamos-manager then ignores `dt.compatible`), else on the device tree.
- **TDP limit** (TdpLimit1, 4–18 W): there is no SoC power limit on Snapdragon, so this is a
  budget for the *whole device's* draw, screen included: battery V×I, or on the charger its
  input × 0.9 minus what goes into the battery (`current_now` updates about every 0.5 s;
  `power_now` is stale). Each second it lowers or raises caps one step, choosing the busier
  unit: the GPU through its OPPs (GPU busy from debugfs `perf_now`, patch 1110) or the CPU
  down a 16-step ladder (every cluster at the same share of its top clock, down to 30%). 18 W
  means no limit. Steam drops it to 5 W for downloads during sleep (`download_mode_limit`).
- **Performance profile** (PerformanceProfile1): Performance (no caps), Balanced, Powersave,
  as per-cluster CPU caps plus a GPU cap.
- **GPU clock** (GpuPerformanceLevel1): auto, or fixed (min = max) at 220–680 MHz.
- **Battery charge limit** (BatteryChargeLimit1): kettle-powerd holds the limit itself, through
  each device's `remotes.d/kettle-power-charge.toml`. At the limit the charger powers the system
  and the battery sits idle, and charging resumes 5% below. The Portal's and Thor's charger
  firmware never answers qcom_battmgr's charge-limit request, but takes a fast-charge current
  (kernel patch 40-kettle/1190, `constant_charge_current`): 0 at the limit. The RP5's PM8150B
  gets `charge_behaviour` (inhibit-charge at the limit) and `constant_charge_current` from
  patch 21-sm8250/0115. Stopping kettle-powerd puts charging back at the device's own current.
- **Fan control** (FanControl1): 0 keeps the device tree curve whatever Game Settings says.

**Game Settings' Perf tab and Device Settings** (`kettle-decky-game-settings`,
`kettle-decky-device-settings`, which replaced the Power plugin): what Steam has no UI
for. Per game or for all games (**All games** in Game Settings' picker), applied while the game
runs (Device Settings reports the running game to kettle-powerd): the fan, the CPU and Auto TDP,
and a game's own refresh rate. In Device Settings' Power tab: the battery and the all-games refresh
rate; its Diagnostics window has the readout.
- fan: automatic (the kernel's step_wise curve from the DTS), a custom curve (6 points, linear
  in between, slows down only 3 °C below a point), or a fixed speed; full speed from 90 °C
  either way. Custom settings switch the fan's thermal zones to the `user_space` governor
  (`CONFIG_THERMAL_GOV_USER_SPACE`) and write `pwm1`; handing back restores step_wise and its
  last level. `ExecStopPost=kettle-powerd --restore` does the same if the daemon dies;
- the prime core on/off, 1–4 performance cores online, and a max clock per cluster;
- a live readout (draw, battery, hottest fan zone, fan RPM, clocks, GPU busy, what Steam has
  set), in Device Settings' Diagnostics window;
- Battery (Device Settings' Power tab): the charge limit, a charge speed (Fast, Balanced or Slow) and a Custom
  charge current slider.
- Fan while charging asleep (Battery section, off by default): a fan speed kettle-powerd writes to
  pwm-fan's `pwm1_sleep_charging` (kernel 40-kettle/1300), used only while the device charges in
  s2idle; offered where the kernel has the attribute;
- Refresh rate (Portal, and the Thor's top screen), from the device's
  `/usr/lib/kettle/refresh-rates`: the Portal has 50, 60, 120, 145 and 165 Hz (its 100 Hz mode ran at 50 Hz and was dropped) (kernel
  40-kettle/1330 and 1340), the Thor 60 and 120. A picked rate is held in games and the Steam UI
  alike (`refresh_hz`, gamescope 0023). **Auto** holds none: each stop of Steam's frame limit
  slider runs at the rate Steam labels it with (gamescope 0024 `auto_refresh_max_hz` caps it at
  120 Hz with no limit or in the Steam UI). 120 Hz is the default. Game Settings' Perf tab can give
  a game its own rate, or Auto, held while it runs (`refresh-rates.json` in `kettle-power`'s settings folder).
  The Thor's bottom screen runs at 60 or 30 Hz from Device Settings' Screens tab;
- Auto TDP (per game, on by default since 2026-10-15; off per game or for all games in Game Settings > Perf): kettle-powerd lowers the CPU budget ladder and GPU caps
  while the game holds Steam's frame rate limit (or the refresh rate without one), reading the
  frame rate from mangoapp, and raises a cap as soon as the game falls short (2 s under 95% of the
  target) on a unit at its limit. A step that made the game fall short is kept off for 60 s,
  doubling up to 4 min. Steam's TDP limit still applies on top. Skyrim at 60 fps on a Portal:
  5.2 W, against 6.4-7.0 W on Balanced.

**Power applet** (`kettle-power-applet`, Desktop Mode): Power (a speedometer) in Plasma's
system tray, in by default, with a readout, the profile, TDP limit and GPU clock Steam has
in Quick Access > Performance, and Game Settings' fan and CPU core settings. Desktop Mode
has settings of its own, as a game has in Game Mode:
- fan and CPU: the applet makes `desktop` kettle-powerd's active game, so what is set here is
  kept under that key; until something is, Game Mode's all-games settings apply, and **Use
  Game Mode's Settings** goes back to them. When the desktop ends, Device Settings sets the
  active game again as Game Mode starts;
- profile, TDP limit, GPU clock: device-wide in kettle-powerd, and Steam sets its own again in
  Game Mode, so the applet keeps the desktop's in `~/.config/kettle-powerrc` and sets them
  again when the desktop starts.

It's our own Plasma applet (`package/`, QML) with a small C++ backend (`src/`, QML module
`org.kettle.private.power`) that talks to kettle-powerd over D-Bus; `KETTLE_POWER_BUS=session`
points it at a kettle-powerd on the session bus, as the daemon itself has for testing.

steamos-manager 26.4.1 deadlocks when a remote interface's service restarts, so kettle-powerd's
`ExecStartPost` restarts each logged-in user's steamos-manager; Steam follows the new one.

Debugging: `busctl introspect org.kettlelinux.Power1 /org/kettlelinux/Power1`,
`busctl call org.kettlelinux.Power1 /org/kettlelinux/Power1 org.kettlelinux.Power1 GetStatus`,
`steamosctl get-all-properties` (what Steam sees), `journalctl -u kettle-powerd`.

**GPU priority in games** (`packages/kettle-gpu-priority`): `VK_LAYER_KETTLE_game_priority` gives a
game's Vulkan queues LOW global priority (ring 3 of the A740's four preemptible rings), so Steam's
UI, Xwayland and mangoapp preempt it and gamescope keeps ring 0. It's on through
`KETTLE_GAME_LOWPRIO=1`, which `steam.service` adds to `gfx.txt`, the games' environment only.
Over Skyrim (Portal, 60 Hz, 60 fps limit) Quick Access went from 16-49 fps (p95 33-49 ms) to a
steady 60 (p95 17 ms). Raising the UI instead (`TU_DEBUG=hiprio`) froze the menus, so it isn't used.

