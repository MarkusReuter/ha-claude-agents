# Changelog

## 0.1.5
🟡 **Sicherheits-Check: bitte lesen** – 42 Aenderung(en) beruehren das Sicherheitskonzept (unten), keine entfernt einen Baustein; 58 Fehlerbehebung(en) daran

- Claude Code 2.1.309 -> 2.1.331 (automatisches Update, Stable-Kanal). Rechte, Managed Settings und
  Rollenanweisung der Add-ons unveraendert. Auszug aus dem Changelog von Claude Code (englisch):

**Beruehrt das Sicherheitskonzept – bitte lesen**
- [Projekt-Settings] Improved start-up time: a session started soon after another no longer waits for the model list, and one outside a git repository without `.claude/settings.local.json` no longer waits on git
- [Deny-Regeln] Changed `deniedMcpServers` name entries to hide only the named claude.ai connector, not others at its URL; to block them all, deny its exact URL
- [Updater/Konfig] Added a "Marketplace auto-update" row to `/status` that names managed marketplaces that get no automatic updates, and why
- [Managed Settings] Improved the automatic clean-up of old sessions on computers with managed settings
- [Auto Mode (nicht gesperrt)] Changed auto mode to run `git status` less often so most requests wait less in large repositories; a git command that discards changes may be blocked until the working tree is checked
- [Managed Settings] Changed Code Mode to also start when telemetry, nonessential traffic or feature flags are turned off; an administrator can keep it off in managed settings
- [MCP-Konfiguration] Changed `deniedMcpServers` entries of the form `claude.ai <name>` to apply to that connector in cloud and self-hosted runner sessions too
- [MCP-Konfiguration] Changed `claude mcp add --scope project` to stop, instead of overwriting the file, when `.mcp.json` lists its servers at the top level with no `mcpServers` key
- [Deny-Regeln] Changed `permissions.blockReadsOutsideWorkingDirectories` to refuse more Bash commands that name a path under a Read or Edit deny rule, where it used to ask
- [Auto Mode (nicht gesperrt)] Changed auto mode's notice about falling back to billed classifier requests to say that an upcoming release removes the fallback; each action it would have checked will be asked about or denied
- [Auto Mode (nicht gesperrt)] Changed auto mode to ignore more allow rules that run any package, like `Bash(pnpm dlx *)`, and path or version forms of ones it already ignored (`/usr/bin/npm run:*`); the safety check decides those
- [Gesperrte Werkzeuge] Changed Bash commands whose variables expand to very long text to be denied, with a message that says to use shorter values or a file
- [Auto Mode (nicht gesperrt)] Changed the PowerShell tool to ask before one more command, even under a rule naming it; if nothing answers, it's refused unless a whole-tool rule, auto mode or bypass permissions mode allows it
- [MCP-Konfiguration] Added a message explaining why MCP servers stop loading when an administrator adds `managed-mcp.json` during a session
- [Projekt-Settings] Improved the folder trust prompt, at launch and in `/cd`, to name the project settings files Claude Code will load; at launch it also marks files that run commands
- [MCP-Konfiguration] Improved the error for a settings or `.mcp.json` file with broken JSON: it now gives the line and column
- [Auto Mode (nicht gesperrt)] Improved on/off settings to read `on` / `off` in `/config`, `/memory` and auto mode setup
- [MCP-Konfiguration] Changed a `managed-mcp.json` added mid-session so it may apply at the next check; restart open sessions for it to apply in full
- [Auto Mode (nicht gesperrt)] Changed auto mode to stop some shell commands that ran before
- [Freigabe-Modus] Changed sessions that start in auto by default to take a server-managed `defaultMode` once settings load, or Manual if settings fail with no stored copy and policy fails or requires it
- … und 22 weitere

**Neue Modelle**
- Added Claude Fable 5.2 (`claude-fable-5-2`), now the default Fable model — 1M context, $8/$40 per Mtok with $0.20/Mtok cache reads

