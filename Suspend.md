Where suspend stands on the Portal.

SM8550's TrustZone has no PSCI SYSTEM_SUSPEND, so there is no deep/S3; the target is s2idle
(`mem_sleep_default=s2idle`, systemd `MemorySleepMode=s2idle`) with the wake-source and
cluster-sleep patches in `20-sm8550` (02xx, 10xx). Verified on the Portal: wake sources and
rsinput, Wi-Fi and panel resume. Battery drain while suspended: 6% over 8 hours with no game running (about 0.75% per hour),
and about 2% per hour with a game running.

