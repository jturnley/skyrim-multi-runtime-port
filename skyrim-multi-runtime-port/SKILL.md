---
name: skyrim-multi-runtime-port
description: Make a Skyrim Special Edition mod project work on the last build of every runtime branch (SE 1.5.97, AE 1.6.1179 Steam, GOG 1.6.1179, and the latest 1.7 build), with one SKSE DLL per runtime and a FOMOD that installs exactly the right one. Use when asked to port a Skyrim mod or SKSE plugin to SE/AE/GOG/1.7, make it "multi-runtime" or "version independent", add GOG support, or package per-runtime DLLs in a FOMOD.
---

# Port a Skyrim mod to the last build of each runtime branch

## Targets

The last build of each branch:

| Runtime | Store | Address Library |
|---|---|---|
| SE 1.5.97 | Steam | SE (versionlib) |
| AE 1.6.1179 | Steam | AE (versionlib) |
| GOG 1.6.1179 | GOG | check: see below |
| 1.7.x, the latest build | Steam | check: see below |

Do not trust this table blindly. Before starting, check the current SKSE download page and the Address Library page for
the exact latest 1.7 build number, and for whether GOG 1.6.1179 shares Steam 1.6.1179's Address Library IDs and
SKSE plugin API. If you cannot check (no web access), say so and ask the user for the versions.

## Rule zero: survey before you change anything

Make no edits until the survey in step 1 has been shown to the user and they have agreed to the plan.
Do not remove or weaken a user-facing feature to make a port easier without asking.
Do not touch the user's installed game or mod manager folders: build and package inside the project only.

## 1. Survey

Find out and report:
- **Native DLL:** is there SKSE plugin source? Which CommonLib (CommonLibSSE-NG, po3, Ryan's, none), which build
  system, which runtimes it targets today.
- **Address risks:** hard-coded offsets or raw addresses, `REL::Offset`, `REL::ID`s used only on one runtime,
  signature scans, `#ifdef` runtime branches, struct layouts that differ between SE and AE.
- **Papyrus:** scripts that call SKSE or SKSE-plugin functions, and any version checks in them.
- **Plugins (.esp/.esm/.esl):** form version, ESL flag or light-plugin FormID range (1.5.97 needs Backported Extended
  ESL Support for that), masters that exist only on some runtimes (Creation Club / Anniversary Edition content such
  as `ccQDRSSE001-SurvivalMode.esl`).
- **Assets** that differ by runtime, and archive format.
- **Packaging today:** FOMOD, plain archive, or none.

End the survey with a table: component → runtimes it works on today → what has to change. Then propose the plan and wait.

## 2. Native SKSE DLL (only if the mod has one)

- **One DLL per runtime**, each from its own build preset or target, with CommonLibSSE-NG and Address Library IDs
  (SE IDs for 1.5.97, AE IDs for 1.6 and later). No hard-coded offsets.
- If an ID is missing for a runtime, find it (Address Library databases, published offset mappings) and say how it was
  found. Never guess an ID or offset.
- **Version data per build:** for 1.6+ an `SKSEPlugin_Version` with the exact `RuntimeCompatibility` for that runtime;
  for 1.5.97 an `SKSEPlugin_Query`. Each DLL must refuse to load on any runtime but its own.
- **GOG:** if GOG 1.6.1179 uses the same Address Library IDs and plugin API as Steam 1.6.1179, one 1.6.1179 DLL may
  serve both: say so, and test it on GOG if possible. Otherwise build a separate GOG DLL.
- **Every build must compile.** If a runtime cannot be built or tested, say so. Never ship a renamed copy of another
  runtime's DLL.
- A feature that cannot exist on some runtime (an engine function that is not there) is turned off cleanly on that
  runtime and logged, never left to crash.

## 3. Scripts and plugins

- Papyrus: change only what a runtime requires. Calls to functions that exist only on some runtimes are guarded, with
  a clean fallback.
- Plugins: if the mod relies on ESL / light-plugin features, document the 1.5.97 requirement (Backported Extended ESL
  Support) or ship an ESP-flagged alternative. Do not add hard masters on Creation Club content that some runtimes
  lack unless the mod truly needs it.
- Leave records, scripts and assets that already work everywhere alone.

## 4. FOMOD package

- `fomod/info.xml` and `fomod/ModuleConfig.xml`. Each runtime's DLL in its own folder, for example `SE_1.5.97/`,
  `AE_1.6.1179/`, `GOG_1.6.1179/`, `1.7.x/`, plus the shared files. The installer puts **exactly one** DLL into
  `SKSE/Plugins/`.
- **Exact versions only.** `gameDependency` means "this version or newer" and FOMOD has no "not", so build exact
  matches from ordered `typeDescriptor` patterns, where the first match wins. For each supported version: first "the
  next version up or newer" → `NotUsable`, then "this version or newer" → `Required`. End with a default of
  `NotUsable`. Example: `1.6.1179.1` or newer → NotUsable, before `1.6.1179.0` or newer → Required.
  Never fall back to the nearest build: on any other version, including versions between the supported ones and
  anything newer than the newest supported one, install no DLL and tell the user their version is not supported.
- **Steam vs GOG:** FOMOD cannot tell them apart (same version number; it only sees the Data folder). If there are
  separate Steam and GOG DLLs, the 1.6.1179 step asks the user to choose Steam or GOG, Steam by default, each option
  described in a whole sentence.
- Keep a visible version page that shows the detected result. Manual choice of runtime only when the installer cannot
  read the game version at all.
- Installer text: plain English, whole sentences, no text built from fragments, so it can be translated.

## 5. Docs

README lists: the supported runtimes with exact versions (GOG named separately), what each needs (SKSE build,
Address Library SE or AE, Backported ESL if relevant), and what happens on an unsupported version.

## 6. Verify and report

- Every build compiles; each DLL's version data matches the folder it is packaged in.
- The FOMOD XML validates against the FOMOD schema.
- The installer picks the right DLL for each supported version and none for an unsupported one: test in a mod
  manager (MO2 or Vortex) if available; otherwise walk through the pattern logic version by version in writing.
- Finish with a table: runtime → built? → installer tested? → tested in game? Anything not done is marked not done,
  never implied.
