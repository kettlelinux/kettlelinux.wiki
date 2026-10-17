Where suspend stands on the Portal.

SM8550's TrustZone has no PSCI SYSTEM_SUSPEND, so there is no deep/S3; the target is s2idle
(`mem_sleep_default=s2idle`, systemd `MemorySleepMode=s2idle`) with the wake-source and
cluster-sleep patches in `20-sm8550` (02xx, 10xx). Verified on the Portal: wake sources and
rsinput, Wi-Fi and panel resume. While suspended the Portal draws under 1 W with no game running (6% battery over 8 hours)
and about 2 W with a game suspended.

**Deep sleep (20261016.21-22, Portal and Thor):** s2idle now reaches the chip's lowest state, CX
shutdown with AOSS and DDR in low power, and wakes from it. Mainline's gcc-sm8550 kept the PCIe
controller and PHY power domains in retention, so the controller stayed powered on the PCIe NoC
and the wake hung unless a PCIe bus vote was held; the old suspend floor (`20-sm8550/1049`) held
that vote, and with it CX, AOSS and DDR never collapsed. Kernel `40-kettle/1463` (from Armada)
turns the PCIe domains off, 1049 is gone, and 1464 runtime-suspends the LPASS LPI pinctrl. Tested
on the Portal and Thor: 8/8 RTC-woken sleeps in CX collapse for the whole sleep, Wi-Fi back each
time. The Pocket FIT Elite (SM8750) gets the same from Armada's SM8750 work: 14 mA asleep.

