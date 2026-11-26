# ccNC K5 — HMG-API port roadmap

## Scope
Fork of JacobPantuso/ccnc-gen5w (MIT; preserve notices). Target initially 2022 Kia K5 EX, US Gen5W_M DL322 US 260507, Android 4.4/API 19; HMG-API v1.1.0-rc.10 and Nemesis 1.17.x coexistence baseline, not a verified compatibility claim. Keep main as upstream reference. No generic Hyundai/EV port, no direct stock APK/ODEX replacement, no disabling driving restrictions or safety-critical overlays. Test parked. Fail open to stock on unsupported firmware or unavailable services.

## Evidence and migration
Upstream README and BUILDING.md identify LivePatch 1.17.1+, separate API 19 apps and missing proprietary artwork/fonts/release key. livepatch/gen5w/template/NEMESIS.data.in specifies four optional patches:
- automotive-service.odex: MicomVolumePanel.onShowVolumeChanged* and ModeManagerService.handleAvOff AV-off notification. Replace with narrowly scoped presentation hooks only when replacement is healthy; preserve emergency/call/reverse/system warnings.
- RightScreenHome.odex: canShowSSOsd variants, WithoutVR, WithDispOff and binder stub. Compare with existing K5 blocker before adding anything; do not assume all upstream suppression is necessary.
- HKMC_Climate.odex: explicit climate and seat launcher intents become ccNC actions. Resolve K5 signatures from firmware; only redirect on verified launch and supported state.
- WelcomeGoodbye.apk: startup video. Optional last-stage runtime playback/resource substitution; leave stock if unsupported.
Do not populate /data/hmgapi/stock with fabricated originals or bypass HMG-API integrity checks. Remove dependency on ccNC LivePatch package, not necessarily Nemesis itself. Legacy package migration must detect installed ccNC and avoid conflicting default home or signatures.