**Neu bei Remote Control (Bedienung aus der App)**
- Added `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` to ask for uncompressed model responses behind a proxy that cuts compressed ones off; not advised yet for self-hosted runners or Remote Control
- Improved how fast a Claude Desktop Code session with Remote Control on is ready for the next message after an answer
- Improved cross-session messaging: Claude now explains that Remote Control is off when a cloud session or another computer is not listed
- Improved how secrets are masked in push notifications from Remote Control and cloud sessions
- Improved Remote Control: replies from `claude remote-control`, Claude Desktop and VS Code sessions now stream to your phone or browser as they are written
- Improved wording across the terminal: `/plugin`, `/mcp`, sign-in, setup, settings, the agent view, `/teleport`, Remote Control, update messages, spinner tips, `/powerup` and `claude --help`
- Changed how permission answers over Remote Control and on self-hosted runners save "always allow" choices
- Improved `claude remote-control`: it now exits with status 4 when it stops by itself (single-session runs still exit 0) and 69 when it can't register, so a service manager can start it again
- … und 7 weitere

**Fehlerbehebungen am Sicherheitskonzept**
- [Auto Mode (nicht gesperrt)] Fixed auto mode sometimes refusing Claude's call to stop a /loop, which left the next wake-up to fire
- [Deny-Regeln] Fixed a long pause in Code Mode after code that read hundreds of files in projects with path-scoped rules or Read deny rules
- [Managed Settings] Fixed Claude sometimes replying to its commit attribution reminder and ending the turn early after the model changed mid-turn; it can still happen where managed settings set the PR attribution line
- [Managed Settings] Fixed an empty, frozen screen after approving managed settings while the --resume picker, the trust dialog or another set-up screen was waiting
- [Auto Mode (nicht gesperrt)] Fixed auto mode asking for manual approval to `rm` a symlink that points outside the working directory or at itself
- [Projekt-Settings] Fixed sessions started from a pre-warmed process ignoring the `autoCompactWindow` setting in the project's `.claude/settings.json`
- [Auto Mode (nicht gesperrt)] Fixed `/auto-mode-setup` ignoring recent auto mode denials when it scans a project for rules to suggest; it may now offer allow rules from them, and you review each before it's saved
- [Projekt-Settings] Fixed a false "Couldn't save this change" warning after adding a permission rule or directory in a subfolder or worktree whose own `.claude/settings.local.json` is unreadable or malformed
- … und 50 weitere

