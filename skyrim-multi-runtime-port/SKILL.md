---
name: skyrim-multi-runtime-port
description: Make a Skyrim Special Edition mod project work on the last build of every runtime branch (SE 1.5.97, AE 1.6.1170 on Steam, GOG 1.6.1179, and the latest 1.7 build), with one SKSE DLL per runtime and a FOMOD that installs exactly the right one. Use when asked to port a Skyrim mod or SKSE plugin to SE/AE/GOG/1.7, make it "multi-runtime" or "version independent", add GOG support, or package per-runtime DLLs in a FOMOD.
---

# Port a Skyrim mod to the last build of each runtime branch

## Targets

The last build of each branch:

| Runtime | Store | Address Library |
|---|---|---|
| SE 1.5.97 | Steam | SE (versionlib) |
| AE 1.6.1170 | Steam | AE (versionlib) |
| AE 1.6.1179 | GOG | check: see below |
| 1.7.x, the latest build | check | check: see below |

Do not trust this table blindly. Before starting, check the current SKSE download page and the Address Library page for
the exact latest 1.7 build number (and which stores it is on), and for the Address Library and SKSE build that
GOG 1.6.1179 uses. If you cannot check (no web access), say so and ask the user for the versions.

## Rule zero: survey before you change anything

Make no edits until the survey in step 1 has been shown to the user and they have agreed to the plan.
Do not remove or weaken a user-facing feature to make a port easier without asking.
Do not touch the user's installed game or mod manager folders: build and package inside the project only.

## 1. Survey

Find out and report:
- **Native DLL:** is there SKSE plugin source? Which CommonLib, identified exactly: the fork (CommonLibSSE-NG, po3,
  Ryan's original, a VR or AE-only fork, a private copy, none), the commit or version, and how it is brought in
  (vcpkg, git submodule, copied folder). Any local changes made to the CommonLib copy itself. The build system, and
  which runtimes the DLL targets today.
- **Address risks:** hard-coded offsets or raw addresses, `REL::Offset`, `REL::ID`s used only on one runtime,
  signature scans, `#ifdef` runtime branches, struct layouts that differ between SE and AE.
- **Papyrus:** scripts that call SKSE or SKSE-plugin functions, and any version checks in them.
- **Plugins (.esp/.esm/.esl):** form version, ESL flag or light-plugin FormID range (1.5.97 needs Backported Extended
  ESL Support for that), masters that exist only on some runtimes (Creation Club / Anniversary Edition content such
  as `ccQDRSSE001-SurvivalMode.esl`).
- **Assets** that differ by runtime, and archive format.
- **Packaging today:** FOMOD, plain archive, or none.

End the survey with a table: component → runtimes it works on today → what has to change. Then propose the plan and wait.

## 2. CommonLib migration (only if the DLL is not already on a current CommonLibSSE-NG)

Migrating the library is the riskiest part of a port: code can compile cleanly and still read the wrong memory on
another runtime. Do it as its own stage, before any packaging work, and keep the mod's behaviour unchanged.

- **Pick the NG version first.** Choose a CommonLibSSE-NG release or commit that supports every target runtime
  (1.5.97, 1.6.1170, GOG 1.6.1179, the latest 1.7) and pin it. Check its own docs or changelog for that support; if no
  NG version covers a target yet, say so and stop for that runtime. From here on, check every API you use against the
  pinned version's headers, not against memory.
- **Map the differences before editing.** List every place the code touches the old library: types, functions, enums,
  events, relocation and ID types, entry points, logging, trampoline and hooks. Give the NG equivalent for each, or
  mark it as having none. Show this map with the plan.
- **Addresses and IDs:** replace `REL::Offset`, raw addresses, private offset tables and single-database `REL::ID`s
  with IDs that resolve on every runtime, with a separate SE ID and AE ID per call site where they differ (NG's
  relocation helpers such as `REL::RelocationID`). Look every ID up; never derive one from another runtime's offset.
- **Class layouts:** some classes (`Actor`, `TESObjectREFR`, some menus and others) changed layout between runtimes.
  NG exposes the moved fields through runtime-aware accessors (for example `Actor::GetActorRuntimeData()`). Find
  every direct member access, and every place the old code reads a field at a fixed offset or `reinterpret_cast`s into
  a struct, and move each one to the accessor, or prove the field did not move. A clean compile does not prove this.
- **Entry points and setup:** move to NG's plugin declaration (`SKSEPlugin_Version` data for 1.6+, `SKSEPlugin_Query`
  for 1.5.97, as NG generates them) and NG's `SKSE::Init`, logging, trampoline allocation and messaging setup.
