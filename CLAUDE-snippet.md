
## Skyrim mods with an SKSE DLL ship for the last build of each runtime branch, in a FOMOD

Any Skyrim mod Claude helps create or change that includes a native SKSE plugin is built and packaged, without being
asked, for the last build of each runtime branch: **1.5.97** (SE, Steam), **1.6.1170** (AE, Steam), **1.6.1179** (GOG)
and the **latest 1.7 build** (check the SKSE and Address Library pages for its exact number). Mods with no DLL (plugins,
scripts, assets only) are not affected. If the `skyrim-multi-runtime-port` skill is installed, follow it for the full
steps (github.com/jturnley/skyrim-multi-runtime-port).

- **Builds:** one DLL per runtime, each from its own preset or target (CommonLibSSE-NG, Address Library IDs, no
  hard-coded offsets), each with its own version data (`SKSEPlugin_Version` / `SKSEPlugin_Query` for the runtime it
  supports). Every build must compile; if a runtime cannot be built or tested, say so rather than shipping a copy of
  another build.
- **Old or unusual CommonLib:** if the DLL is not on a current CommonLibSSE-NG, migrate it first as its own stage: pin an
  NG version that supports every target, map every old API to its NG equivalent, move every direct access to a class
  whose layout changed between runtimes onto NG's runtime-aware accessors (a clean compile does not prove this), and
  confirm the migrated DLL still works on its original runtime before building the others. Never invent an ID,
  offset or struct to fill a gap; report it instead.
- **Package:** a FOMOD (`fomod/info.xml` + `fomod/ModuleConfig.xml`) with the DLLs in separate folders (for example
  `SE_1.5.97/`, `AE_1.6.1170/`, `GOG_1.6.1179/`, `1.7.x/`) plus the shared files; it installs exactly one DLL to
  `SKSE/Plugins/`.
- **Detection: exact versions only.** Each DLL installs only on its own exact game version. Any other version is
  unsupported: install no DLL and say so, never fall back to the nearest build. `gameDependency` means "this version or
  newer" and FOMOD has no "not", so build exact matches from ordered `typeDescriptor` patterns (first match wins): for
  each supported version, "the next version up or newer" → NotUsable, then "this version or newer" → Required, ending
  with a default of NotUsable. Example: 1.6.1170.1 or newer → NotUsable before 1.6.1170.0 or newer → Required.
  Steam 1.6.1170 and GOG 1.6.1179 differ by version, so no store question is needed. Keep a visible version page; manual
  choice only when the installer cannot read the version at all.
- **Test** the installer on a supported version and an unsupported one before calling it done.
- **Docs:** the README lists the supported runtimes (GOG named separately) and the Address Library requirement.
