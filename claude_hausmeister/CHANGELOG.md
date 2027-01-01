# Changelog

## 0.6.7
🔴 **Sicherheits-Check: nicht freigegeben** – 1 Aenderung(en) koennten einen Baustein des Sicherheitskonzepts entfernen; 17 Fehlerbehebung(en) daran

- Claude Code 2.1.331 -> 2.1.352 (automatisches Update, Stable-Kanal). Rechte, Managed Settings und
  Rollenanweisung der Add-ons unveraendert. Auszug aus dem Changelog von Claude Code (englisch):

**Entfernt womoeglich einen Baustein des Sicherheitskonzepts**
- [Deny-Regeln] Removed auto mode's one-time question before its first read outside the working directories; `permissions.blockReadsOutsideWorkingDirectories` still blocks such reads

**Beruehrt das Sicherheitskonzept – bitte lesen**
- [Deny-Regeln] Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`
- [Updater/Konfig] Added a warning at startup when `CLAUDE_CONFIG_DIR` starts with `~`: it isn't expanded, so each project gets its own config folder
- [MCP-Konfiguration] Improved `/mcp` to list a project's `.mcp.json` servers that are pending approval or were rejected, with what to do about each
- [Auto Mode (nicht gesperrt)] Changed auto mode to block a recursive delete that its safety check flags even if an ask rule covers it, where you can allow a blocked command; the rule's prompt opens once you allow a retry
- [Auto Mode (nicht gesperrt)] Improved auto mode, when connected to Anthropic directly, to also ask you about a command it blocked in a subagent, once the subagent has finished
- [Auto Mode (nicht gesperrt)] Changed Claude's `git status`, `diff` and `log` to ask first, except in auto mode, where you trust only a folder inside the repository; trust its top folder, or use `--add-dir ~` if it's your home
- [Auto Mode (nicht gesperrt)] Improved the prompt after auto mode blocks a command: commands with pipes or `&&` can now be allowed for the session, not just once
- [Auto Mode (nicht gesperrt)] Added a prompt to allow an action that auto mode blocked, shown when Claude stops without it. For a command in the terminal, press `ctrl+x y` to always allow it or `ctrl+x o` to allow it once
- [Managed Settings] Added company sign-in through device management: set `inferenceIdpOidc` and `ANTHROPIC_BASE_URL` in managed settings, and people sign in through your identity provider with no `apiKeyHelper` script
- [Updater/Konfig] Changed (breaking) `CLAUDE_CONFIG_DIR`: when it's set, `~/.claude` instructions stop loading. To keep them, add `@~/.claude/CLAUDE.md` to its `CLAUDE.md` and link its `rules` to `~/.claude/rules`
- [Auto Mode (nicht gesperrt)] Changed auto mode to check Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run
- [Managed Settings] Added `permissions.webFetchAllowRulesSkipAsk` to managed settings: Claude then fetches the sites that you allow without asking, even if a rule makes it ask about all others
- [Managed Settings] Improved managed settings: turning auto mode off for your organization now also applies to running sessions, soon after they next enter auto mode
- [Auto Mode (nicht gesperrt)] Changed auto mode to tell Claude to stop only the programs it started, unless you ask it to stop another
- [Managed Settings] Added `lockedEffortLevel` to managed settings, so admins can lock the effort level for their organization
- [Auto Mode (nicht gesperrt)] Changed auto mode to block browser and simulator actions from MCP servers, such as Playwright clicks, when its safety check flags them, even if a rule allows them
- [Auto Mode (nicht gesperrt)] Improved switching to auto mode during a reply when connected to Anthropic directly: fewer of its remaining edits and commands ask for approval
- [Managed Settings] Changed the question about your organization's managed settings at startup to open on "No, exit Claude Code"
- [Auto Mode (nicht gesperrt)] Changed `claude -p` and SDK runs to end with `is_error: true` and exit 1 when auto mode could not check an action; set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` to opt out
- [MCP-Konfiguration] Changed `allowedMcpServers` to no longer block Claude Code's own Artifacts server; `deniedMcpServers` and your organization's Artifacts setting still do
- … und 4 weitere

