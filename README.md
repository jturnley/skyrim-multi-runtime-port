# skyrim-multi-runtime-port: a Claude skill

Tells Claude how to make a Skyrim Special Edition mod work on the last build of every runtime branch:
**SE 1.5.97, AE 1.6.1170 (Steam), GOG 1.6.1179 and the latest 1.7 build**. That means one SKSE DLL for all of them
(CommonLibSSE-NG, which detects the runtime at load; Address Library IDs checked per runtime; no hard-coded offsets)
that loads only on those exact versions and refuses any other.

Claude surveys the project first and changes nothing until you agree to its plan.

Plugins built on an old, obsolete or custom CommonLib fork are migrated to a current CommonLibSSE-NG first, as their
own stage: every old API mapped to NG, fields whose layout changed between runtimes moved onto NG's runtime-aware
accessors, and the migrated DLL checked on its original runtime before it is relied on for the others.

## Install

**Claude Code:** copy the `skyrim-multi-runtime-port` folder (the one holding `SKILL.md`) into
`~/.claude/skills/` (all projects) or `<your project>/.claude/skills/` (one project). Restart Claude Code.

**claude.ai / Claude desktop:** download `skyrim-multi-runtime-port.zip` from the
[latest release](../../releases/latest), then Settings → Capabilities → Skills → Upload skill and choose it.

## Add the rule to CLAUDE.md (optional)

The skill runs when you ask for a port. To have Claude apply the runtime rule on its own whenever it builds an SKSE
DLL, add [CLAUDE-snippet.md](CLAUDE-snippet.md) to your `CLAUDE.md`: `~/.claude/CLAUDE.md` for all projects, or
`CLAUDE.md` in a project's root for that project only. The snippet works with or without the skill installed.

Pick one:

- **Ask Claude:** *"Add the rule from
  https://raw.githubusercontent.com/jturnley/skyrim-multi-runtime-port/main/CLAUDE-snippet.md to my user CLAUDE.md."*
- **Windows (PowerShell):** appends it to `~/.claude/CLAUDE.md`, and does nothing if it is already there.

  ```powershell
  $f = "$HOME\.claude\CLAUDE.md"; New-Item -ItemType Directory -Force (Split-Path $f) | Out-Null; if (-not ((Test-Path $f) -and (Select-String -Path $f -Pattern 'skyrim-multi-runtime-port' -Quiet))) { Invoke-RestMethod 'https://raw.githubusercontent.com/jturnley/skyrim-multi-runtime-port/main/CLAUDE-snippet.md' | Add-Content -Path $f -Encoding utf8 }
  ```

- **macOS / Linux:**

  ```bash
  f=~/.claude/CLAUDE.md; mkdir -p ~/.claude; grep -q skyrim-multi-runtime-port "$f" 2>/dev/null || curl -fsSL https://raw.githubusercontent.com/jturnley/skyrim-multi-runtime-port/main/CLAUDE-snippet.md >> "$f"
  ```

- **By hand:** copy the contents of [CLAUDE-snippet.md](CLAUDE-snippet.md) to the end of your `CLAUDE.md`.

If your `CLAUDE.md` already has a rule about Skyrim runtimes, replace it rather than keeping both.

## Use

Open your mod project and ask, for example: *"Port this mod to every Skyrim runtime"* or
*"Add GOG and 1.7 support to this SKSE plugin"*. Claude picks the skill up from the request, or you can name it.

## Notes

- The skill has Claude check the current latest 1.7 build and the GOG Address Library situation before starting,
  rather than trusting fixed numbers that go out of date.
- Steam's last 1.6 build (1.6.1170) and GOG's (1.6.1179) have different version numbers. The one DLL accepts both, and
  any call site whose value differs on GOG gets a runtime branch.
- Packaging is a plain archive; a FOMOD only when the mod has real install choices.
- Mods with no DLL (plugins, scripts, assets) get only the survey and whatever plugin/script fixes they need.

## License

MIT. See [LICENSE](LICENSE).