## Reuse and ownership
- [Split Screen Blocker](https://github.com/Nyx-Asteria/hmgapi-gen5w-split-screen-blocker/blob/main/gen5w-split-screen-blocker/src/com/deflight/splitscreenblocker/hooks/Entry.java): K5 RightScreenHome MD5 bd97b438aeb3d9c77510b5e2da4234f7; com.mobis.splitscreen.right.k.r, f(ZZ), ij(), canShowSSOsd(ZZZ), Fw FrameLayout. Validate signatures; delegate/coordinate rather than duplicate. Retire upstream SplitScreenHider's ~1000 activity service calls if equivalent.
- [Icon Packs](https://github.com/Nyx-Asteria/HMGAPI-Icon-Packs/blob/main/hmgapi-icon-packs/src/hmgapi/iconpacks/IconPacks.java): launcher.menu_entry.new, framework.resources.get_drawable, launcher.menu_list.load; Kia assets and resource mapping. Native ccNC cards need their own discovery and icon mapping, not necessarily these hooks.
- [Performance Pages](https://github.com/Nyx-Asteria/Kia-Performance-App/blob/main/hmgapi-performance-pages/mod.json): apps and provides.launcher manifest example; use package discovery for optional integration.
- [CPUL K5](https://github.com/Nyx-Asteria/carplay-ultra-lite-gen5w/tree/k5-compatibility/source/mod/src/ioniq6/cpclimate): K5Vehicle, CarClimate, ClimateMap, CarAudio, K5Radio, SxmCatalogBridge, SxmLiveMetadata, CarPlayMedia, UiSync, SessionLogging, SessionUsbExport. Review RC9 evidence docs and commits before adapting. Experimental features are not verified. Avoid copying projection-specific code into ccNC.
- [Comfort](https://github.com/Nyx-Asteria/hmgapi-comfort): CabinPushBridge, ComfortEngine, OccupantSignalProbe, ThresholdProvider. Keep automation ownership independent; ccNC reads actual state and avoids competing writes.
- [WCP](https://github.com/Nyx-Asteria/hmgapi-wireless-cp-aa), [STBT](https://github.com/Nyx-Asteria/Standalone_TBT), [PPS](https://github.com/Nyx-Asteria/Phone-Projection-Scaling): preserve projection session, audio, TBT and scaling ownership; no changes to identity, subscription or cluster policy merely to theme Home.
- [IconDump](https://github.com/Nyx-Asteria/HMG-IconDump): collect incremental missing firmware evidence only.
- [HMG-API](https://github.com/Open-HMG/HMG-API): pin exact RC10 SDK, inspect ModApps, ModRuntime, hookpoint maps, ModContext, Hooks, Input and app lifecycle. Prefer named hookpoints; otherwise exact firmware hash + signature validation. Confirm RC10 API contracts rather than assuming main matches tag.

## Architecture
Keep upstream ccnc-common and app sources; add hmgapi-ccnc-k5 packaging, K5 capability profile, service adapters, hook entry, UI ownership and diagnostics. Proposed layout (subject to SDK validation): hmgapi-ccnc-k5/mod.json, settings.json, src/, app/, icons/; profiles/dl322-us-260507.json; tests/; docs/. Native APKs own UI; runtime hooks own narrow integration. Use stock services as authoritative state; bounded retries, no guessed writes, no stale state treated as valid. Each hook individually configurable, validated and logged; stock fallback when disabled. Explicit presentation ownership between stock, ccNC, CPUL and standard projection; no double suppression. Preserve reverse camera, alerts, calls and physical controls.

## K5 design
Kia-only fonts, artwork, dark/light palettes, K5 illustrations, US units and radio sources; editable Home cards, projection, climate, media, radio, phone, navigation, settings, weather, voice memo, profile and optional Performance Pages. Remove EV app and EV settings from shipping manifest; keep source history. Capability-gate trim-specific seat heat/ventilation, steering wheel heat, Bose, ambient lighting, HD/SXM and connected services. No fake controls. Stock map and telephony engines remain. Theme assets must be user-supplied or redistributable; audit licenses, do not commit OEM dumps or private keys. Distinct app IDs or documented clean migration from upstream signatures; retain settings across our own updates.

## Stages and gates
0. Audit upstream livepatch tool, manifests, service calls and relevant cross-repo commit history; map exact K5 classes and hashes. Record source refs and evidence matrix, inventory already dumped files. Gate: mandatory hooks and unknowns enumerated.
1. Build API19 APKs and signed HMG-API mod from pinned SDK; app-only Home launch via stock icon, no default change. CI with unit tests, manifest checks, signing via existing secret conventions (never expose keys), non-draft releases with complete changelog. Gate: install/update/uninstall and stock recovery, no system writes.
2. Kia Home/ThemeProvider/AppRepo/Curated, editable cards, package discovery, light/dark and stock fallback. Opt-in default Home only after testing. Gate: cold boot, app switching, process death and home reset.
3. Scoped hardware Home/NAV/MEDIA routing, split-screen coexistence, volume/OSD ownership. Preserve MAP and safety alerts. Gate: disabled behavior equals baseline; no duplicate handlers or blank screens.
4. Climate: read-only first, then verified temperature/fan/airflow/sync commands, then seat heat/vent transitions only with verified readback. Unsupported controls hidden. Gate: physical controls and stock fallback, no unexpected commands.
5. Radio/media/audio: US AM/FM/HD/SXM capability detection, favorites, source activation, now playing, volume. Gate: seeking, presets persistence, USB/BT/projection audio and no duplicate overlays.
6. Navigation/phone/projection: stock map and BT services, WCP/STBT/PPS compatibility; standard and Ultra fallback. Gate: Apple Maps/Google Maps TBT baseline, Waze tracked separately, Android Auto independently tested, reconnect and touch mapping.
7. Settings and ancillary apps: supported vehicle settings only, profiles, weather, voice memo, Performance Pages discovery. Gate: verified setting IDs and readback, no EV menu or unsupported controls.
8. Polish: artwork, typography, theme catalog, frame/memory performance, optional welcome video only if reversible. Gate: acceptable cold/warm startup and smooth UI.
9. Full regression: HMG-API RC10/Nemesis 1.17.x, all relevant mods individually and combined; cold boot, sleep/wake, process death, USB logs, updates, disable/uninstall. Gate: no critical regressions, documented tested firmware, full changelog and recovery.

## Diagnostics and testing
Structured bounded per-session logs: firmware/hashes, versions, capability status, hook install/skip, ownership changes, service availability, command outcome/readback, failures; deduplicate repeated state and scrub phone/location data. USB export on explicit request and session end where reliable. Do not dump entire unrelated logcat. Offline tests for capability mapping, manifest, intent routing, ownership, state validity, migration and failure injection. Parked tests for controls, reverse camera and alerts (without bypassing restrictions), boot recovery, projection reconnect and stock UI. Test each prior stage before advancing. Never label a feature verified without on-car evidence.

## Open blockers
No new implementation or on-car testing yet. Exact RC10 tag contract, upstream LivePatch tool method inventory, K5 Climate/automotive-service/WelcomeGoodbye signatures, cross-repo commit-level review, artwork provenance, signing configuration and all compatibility claims remain to be validated. Existing firmware dump inventory must be checked before requesting any additional dump. This is a planning branch, not an installable release.