**Neu bei Remote Control (Bedienung aus der App)**
- Changed subscriptions to events from MCP servers to no longer end after 30 minutes in Remote Control, VS Code and Claude Desktop sessions
- Changed the folder trust question in `claude remote-control` and `claude ultrareview` to a menu that starts on No
- Improved Remote Control and cloud sessions on desktop and web: they now show how far the branch is behind its base, and when its pull request has new commits to pull
- Changed diff views in sandboxed, cloud and Remote Control sessions to show no content for files that the repository's own git filters change, such as notebooks under `nbstripout`
- Changed `/remote-control <message>` to turn Remote Control on and send the message to Claude; to name the session, use `/rename`. `/remote-control off` now turns it off
- Changed `claude remote-control --only-plugins claude-science`: root can use it with `--dangerously-skip-sandbox`, it asks about GPUs where there's a job scheduler, and most updates don't make it ask
- [Remote Control] Added the Fast mode switch to the model menu at claude.ai/code, shown in sessions where fast mode is available (requires Claude Code v2.1.340 or later)
- [Remote Control] Added "Compare against" to a session's Changes pane at claude.ai/code, to compare its pushed commits with another GitHub branch
- … und 10 weitere

**Fehlerbehebungen am Sicherheitskonzept**
- [Managed Settings] Fixed built-in tool calls being refused when a `PreToolUse` hook in managed settings returned `updatedInput` with a field the tool doesn't have
- [Managed Settings] Fixed server-managed `autoCompactWindow` being ignored in sessions that start without cached managed settings; running sessions now also follow changes to a managed window
- [Auto Mode (nicht gesperrt)] Fixed Claude not seeing why a command was flagged after you answer No to a dangerous `rm`, or to auto mode's prompt after repeated blocks, on Opus 5.5 and later models
- [Deny-Regeln] Fixed Bash commands over 10,000 characters being blocked or asked about because a quoted heredoc, such as a commit message, mentions a command in your `deny` or `ask` rules (regression in 2.1.347)
- [Deny-Regeln] Fixed auto mode and plan mode asking about ordinary shell commands when `permissions.blockReadsOutsideWorkingDirectories` is on. Auto mode's classifier now decides; `Read` still refuses outside files
- [Projekt-Settings] Fixed skills and agents not loading from trusted folders listed in `permissions.additionalDirectories` in `.claude/settings.local.json`
- [Auto Mode (nicht gesperrt)] Fixed auto mode refusing Claude's first edit to common project files, such as `package.json`, just because your `PreToolUse` or `PermissionRequest` hooks mention them (regression in 2.1.346)
- [Auto Mode (nicht gesperrt)] Fixed auto mode refusing some Bash commands that delete nothing as dangerous removals
- … und 9 weitere

