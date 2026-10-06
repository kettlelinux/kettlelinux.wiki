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
- **Fan control** (FanControl1): 0 keeps the device tree curve whatever the Power plugin says.

**Power plugin** (`kettle-decky-power`): what Steam has no UI for, per game or for all games,
applied while the game runs (the plugin reports the running game to kettle-powerd):
- fan: automatic (the kernel's step_wise curve from the DTS), a custom curve (6 points, linear
  in between, slows down only 3 °C below a point), or a fixed speed; full speed from 90 °C
  either way. Custom settings switch the fan's thermal zones to the `user_space` governor
  (`CONFIG_THERMAL_GOV_USER_SPACE`) and write `pwm1`; handing back restores step_wise and its
  last level. `ExecStopPost=kettle-powerd --restore` does the same if the daemon dies;
- the prime core on/off, 1–4 performance cores online, and a max clock per cluster;
- a live readout (draw, battery, hottest fan zone, fan RPM, clocks, GPU busy, what Steam has
  set);
- Battery, at the top: the charge limit, a charge speed (Fast, Balanced or Slow) and a Custom
  charge current slider.
- Fan while charging asleep (Battery section, off by default): a fan speed kettle-powerd writes to
  pwm-fan's `pwm1_sleep_charging` (kernel 40-kettle/1300), used only while the device charges in
  s2idle; offered where the kernel has the attribute;
- Screen (Portal, and the Thor's top screen): a 120 Hz switch. The rates come from the device's
  `/usr/lib/kettle/refresh-rates`; gamescope holds the chosen rate (`refresh_hz`, gamescope patch
  0023) in games and the Steam UI alike, and off (60 Hz) uses less power. The Thor's bottom
  screen runs at 60 or 30 Hz from Quick Access > Screens.

**Power applet** (`kettle-power-applet`, Desktop Mode): Power (a speedometer) in Plasma's
system tray, in by default, with a readout, the profile, TDP limit and GPU clock Steam has
in Quick Access > Performance, and the Power plugin's fan and CPU core settings. Desktop Mode
has settings of its own, as a game has in Game Mode:
- fan and CPU: the applet makes `desktop` kettle-powerd's active game, so what is set here is
  kept under that key; until something is, Game Mode's all-games settings apply, and **Use
  Game Mode's Settings** goes back to them. When the desktop ends, the Power plugin sets the
  active game again as Game Mode starts;
- profile, TDP limit, GPU clock: device-wide in kettle-powerd, and Steam sets its own again in
  Game Mode, so the applet keeps the desktop's in `~/.config/kettle-powerrc` and sets them
  again when the desktop starts.

It's our own Plasma applet (`package/`, QML) with a small C++ backend (`src/`, QML module
`org.kettle.private.power`) that talks to kettle-powerd over D-Bus; `KETTLE_POWER_BUS=session`
points it at a kettle-powerd on the session bus, as the daemon itself has for testing.

Debugging: `busctl introspect org.kettlelinux.Power1 /org/kettlelinux/Power1`,
`busctl call org.kettlelinux.Power1 /org/kettlelinux/Power1 org.kettlelinux.Power1 GetStatus`,
`steamosctl get-all-properties` (what Steam sees), `journalctl -u kettle-powerd`.

