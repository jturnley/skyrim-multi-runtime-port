# skyrim-multi-runtime-port: a Claude skill

Tells Claude how to make a Skyrim Special Edition mod work on the last build of every runtime branch:
**SE 1.5.97, AE 1.6.1170 (Steam), GOG 1.6.1179 and the latest 1.7 build**. That means one SKSE DLL per runtime
(CommonLibSSE-NG, Address Library IDs, no hard-coded offsets) and a FOMOD that installs exactly one DLL, chosen by
exact game version, and installs none on an unsupported version.

Claude surveys the project first and changes nothing until you agree to its plan.

## Install

**Claude Code:** copy the `skyrim-multi-runtime-port` folder (the one holding `SKILL.md`) into
`~/.claude/skills/` (all projects) or `<your project>/.claude/skills/` (one project). Restart Claude Code.

**claude.ai / Claude desktop:** download `skyrim-multi-runtime-port.zip` from the
[latest release](../../releases/latest), then Settings → Capabilities → Skills → Upload skill and choose it.

## Use

Open your mod project and ask, for example: *"Port this mod to every Skyrim runtime"* or
*"Add GOG and 1.7 support to this SKSE plugin"*. Claude picks the skill up from the request, or you can name it.

## Notes

- The skill has Claude check the current latest 1.7 build and the GOG Address Library situation before starting,
  rather than trusting fixed numbers that go out of date.
- Steam's last 1.6 build (1.6.1170) and GOG's (1.6.1179) have different version numbers, so the installer picks the
  right DLL for each by exact version.
- Mods with no DLL (plugins, scripts, assets) get only the survey and whatever plugin/script fixes they need.

## License

MIT. See [LICENSE](LICENSE).