Der Sicherheits-Check gleicht die Release Notes per Stichwort mit den Bausteinen des Konzepts ab
(Managed Settings, Deny-Regeln, Freigabe-Modus, Hooks, MCP, Projekt-Settings, Remote Control,
Updater, Werkzeuge) – er liest keinen Code. [Vollstaendiger Changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

## 0.6.6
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

## 0.6.5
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

## 0.6.4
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

## 0.6.3
- **Login-Seite im HA-Seitenmenue:** Ist `setup_terminal` aus, zeigt die Web-UI (Seitenmenue
  „Hausmeister“, auch in der HA-App) den Zustand des Dienstes und erneuert den Claude-Login ohne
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

## 0.6.2
- **claude.ai-Connectoren aus** (Gmail, Google Drive, Google Kalender des Pro-Kontos): Sie koennen
  ueber den Login geladen werden (ob `managed-mcp.json` sie erfasst, ist nicht belegt) und haetten
  dem Agenten Mails und Dateien geliefert, die er nicht braucht (beim Archivar: fremde Inhalte + sensible Daten neben Paperless).
  Sicherheitsrelevant: `ENABLE_CLAUDEAI_MCP_SERVERS=false` in Managed Settings und Umgebung, dazu
  Deny fuer `mcp__claude_ai_Gmail/Google_Drive/Google_Calendar`. run.sh startet den Agenten nur,
  wenn die Sperre in den Managed Settings steht (fail closed)
- Gemeinsame Dateien fuer die neue Rolle Architekt, ohne Aenderung fuer dieses Add-on:
  `firewall.sh` kennt `EGRESS=internet` aus `role.env` (hier nicht gesetzt, also weiter
  Allowlist), `run.sh` startet optionale Hintergrunddienste (`role_start`); das Bash-Verbot bleibt
  Startbedingung

## 0.6.1
- `paket_erstellen` nennt als naechsten Schritt `paket_hochladen`, wenn das Hochladen eingerichtet
  ist (vorher immer `SendUserFile`, das in normalen Sitzungen ablehnt); sonst wie bisher `SendUserFile`
- Mehr als 20 Teile: `paket_erstellen` sagt, in wie vielen Aufrufen hochzuladen ist, statt dass
  `paket_hochladen` am Limit scheitert; Rollenanweisung entsprechend ergaenzt
- Kommentar in role.sh berichtigt: Der GitHub-Token steht in der Umgebung aller Prozesse als agent,
  nutzbar ist er nur fuer den Ablage-Server (kein Bash, kein Read auf /proc). Keine Aenderung der Rechte

## 0.6.0
- Neues Werkzeug `paket_hochladen` (MCP-Server `ablage`): laedt Pakete als Anhang eines Releases in
  ein **privates** GitHub-Repo und liefert den Link fuer den Chat – die Claude-App nimmt in normalen
  Sitzungen keine Dateien an. Kein Commit, keine Git-Historie; Releases `paket-*` werden nach
  30 Tagen geloescht. Neue Optionen `ablage_github_repo`, `ablage_github_token` (leer = aus)
- Sicherheitsrelevant: (1) Managed Settings: `paket_hochladen` immer mit Freigabe (`ask`), ohne
  Repo/Token verboten. (2) Firewall: `github.com` nur frei, wenn Repo und Token gesetzt sind
  (neu: `ALLOW_DOMAINS_EXTRA` in run.sh/firewall.sh, nur schlichte Domainnamen). (3) MCP: einziger
  Netzzugriff des Servers ist `ghRequest`, nur zu api/uploads.github.com, ohne Weiterleitungen,
  Token aus allen Meldungen entfernt. Das Werkzeug prueft vor jedem Upload, dass das Repo privat
  ist, laedt nur Dateien aus `ha/` und `ausgang/` (keine Symlinks) und raeumt halbe Releases
  wieder ab. Begruendung: Der Hausmeister bekommt damit einen zweiten Weg nach aussen (neben HA),
  begrenzt auf ein Repo von Markus, mit Freigabe je Upload. Ein Token mit nur „Contents“ kann
  Sichtbarkeit und Mitglieder nicht aendern
- Pakete sind jetzt standardmaessig **ein ZIP** (vorher Markdown): mehrere Dateien immer als ein
  ZIP statt einzeln. Ist das Ergebnis nur eine Datei, geht sie direkt raus, ohne ZIP (auch das
  Werkzeug packt eine einzelne Datei dann nicht). Markdown-Paket nur auf ausdruecklichen Wunsch
- ZIP: eine einzelne Datei, die auch gepackt nicht in einen Teil passt, wird in Stuecke
  (`.stueck001`, ...) geteilt statt abgelehnt; `LIESMICH.md` erklaert das Zusammensetzen
- `SendUserFile` stellt Dateien nur in Projekt-Threads zu (Ablage in der Library des Projekts).
  In einer normalen Remote-Control-Sitzung lehnt es ab („not on a project thread“). Deshalb
  `paket_hochladen` als Standardweg; `SendUserFile` nur noch als Rueckfall

## 0.5.0
- Neuer Ordner `ausgang/` fuer Ergebnisse (Berichte, Tabellen, Diagnosen), Dateien aelter als
  30 Tage werden beim Start geloescht
- Neues Werkzeug `paket_erstellen` (eigener MCP-Server `ablage`, ohne Netz): fasst mehrere Dateien
  zu einer Markdown-Datei oder einem ZIP zusammen und teilt sie in Teile, wenn eine Groesse
  (Standard 10 MB, hoechstens 25 MB) ueberschritten wird. Der Hausmeister schickt alle Teile in
  einem Schritt per `SendUserFile` in die App – zum Herunterladen oder Weitergeben, z. B. an eine
  Cloud-Sitzung
- Auftrag „Diagnosepaket“ in der Rollenanweisung, mit Schwaerzen persoenlicher Daten
- Sicherheitsrelevant (Managed Settings/MCP): `paket_erstellen` und Schreiben in `ausgang/` ohne
  Rueckfrage. Begruendung: kein Netz, liest nur regulaere Dateien unter `ha/` und `ausgang/`
  (keine Symlinks, Pruefung auf dem echten Pfad), schreibt nur neue Dateien nach
  `ausgang/pakete/`. Empfaenger ist ueber `SendUserFile` nur die eigene App

## 0.4.2
- Firewall `enforce` unter HAOS repariert: Docker leitet DNS-Anfragen ueber seinen eingebauten
  Resolver aus dem Container-Netz heraus an den HA-DNS weiter; diese Anfragen (als root) blockierte
  die Firewall, Folge: `getaddrinfo EAI_AGAIN api.anthropic.com`. Sicherheitsrelevant: root darf
  DNS jetzt an jeden Server schicken. Der Agent (UID 1000) bleibt auf dnsmasq beschraenkt, das
  unter `enforce` nur erlaubte Namen aufloest – der DNS-Kanal bleibt fuer ihn geschlossen.
  Neuer CI-Test `.github/workflows/firewall-test.yml` stellt den HAOS-Fall nach
- Bis zu 5 gleichzeitige Sitzungen (vorher 3), je offene Sitzung rund 180 MB RAM

## 0.4.1
- Add-on-Log aufgeraeumt: Die Statusanzeige von `claude remote-control` wurde alle paar Sekunden
  neu gezeichnet (zehntausende Zeilen pro Stunde). Jetzt ohne Steuerzeichen, Verbindung und
  Kapazitaet nur bei Aenderung, Sitzungen und Hinweise einmal, jeweils mit Zeit und Praefix `rc:`.
  Nur Ausgabe, keine Rechteaenderung

## 0.4.0
- Claude Code 2.1.273 -> 2.1.292 (Stable-Kanal): bringt Claude Opus 5.5 (ab 2.1.280) in die
  Modellauswahl der Claude-App. Managed Settings unveraendert
- Arbeitsordner `/data/workspace` -> `/data/hausmeister`, damit der Agent in der Claude-App am
  Ordnernamen erkennbar ist. Der alte Ordner (inkl. `ha/backup/`) wird beim ersten Start
  verschoben und der Trust-Eintrag uebernommen – keine neue Einrichtung noetig. Pfade in
  Managed Settings, MCP-Konfiguration und Rollenanweisung entsprechend angepasst (gleiche Rechte)

Auszug aus dem Changelog von Claude Code 2.1.274 bis 2.1.292 (englisch):

**Neue Modelle**
- Added Claude Sonnet 5.5 (`claude-sonnet-5-5`), now the default Sonnet model on the Anthropic API — 1M context, $2/$10 per Mtok with $0.20/Mtok cache reads
- Added Claude Opus 5.5 (`claude-opus-5-5`), now the default Opus model — 1M context, $4/$20 per Mtok with $0.20/Mtok cache reads

**Neu bei Remote Control (Bedienung aus der App)**
- Improved Remote Control's recovery from an expired server credential: sessions stay connected during renewal and are kept if it gives up after a server outage
- Improved delivery of files Claude sends from cloud sessions and Remote Control: an upload that fails on a timeout, a network error or a 502, 503 or 504 is now retried once
- Improved the explanation Claude gives when the server refuses a file it sends from a Remote Control or cloud session, such as an oversized image
- Improved Remote Control: a `/btw` side question asked of a session hosted by an app such as Claude Desktop now sees the turn in progress, not only the last finished one
- Changed `/claude-api` so it can no longer be run from Remote Control clients
- Improved `claude remote-control`: in a folder you haven't trusted yet, it now asks for workspace trust on the terminal instead of exiting
- Changed `/recap` to decline with a short notice when it arrives relayed from a chat thread (your own included) or from a routine or webhook; typed in the terminal, the Claude apps, Remote Control, `-p` or an SDK host, it runs as before
- Improved the `/plugin` plugin and marketplace details menus and the `/remote-control` already-connected menu: they now support Home/End and clicking a row
- … und 2 weitere

**Sicherheit und Rechte**
- Security: Fixed PreToolUse hook approvals and auto mode bypassing the permission prompt for file reads from network (UNC) paths
- Fixed a spurious "could not be examined" note for @-words that name no file when a Read deny rule is set and the working directory is under a symlink
- Added a warning when a managed settings file is a link to a file outside the managed settings folder
- Added a /status and doctor warning when managed settings ignore user-configured sandbox allowRead paths or allowed domains
- Fixed a project `CLAUDE.md`, rule or `AGENTS.md` symlinked outside the working directories loading under `permissions.blockReadsOutsideWorkingDirectories` or a `Read` deny rule
- Fixed Read deny rules not applying to image paths pasted or dragged into the prompt, or to file names listed for an @-mentioned folder
- Fixed slow or failed startup since 2.1.285 under SDK hosts such as the VS Code extension when managed settings deny reads of many paths on a slow filesystem (notably Windows drives under WSL)
- Fixed Bash permission checks not applying Read deny rules or the outside-directory read block to a wildcard in some option values of read-only commands
- … und 11 weitere

Dazu 1563 weitere Aenderungen, vor allem Fehlerbehebungen sowie Terminal, IDE und andere
Plattformen: [vollstaendiger Changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

## 0.3.2
- Dateien in der App anzeigen: Auf Wunsch schickt der Hausmeister Dateien aus
  `/data/workspace/ha/` mit dem Claude-Code-Werkzeug `SendUserFile` in den Chat. Nur
  Rollenanweisung, keine Rechteaenderung

## 0.3.1
- Gemeinsame Dateien mit dem Archivar (run.sh, agent-common.sh, agent-setup, agent-shell,
  firewall.sh, firewall-status); Rollenspezifisches in `opt/agent/role.sh` und `role.env`.
  `tools/check-common.sh` prueft, dass die Kopien identisch sind. Verhalten unveraendert, ausser:
- Start bricht ab (fail closed), wenn die Managed Settings nicht erzeugt werden konnten
- `/data/options.json` nur noch fuer root lesbar
- firewall.sh prueft interne Ziele streng auf `host:port` und meldet nicht aufloesbare Ziele,
  statt still abzubrechen

## 0.3.0
- Neue Option `ha_write` (Standard: aus). Aus = der Hausmeister kann Home Assistant nur lesen:
  `ha_write` wird in den Managed Settings verboten und vom MCP-Server abgelehnt.
  Die Option verwaltet der Supervisor – der Agent kann sie nicht aendern.
- Managed Settings werden bei jedem Start aus `/opt/agent/managed-settings.json` erzeugt

## 0.2.0
- ha-mcp ersetzt durch eigenen MCP-Server `rootfs/opt/agent-mcp/homeassistant.mjs` (ohne Abhaengigkeiten)
  - `ha_read`: WebSocket-Befehle aus einer Lese-Liste und REST-GET, ohne Rueckfrage
  - `ha_write`: Dashboards, Automationen, Helfer, Entity-Registry, Services – immer mit Rueckfrage,
    vorher automatische Sicherung unter `ha/backup/`
  - gesperrt: Auth, Integrationen, Supervisor/Add-ons, Backups, Services `hassio.*`/`backup.*`
  - grosse Antworten und Arbeitskopien als Dateien unter `/data/workspace/ha/`
- Rollenbeschreibung (CLAUDE.md) mit HA-Arbeitsweise

## 0.1.1
- Einrichtung wiederholt Schritt 1, bis Ordner-Vertrauen und Login gespeichert sind; Statuszeile
- Claude Code fest auf 2.1.273 gepinnt (bisher Kanal `stable`)

## 0.1.0
- Erste Version: Claude Code als Remote-Control-Server mit Neustart-Schleife
- Home Assistant per ha-mcp 0.1.6 (stdio, ueber den Supervisor-Proxy), fest in
  `/etc/claude-code/managed-mcp.json`
- Managed Settings: Bash, WebFetch, WebSearch gesperrt; Config-Pfade und Workspace-Settings
  nicht editierbar; nur Managed Hooks
- Egress-Firewall mit nftables + dnsmasq (off/learn/enforce), in `enforce` auch DNS gefiltert
- Einrichtungs-Terminal per Ingress (ttyd), nur bei `setup_terminal: true`
