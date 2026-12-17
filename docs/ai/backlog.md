# Backlog / next steps

Clean slate 2026-12-17 (release 0.9.0): PR #71 merged, all Windows tests up to 0.9.0 ticked by Stef, TESTLISTE emptied
(old list: commit 2c79845). Open items live as GitHub issues (labels); keep this file and the issues in sync.
Completed history: see history.md and git log of this file (full pre-cleanup backlog at 2c79845).

## Open (nothing in progress)
- Only Stef: push tag `v0.9.0` (cloud cannot push tags). CI builds the release from `.github/release-notes/v0.9.0.md`.
- Only Stef: #24 add required status checks to ruleset "main security" (Settings › Rules › Rulesets); see history 2026-12-17.
- Only Stef: delete merged branch `claude/project-thread-h5zamf` in OmniWrench-Tool-Template (cloud cannot delete branches;
  OmniWrench itself has "Automatically delete head branches" on).

## Resting (Stef 2026-12-17: KI-Tools and connector tests ruhen, focus on other tools) – do NOT delete, do not work on unless Stef asks
- Phoenix (project hub, questions P1–P10 for Stef), Clank "Projekte" as assistant/project-management hub (mail,
  calendar, meeting summaries; concept for Stef).
- Speaker profiles: own prominent DSGVO Art. 9 warning with "Ich habe verstanden" before saving profiles permanently.
- Orvus/Gadgetron only run while their tab is open (background service?); Mr. Zurkon layout narrow with chat dock open;
  re-render site/img/clank.webp after the split.
- Feasibility-doc follow-ups (Clank 1.2/App 0.9.x): cost per answer + monthly limit (A6), export unencrypted, full-text
  search over chats, branch/pin/tag threads, artifact preview, project memory .md, compare answers, PDF/Office preview,
  image edit, music fade/normalize, video concat, "An IconForge senden", group chat € limit/@Name/PASS, Word/Excel export.
- Media/speech providers as direct adapters (Leonardo, Krea, Pika, PixVerse, Vidu, Freepik, Speechmatics, Cartesia,
  Azure Speech); live model lists for image/music/video boxes; NSFW switch for image prompts.
- Deadlines to watch: OpenAI TTS successor before 2027-01-06; gpt-4o-transcribe-diarize ends 2027-02-26 (then only
  local speaker matching). MCP later: resources/prompts, subscriptions, OAuth for remote servers.
- Connector live tests + removing Alpha tags (#19–#23, label "ruht"; Stef 2026-12-17: stay open but rest;
  Netwrix blocked: no Enterprise Pro).
- Locales: ai.* keys in dialects only lightly coloured; some non-de/en ai.* texts still say "options". Template repo:
  mention AI SDK.

## Ideas / later (no commitment; most also exist as issues)
- New tools: Client-Informationen (#35), AD tool extensions (#36), tool scaffold generator (#37), log view (#38),
  core unit tests in CI (#33).
- NetProbe: DNSBL blacklist check, SMTP open-relay test (Stef wanted this "next"); later SNMP/mDNS/LLDP, scheduled re-scan.
- DHCP: replication via API instead of netsh; policies/filters editing; compare option 81/policies with partner;
  "take value from partner"; v6 DNS settings. DNS: DNSSEC/policies read-only, per-record aging via RPC, virtualised
  record table, repl column in search results. Favourites: export/import, name in top bar.
- PowerShell -> Python (Stef 2026-10-20): prerequisites (DISM), certificates (CryptoAPI via ctypes), portable updater,
  AD User Lookup via LDAP (would make it Linux-capable). OmniVault PowerShell/SecretManagement connectors stay.
- Connectors: more password managers (#27: KeePassXC, Passbolt, Psono, Devolutions, Delinea, CyberArk, Pleasant,
  Azure Key Vault, Keeper).
- IconForge more sources (#28). Languages: ja/zh-Hans/RTL, tool locales (#26); native-speaker review (#25).
- Installer: rpm/AppImage, arm64 Linux, per-user Windows install. Signing deferred (#30, SignPath rejected 2026-10-17).
- Landing page: enforce HTTPS, Impressum if needed (Stef), tool screenshots in the tool list, German screenshot set.
- When a tool's UI changes: re-render screenshots (`scripts/render_screenshots.py tools/<x>`), rebuild store, run build_site.
