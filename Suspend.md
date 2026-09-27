Where suspend stands on the Portal.

SM8550's TrustZone has no PSCI SYSTEM_SUSPEND, so there is no deep/S3; the target is s2idle
(`mem_sleep_default=s2idle`, systemd `MemorySleepMode=s2idle`) with the wake-source and
cluster-sleep patches in `20-sm8550` (02xx, 10xx). Verified on the Portal: wake sources and
rsinput, Wi-Fi and panel resume. Battery drain while suspended is under 1% per hour with no
game running and about 2% per hour with a game running.