Der Sicherheits-Check gleicht die Release Notes per Stichwort mit den Bausteinen des Konzepts ab
(Managed Settings, Deny-Regeln, Freigabe-Modus, Hooks, MCP, Projekt-Settings, Remote Control,
Updater, Werkzeuge) – er liest keinen Code. [Vollstaendiger Changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

## 0.1.4
🟡 **Sicherheits-Check: bitte lesen** – 6 Aenderung(en) beruehren das Sicherheitskonzept (unten), keine entfernt einen Baustein; 13 Fehlerbehebung(en) daran

- Claude Code 2.1.292 -> 2.1.309 (automatisches Update, Stable-Kanal). Rechte, Managed Settings und
  Rollenanweisung der Add-ons unveraendert. Auszug aus dem Changelog von Claude Code (englisch):

**Beruehrt das Sicherheitskonzept – bitte lesen**
- [MCP-Konfiguration] Changed `allowedMcpServers` to stop filtering `managed-mcp.json` stdio servers that use `${VAR}` only in `env`: one your allowlist left out now loads on upgrade; use `deniedMcpServers` to keep it off
- [Auto Mode (nicht gesperrt)] Improved session file size in auto mode: the safety classifier's context is no longer stored with every request
- [Auto Mode (nicht gesperrt)] Added `CLAUDE_CODE_AUTO_MODE_MODEL` to choose the model the client-side auto mode classifier uses; it does not change the model for server-side auto mode
- [Auto Mode (nicht gesperrt)] Improved auto mode with the server-side classifier: a conversation too long for the safety check is now compacted, instead of every checked tool call being denied
- [Auto Mode (nicht gesperrt)] Improved auto mode: a tool call that wasn't run because auto mode's check had no usable answer now shows as a dim "Not run" row instead of a red error
- [Auto Mode (nicht gesperrt)] Reverted the auto mode denial message change from 2.1.281 that told Claude a denial covers the outcome, not only the exact command

**Neue Modelle**
- Added Claude Haiku 5.5 (`claude-haiku-5-5`), now the default Haiku model on the Anthropic API — 1M context, $0.10/$0.50 per Mtok ($0.50/$2.50 for prompts over 100K)

**Neu bei Remote Control (Bedienung aus der App)**
- Improved Remote Control connect time for sessions whose transcript contains large pasted images or PDF reads
- Removed the `--sandbox` and `--no-sandbox` flags from `claude remote-control`, which had no effect; passing either now exits with an error. Set `sandbox.enabled` in settings to sandbox sessions
- Changed cloud session and Remote Control MCP connectors to negotiate MCP protocol version 2026-07-28 by default on installs that fetch no flags; `MCP_PROTOCOL_NEGOTIATION=legacy` opts out
- Improved the status shown in Remote Control, claude.ai and the desktop app for a session waiting on a permission prompt to name an MCP tool by its server and readable name instead of its `mcp__server__tool` identifier

**Fehlerbehebungen am Sicherheitskonzept**
- [Deny-Regeln] Fixed an `Edit(path)` deny rule not blocking a Bash redirect to that path in some commands that also held a subshell
- [Deny-Regeln] Fixed split-pane agent teammates not inheriting the tool deny and `--tools` rules given on the leader's command line
- [Auto Mode (nicht gesperrt)] Fixed `/permissions` > Recently denied not showing the denied shell command, and auto mode's local classifier ignoring an approval from there when it checks a retried command; approving a row now names the command, not its description
- [MCP-Konfiguration] Fixed `claude mcp list`, `claude doctor` and `/status` reporting an empty `.mcp.json` as invalid
- [Auto Mode (nicht gesperrt)] Fixed SDK and headless sessions staying in auto mode after the host switched to a model that doesn't support auto mode
- [Auto Mode (nicht gesperrt)] Fixed tools of an MCP server named `constructor` or `toString` asking for permission in auto mode and bypass permissions mode
- [Deny-Regeln] Fixed deny and ask rules for an MCP server (`mcp__<server>`) not applying when the server's normalized name contains a double underscore
- [Auto Mode (nicht gesperrt)] Fixed background subagents in auto mode sometimes sending their final report twice, once as the result and once as a message
- … und 5 weitere

Der Sicherheits-Check gleicht die Release Notes per Stichwort mit den Bausteinen des Konzepts ab
(Managed Settings, Deny-Regeln, Freigabe-Modus, Hooks, MCP, Projekt-Settings, Remote Control,
Updater, Werkzeuge) – er liest keinen Code. [Vollstaendiger Changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

## 0.1.3
- **Zustand fuer Home Assistant:** Status-Endpunkt `http://<hostname>:7682/status` (JSON:
  `zustand`, `text`, `seit`) fuer einen REST-Sensor; eine HA-Automation meldet Stoerungen aufs
  Handy (Einrichtung in den DOCS des Hausmeisters). `zustand` = `ok` erst, wenn Remote Control
  wirklich verbunden ist („Connected“ in der Ausgabe); Unterbrechungen (`verbindung`) und
  Login-Fehler (`login`, sofort an der Fehlermeldung erkannt) werden sichtbar
- Login-Seite zeigt den Zustand mit Zeitpunkt und Farbe
- Sicherheitsrelevant: neuer eingehender Port 7682, Eingangsfilter nur von HA Core (172.30.32.1),
  Loopback und IPv6 gesperrt. Liefert nur den Zustand (nichts Geheimes), keine Login-Funktionen;
  laeuft im selben Prozess wie die Login-Seite (agent, ohne `AGENT_ENV`), auch wenn
  `setup_terminal` an ist. Keine neue Faehigkeit fuer den Agenten, kein HA-Zugang fuer
  Archivar/Architekt noetig (HA fragt ab)

## 0.1.2
- **Login-Seite im HA-Seitenmenue:** Ist `setup_terminal` aus, zeigt die Web-UI (Seitenmenue
  „Architekt“, auch in der HA-App) den Zustand des Dienstes und erneuert den Claude-Login ohne
  Terminal: „Neu anmelden“, Link im Browser bestaetigen, Code einfuegen. Kleiner Node-Server
  `/opt/agent-login/login.mjs` (gemeinsame Datei), der nur `claude auth login` startet
- Nach drei sofortigen Abbruechen (Login abgelaufen) endet die Pause von bis zu 10 Minuten, sobald
  ein neuer Login gespeichert ist; Start nach hoechstens 10 Sekunden. Fehlt der Login ganz (bei
  erledigter Einrichtung), wartet das Add-on ebenso auf die Login-Seite
- Sicherheitsrelevant: neuer eingehender Dienst auf dem bisherigen ttyd-Port 7681 – gleicher
  Eingangsfilter (nur Ingress-Proxy 172.30.32.2, Loopback und IPv6 gesperrt), also nur fuer
  HA-Admins. Laeuft als `agent` ohne `AGENT_ENV` (keine Tokens der Rolle), `claude` bekommt nur
  eine Positivliste der Umgebung. Der Code wird vor der Weitergabe geprueft (keine Leer- oder
  Steuerzeichen), angezeigt werden nur Links auf claude.com/claude.ai; POST nur mit eigenem
  Header (kein Formular von fremden Seiten). Der Agent bekommt keine neue Faehigkeit: Er erreicht
  die Seite nicht, und `claude auth login` konnte nur der Architekt (Bash) schon vorher starten
- `run.sh` schreibt den Zustand nach `/run/agent-status` (root, lesbar fuer alle, nichts Geheimes)

## 0.1.1
- **Gemini fuer Innenarchitektur, Bilder und Videos:** Neuer Weg `/gemini/…` im Proxy
  (`$GEMINI_API_BASE`) zur Google Gemini API, gleiche Pfade wie bei Google, ohne Key. Alle Aufrufe
  erlaubt (Text, Bild, Veo-Video, Interactions, Dateien). Werkzeug `gemini-bild` fuer Einzelbilder.
  Neue Optionen `gemini_api_key`, `gemini_modell`, `gemini_max_pro_tag`
- Sicherheitsrelevant: Der API-Key liegt wie der GitHub-Token nur beim Proxy (`/run/github-proxy/gemini`,
  Nutzer gitproxy), der Agent sieht ihn nicht; ein eigener `?key=` wird entfernt. Tageslimit
  (Standard 100 erzeugende Aufrufe) gegen Kosten durch Prompt Injection oder Schleifen.
  Neuer Weg nach aussen fuer Inhalte (Fotos, Plaene gehen an Google) – siehe DOCS
- Image: `python3-pil`, `python-is-python3`, `ffmpeg` (wie das Setup-Skript der Cloud-Umgebung,
  ffmpeg fuer Videos)

## 0.1.0
- Erste Version: Coding-Agent fuer Code und Bauthemen mit Bash, Internet (IPv4) und den GitHub-Repos von `github_owner`.
  Lokales Netz (HA, Paperless, Router, andere Add-ons) und IPv6 per Firewall gesperrt
  (`EGRESS=internet`), DNS-Antworten mit privaten Adressen verworfen
- GitHub-Proxy als eigener Nutzer `gitproxy`: haelt den Token, laesst Pushes nur auf `claude/*`
  und nie Tags durch, REST-API nur lesen, Pull Request und Kommentar anlegen. Kein Merge, kein
  Workflow-Start. Austausch-Repo (`austausch_repo`, Standard `private-data`): alle Branches und
  Pakete als Release `paket-*`
- Pakete wie beim Hausmeister: derselbe MCP-Server `ablage` (`paket_erstellen`, `paket_hochladen`),
  Ordner `ausgang/`, Releases `paket-*` mit 30 Tagen Haltezeit. Der Upload laeuft ueber den Proxy,
  der Server bekommt nur einen Platzhalter statt des Tokens
- Werkzeugordner `/data/architekt/.werkzeuge` (persistent, nicht im Backup) mit vorbereiteten
  Pfaden fuer Flutter, Android-SDK, JDK, npm -g
- claude.ai-Connectoren (Gmail, Drive, Kalender) abgeschaltet; ohne diese Einstellung startet der
  Agent nicht