- **Build:** bring NG in the way its docs recommend (vcpkg or its CMake setup) rather than a copied folder, with one
  preset or target per runtime.
- **Local CommonLib changes:** if the old copy was edited (added classes, fixed offsets, extra functions), carry each
  change into the project's own code, not into NG's sources, and list them.
- **No guessing.** If a call site has no NG equivalent, or a layout change cannot be checked, stop and report it with
  the options (rewrite the feature, drop it on that runtime with a log message, or leave that runtime unsupported).
  Never fill the gap with an invented ID, offset or struct.
- **Check the migration on its own:** build the migrated DLL for the runtime the mod already supported, and confirm
  it behaves exactly as before (in game if possible) before building the other runtimes.

## 3. Native SKSE DLL (only if the mod has one)

- **One DLL per runtime**, each from its own build preset or target, with CommonLibSSE-NG and Address Library IDs
  (SE IDs for 1.5.97, AE IDs for 1.6 and later). No hard-coded offsets.
- If an ID is missing for a runtime, find it (Address Library databases, published offset mappings) and say how it was
  found. Never guess an ID or offset.
- **Version data per build:** for 1.6+ an `SKSEPlugin_Version` with the exact `RuntimeCompatibility` for that runtime;
  for 1.5.97 an `SKSEPlugin_Query`. Each DLL must refuse to load on any runtime but its own.
- **Every build must compile.** If a runtime cannot be built or tested, say so. Never ship a renamed copy of another
  runtime's DLL.
- A feature that cannot exist on some runtime (an engine function that is not there) is turned off cleanly on that
  runtime and logged, never left to crash.

## 4. Scripts and plugins

- Papyrus: change only what a runtime requires. Calls to functions that exist only on some runtimes are guarded, with
  a clean fallback.
- Plugins: if the mod relies on ESL / light-plugin features, document the 1.5.97 requirement (Backported Extended ESL
  Support) or ship an ESP-flagged alternative. Do not add hard masters on Creation Club content that some runtimes
  lack unless the mod truly needs it.
- Leave records, scripts and assets that already work everywhere alone.

## 5. FOMOD package

- `fomod/info.xml` and `fomod/ModuleConfig.xml`. Each runtime's DLL in its own folder, for example `SE_1.5.97/`,
  `AE_1.6.1170/`, `GOG_1.6.1179/`, `1.7.x/`, plus the shared files. The installer puts **exactly one** DLL into
  `SKSE/Plugins/`.
- **Exact versions only.** `gameDependency` means "this version or newer" and FOMOD has no "not", so build exact
  matches from ordered `typeDescriptor` patterns, where the first match wins. For each supported version: first "the
  next version up or newer" → `NotUsable`, then "this version or newer" → `Required`. End with a default of
  `NotUsable`. Example: `1.6.1170.1` or newer → NotUsable, before `1.6.1170.0` or newer → Required.
  Never fall back to the nearest build: on any other version, including versions between the supported ones and
  anything newer than the newest supported one, install no DLL and tell the user their version is not supported.
- Steam 1.6.1170 and GOG 1.6.1179 have different version numbers, so the exact-version patterns tell them apart; no
  store question is needed.
- Keep a visible version page that shows the detected result. Manual choice of runtime only when the installer cannot
  read the game version at all.
- Installer text: plain English, whole sentences, no text built from fragments, so it can be translated.

## 6. Docs

README lists: the supported runtimes with exact versions and store (GOG named separately), what each needs (SKSE
build, Address Library SE or AE, Backported ESL if relevant), and what happens on an unsupported version.

## 7. Verify and report

- Every build compiles; each DLL's version data matches the folder it is packaged in.
- If CommonLib was migrated: the API map is complete, every class-layout access was moved to an accessor or shown not
  to have moved, every ID was looked up per runtime, and the migrated DLL was checked on its original runtime first.
- The FOMOD XML validates against the FOMOD schema.
- The installer picks the right DLL for each supported version and none for an unsupported one: test in a mod
  manager (MO2 or Vortex) if available; otherwise walk through the pattern logic version by version in writing.
- Finish with a table: runtime → built? → installer tested? → tested in game? Anything not done is marked not done,
  never implied.
