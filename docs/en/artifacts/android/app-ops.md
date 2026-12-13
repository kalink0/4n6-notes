---
title: "App Ops"
status: complete
completed: 2026-12-13
authors: [kalink0 (Marco Neumann)]
translation: machine
translation_of: de
topics: [program-execution]
---

# App Ops

## Meaning

App Ops (App Operations) is an Android service that records, for each app, which protected operations it performs, such as access to location, camera, microphone or contacts, and which mode is set for each operation. Android uses this data to check permissions and to show permission usage in the settings. The service writes several files or databases, ranging from individual accesses of the last few days to counters over longer periods. Each operation is identified by a fixed numeric code, e.g. 0 = coarse location, 1 = fine location, 26 = camera, 27 = microphone; full list: <https://android.googlesource.com/platform/frameworks/proto_logging/+/refs/tags/android-17.0.0_r1/stats/enums/app_shared/app_op_enums.proto>

From a digital forensics point of view, the entries show that an app performed an operation at a point in time or within a time window, or was denied it, and which state the app was in at that time, e.g. visible in the foreground or in the background. Many entries come from system processes. Missing entries do not show that no access took place: Discrete records only certain operations, and modes are only stored if they differ from the default.

| Entry type | Shows | Relevant fields |
| --- | --- | --- |
| Modes | Which mode is set for an operation per app or UID (0 = allowed, 1 = ignored, 2 = errored, 3 = default, 4 = foreground only) | `n`, `m` |
| Recent accesses | When an app last performed an operation or was last denied it, per app state; a new access overwrites the previous one | `n`, `t`, `r`, `d`, `pp` |
| Discrete | Individual accesses of an app to selected operations such as location, camera and microphone, with time, duration and state; no denials, identical accesses within one minute only once | `nt`, `nd`, `us`, `f` |
| History | Number of accesses and denials and total duration per app and operation in time windows that become coarser with age; generally goes back to the setup of the device | `beg`, `end`, `na`, `ac`, `rc`, `du` |
| History databases | Replace Discrete and History: number of accesses and denials and total duration per app and operation, per minute (selected operations as in Discrete) or per 15 minutes (all others), with the time of the first access in the time window | `access_time`, `access_count`, `reject_count`, `total_duration` |

## Key facts

1. Availability: all Android devices; History since Android 10, Discrete since Android 12, recent accesses as a separate file since Android 14, modes since Android 15 in the permission store (`access.abx`); history databases since Android 16 depending on feature flags, default in AOSP since Android 16 QPR2
2. Prerequisites: enabled by default; which operations Discrete or the short-interval database records, and for how long, can be changed by Google or the manufacturer via the device configuration
3. Retention: Discrete 7 days by default (Android 12: 24 hours), configurable up to 30 days; History without time limit, most recent time window 15 minutes, each older file with time windows ten times as long; history databases 7 days by default, configurable up to 30 days, above a file size of 50 MB Android deletes the oldest entries; when an app is uninstalled, Android deletes its entries in Discrete, History and the history databases
4. Format and structure: Android binary XML (ABX), history databases SQLite; app state: 100 = persistent, 200 = top (visible in the foreground), 300 = foreground service with location, 400 = foreground service, 500 = foreground, 600 = background, 700 = cached; type of access as a bitmask: 0x1 = self, 0x2/0x4 = as a proxy for another app, 0x8/0x10 = through another app acting as a proxy; for recent accesses and History, both values are stored in one key (state × 2³¹ + bitmask)
5. Timestamps: Unix time in milliseconds (UTC); History as an offset in milliseconds before the last save, absolute time ≈ modification time of `900000.xml` − offset
6. Particularities and pitfalls: in Discrete, an access with a duration appears twice, at the start without a duration and at the end with the same start time and the duration; on devices updated to Android 15 or later, `appops.xml` can remain with the state from before the update; after the switch to the history databases, the content of `history` is deleted
7. Location:  
   Modes (up to Android 14), recent accesses (up to Android 13): **`/data/system/appops.xml`**  
   Modes (from Android 15): **`/data/misc_de/{USER_ID}/apexdata/com.android.permission/access.abx`**  
   Modes (from Android 15, system-wide): **`/data/misc/apexdata/com.android.permission/access.abx`**  
   Recent accesses (from Android 14): **`/data/system/appops_accesses.xml`**  
   Discrete: **`/data/system/appops/discrete/{TIMESTAMP}tl`**  
   History: **`/data/system/appops/history/{INTERVAL}.xml`**  
   History databases: **`/data/system/appops/app_op_history_short_interval.db`**, **`/data/system/appops/app_op_history_long_interval.db`**

## References

2026-08: <https://forensafe.com/blogs/android-privacy-dashboard.html>

2022-01: <https://thebinaryhick.blog/2022/01/22/snooping-on-android-12s-privacy-dashboard/>

## Tools

ALEAPP (Parser: App Ops Permissions, App Ops Permission Modes, App Op Modes (Permission Store), App Ops Recent Accesses, DiscreteNative, App Ops History (history XML), App Ops Access History (Database)) - <https://github.com/abrignoni/ALEAPP>
