
## Skyrim mods with an SKSE DLL ship one DLL for the last build of each runtime branch

Any Skyrim mod Claude helps create or change that includes a native SKSE plugin is built, without being asked, to run on
the last build of each runtime branch: **1.5.97** (SE, Steam), **1.6.1170** (AE, Steam), **1.6.1179** (GOG) and the
**latest 1.7 build** (check the SKSE and Address Library pages for its exact number). Mods with no DLL (plugins,
scripts, assets only) are not affected. If the `skyrim-multi-runtime-port` skill is installed, follow it for the full
steps (github.com/jturnley/skyrim-multi-runtime-port).

- **One DLL for all runtimes,** built once with CommonLibSSE-NG, which detects the runtime at load. Every call site
  resolves through Address Library with each runtime's own ID (`REL::RelocationID` / `REL::VariantID`, offsets through
  `REL::Relocate` / `REL::VariantOffset`), checked against GOG 1.6.1179 and 1.7 too, with a runtime branch where a value
  differs there. Fields of classes whose layout changed go through NG's runtime-aware accessors. No hard-coded offsets,
  and never an invented ID, offset or struct: report a gap instead.
- **Old or unusual CommonLib:** if the DLL is not on a current CommonLibSSE-NG, migrate it first as its own stage: pin an
  NG version that supports every target, map every old API to its NG equivalent, move every direct access to a class
  whose layout changed between runtimes onto NG's runtime-aware accessors (a clean compile does not prove this), and
  confirm the migrated DLL still works on its original runtime first.
- **Exact versions only, enforced by the DLL:** it loads only on the supported versions. Its version data lists exactly
  the supported builds (not "version independent"), `SKSEPlugin_Query` accepts only 1.5.97, and `SKSEPlugin_Load`
  checks again and installs nothing on any other version, with one clear log line. Never run on the nearest build.
- **CPU:** the one DLL targets a plain baseline and picks AVX/AVX2 paths at runtime.
- **Package:** a plain archive in Data layout is enough; a FOMOD only when the mod has real install choices, and it
  installs the same DLL for everyone.
- **Docs:** the README lists the supported runtimes (GOG named separately), that one DLL covers them, what happens on an
  unsupported version, and the Address Library requirement.
