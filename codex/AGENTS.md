# Agent Instructions

## Project context

**Deprecation:** Current Steam Deck support authority is HIS at [`devices/steam-deck/`](https://github.com/jaredwines/home-infrastructure-support/tree/main/devices/steam-deck). This repository is retained as historical provenance pending archive; do not use its procedures as current operating guidance. No Steam Deck connection or device verification occurred during the transfer.

- These instructions apply to this directory and all files beneath it.
- The canonical project root is `/home/deck/steamdeck-support`.
- Steam Deck Support (SS) is the name of this repository and its canonical
  root folder. Use the full name on first mention; use SS afterward only when
  the abbreviation improves clarity.
- Do not use the retired path `/home/deck/Documents/codex-steamdeck-support`.
- This project supports a Steam Deck running SteamOS.
- Do not perform Steam Deck support work from this repository; use the HIS device instructions and runbook index. Keep any remaining changes limited to repository provenance, deprecation, or archival.
- The expected target for existing direct support access is
  `deck@192.168.1.67`; treat it as expected, not guaranteed. AI-assisted remote
  administration uses `ssh codex-steamdeck` only after that dedicated alias is
  separately authorized, provisioned, and verified; it is currently deferred
  and unprovisioned.
- Keep detailed support procedures in `runbooks/`; do not duplicate them here.

## Required workflow

- Documentation-only requests authorize file edits, not changes to the Steam Deck.
- For system work, inspect first, explain findings, make the smallest necessary change, and run only the requested Deck commands. Read-only verification is allowed.
- Verify the result before declaring the task complete.

## Safety and credentials

- Get explicit approval before using `sudo` or making destructive, security-sensitive, system-wide, or difficult-to-reverse changes.
- Never assume passwordless `sudo` access.
- Never request, display, store, or log passwords or private SSH keys.
- Public SSH keys may be handled when required.
- Remove sensitive information from diagnostic output before sharing it.

## SteamOS safeguards

- Prefer user-level, reversible changes.
- Preserve Gaming Mode and normal Steam functionality.
- Do not disable SteamOS read-only protection unless explicitly requested and supported by a recovery plan.
- Consider whether a SteamOS update could overwrite a proposed change.

## Stop conditions

- Stop and report when the system conflicts with the applicable runbook, or when the target, authorization, consequences, or recovery path is unclear.
- Do not force a documented procedure when verification fails.

## Verification and handoff

- Report commands run, files changed, checks performed, and unresolved risks.
- After significant system work, confirm that Gaming Mode operates normally.
- Update the applicable runbook when a verified support procedure changes.
- Do not add new current operating procedures here; current support documentation belongs in HIS.
- Keep this file concise and free of secrets and duplicated tutorials.
