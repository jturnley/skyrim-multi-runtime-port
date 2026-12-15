---
name: skyrim-multi-runtime-port
description: Make a Skyrim Special Edition mod project work on the last build of every runtime branch (SE 1.5.97, AE 1.6.1170 on Steam, GOG 1.6.1179, and the latest 1.7 build) with one CommonLibSSE-NG SKSE DLL that detects the runtime at load and refuses any version it does not support. Use when asked to port a Skyrim mod or SKSE plugin to SE/AE/GOG/1.7, make it "multi-runtime" or "version independent", add GOG support, or package an SKSE plugin for every runtime.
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
- **Build:** bring NG in the way its docs recommend (vcpkg or its CMake setup) rather than a copied folder, with SE and
  AE support both enabled, so one build serves every runtime.
- **Local CommonLib changes:** if the old copy was edited (added classes, fixed offsets, extra functions), carry each
  change into the project's own code, not into NG's sources, and list them.
- **No guessing.** If a call site has no NG equivalent, or a layout change cannot be checked, stop and report it with
  the options (rewrite the feature, drop it on that runtime with a log message, or leave that runtime unsupported).
  Never fill the gap with an invented ID, offset or struct.
- **Check the migration on its own:** confirm the migrated DLL behaves exactly as before on the runtime the mod already
  supported (in game if possible) before relying on it for the other runtimes.

## 3. Native SKSE DLL (only if the mod has one): one DLL for every runtime

- **One DLL**, built once with CommonLibSSE-NG, that works out the runtime when the game starts. Never one build per
  runtime, and never a renamed copy.
- **Addresses:** every call site resolves on every runtime through Address Library: `REL::RelocationID(seID, aeID)`
  (or `REL::VariantID`) with each runtime's own ID looked up, and in-function offsets through `REL::Relocate` /
  `REL::VariantOffset`. No hard-coded offsets or raw addresses.
- **GOG and 1.7:** check each call site against GOG 1.6.1179 and the latest 1.7 as well as Steam 1.6.1170. Where an ID or
  an offset inside a function differs (some do on GOG), branch at runtime on `REL::Module::get().version()` with the
  verified value. If an ID or offset is missing for a runtime, find it (Address Library databases, published offset
  mappings, other open-source plugins that hook the same function) and say how it was found. Never guess one.
- **Class layouts:** every access to a class whose layout differs between runtimes goes through NG's runtime-aware
  accessors (for example `Actor::GetActorRuntimeData()`), or is shown not to have moved. A clean compile does not
  prove this.
- **Exact versions only, enforced by the DLL.** It loads only on the four supported versions. In the 1.6+ version data
  (`SKSEPlugin_Version`), list exactly the supported 1.6 and 1.7 builds as compatible versions rather than declaring
  the plugin version-independent, so SKSE itself refuses other builds; check how the pinned NG and SKSE treat the
  address-library and compatible-version fields before relying on this. `SKSEPlugin_Query` (1.5.97) accepts only
  1.5.97. As a second guard, `SKSEPlugin_Load` checks the version again and, on anything else, logs one clear line and
  installs nothing. Never run on the nearest build.
- **A feature that cannot exist on some runtime** (an engine function that is not there) is turned off cleanly on that
  runtime and logged, never left to crash.
- **CPU features:** one DLL must run on every supported CPU, so the build targets a plain baseline and picks AVX/AVX2
  code paths at runtime after checking CPU support.

## 4. Scripts and plugins

- Papyrus: change only what a runtime requires. Calls to functions that exist only on some runtimes are guarded, with
  a clean fallback.
- Plugins: if the mod relies on ESL / light-plugin features, document the 1.5.97 requirement (Backported Extended ESL
  Support) or ship an ESP-flagged alternative. Do not add hard masters on Creation Club content that some runtimes
  lack unless the mod truly needs it.
- Leave records, scripts and assets that already work everywhere alone.

## 5. Package

- **A plain archive** in the game's Data layout (`SKSE/Plugins/<name>.dll` plus the shared files) is enough: the DLL
  itself refuses unsupported versions, so the installer needs no version detection.
- **A FOMOD** (`fomod/info.xml` + `fomod/ModuleConfig.xml`) only when the mod has real install choices (optional
  parts, presets, patches). It installs the same single DLL for everyone; do not add version-detection pages.
- Installer text: plain English, whole sentences, no text built from fragments, so it can be translated.

## 6. Docs

README lists: the supported runtimes with exact versions and store (GOG named separately), what each needs (SKSE
build, Address Library SE or AE, Backported ESL if relevant), that one DLL covers them all, and what happens on an
unsupported version (the DLL does not load and says so in its log).

## 7. Verify and report

- The DLL compiles once with SE and AE support enabled, and its version data lists exactly the supported builds.
- If CommonLib was migrated: the API map is complete, every class-layout access was moved to an accessor or shown not
  to have moved, every ID was looked up per runtime, and the migrated DLL was checked on its original runtime first.
- Every call site was checked for each runtime (including GOG and 1.7), with any runtime branch and its source listed.
- The DLL refuses an unsupported version: test it if a second game install is available; otherwise walk through the
  version-data and load-check logic version by version in writing.
- If there is a FOMOD: its XML validates against the FOMOD schema and it was tested in a mod manager (MO2 or Vortex).
- Finish with a table: runtime → call sites checked? → loads (tested or reasoned)? → tested in game? Anything not done
  is marked not done, never implied.
