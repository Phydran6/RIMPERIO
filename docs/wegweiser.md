# Wegweiser

Jeder Link, den man beim Arbeiten mit und an RIMPERIO braucht – an einer Stelle.

← [Übersicht](../README.md) · [Architektur](architektur.md) · [Komponenten](komponenten.md)

---

## Die drei Repos

| Repo | Code | Issues | Pull Requests | Commits | Releases |
|---|---|---|---|---|---|
| **RIMPERIO-Server** | [→](https://github.com/Phydran6/RIMPERIO-Server) | [→](https://github.com/Phydran6/RIMPERIO-Server/issues) | [→](https://github.com/Phydran6/RIMPERIO-Server/pulls) | [→](https://github.com/Phydran6/RIMPERIO-Server/commits/main) | [→](https://github.com/Phydran6/RIMPERIO-Server/releases) |
| **RIMPERIO-MGMT und -MDM** | [→](https://github.com/Phydran6/RIMPERIO-App) | [→](https://github.com/Phydran6/RIMPERIO-App/issues) | [→](https://github.com/Phydran6/RIMPERIO-App/pulls) | [→](https://github.com/Phydran6/RIMPERIO-App/commits/main) | [→](https://github.com/Phydran6/RIMPERIO-App/releases) |
| **RIMPERIO** *(hier)* | [→](https://github.com/Phydran6/RIMPERIO) | [→](https://github.com/Phydran6/RIMPERIO/issues) | [→](https://github.com/Phydran6/RIMPERIO/pulls) | [→](https://github.com/Phydran6/RIMPERIO/commits/main) | keine |

**Neueste Dateien:** [Agent für Windows und Linux](https://github.com/Phydran6/RIMPERIO-Server/releases/latest)
· [App (APK/AAB)](https://github.com/Phydran6/RIMPERIO-App/releases/latest)

---

## Server – Handbuch nach Aufgabe

Dieselben Seiten zeigt RIMPERIO selbst unter *Hilfe → Handbuch*.

| Ich will … | Link |
|---|---|
| alle Dokumente nach Aufgabe | [docs/README.md](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/README.md) |
| installieren, Hardware-Bedarf, Zusatzdienste | [Installation](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/install/README.md) |
| als Appliance aus dem ISO aufsetzen | [Appliance-ISO](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/install/iso.md) |
| aktualisieren, Kanal wählen, zurückfallen | [Updates](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/updates/README.md) · [DB-Updates](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/updates/db-updates.md) |
| täglich damit arbeiten (Logs, Konsole, Container, Anmeldung) | [Betrieb](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/operate/README.md) |
| sichern und zurückspielen | [Sicherung](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/backup/README.md) · [Backup-Aufträge](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/backup/jobs.md) · [HiDrive](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/backup/hidrive.md) · [Cloud-Orte](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/backup/cloud.md) |
| wissen, wie RIMPERIO abgesichert ist | [Rechte des Servers](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/hostd.md) · [Container-Isolation](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/userns.md) · [Terminal im Browser](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/terminal.md) · [OpenBao](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/openbao.md) |
| mehrere Kunden betreuen | [Mandanten](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/tenants/README.md) |
| zwei Server als Cluster betreiben | [Cluster](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/cluster/README.md) · [Konzept und Stand](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/concept/iso-cluster.md) |
| Lizenz und Abrechnung je Gerät | [Lizenz &amp; Abrechnung](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/license/README.md) · [Lizenzen ausstellen](https://github.com/Phydran6/RIMPERIO-Server/blob/main/licensing/README.md) |
| Webhooks, Vaultwarden, KI, Analyse-Chat, Mail, Open WebUI | [Integrationen](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/integrations/README.md) |
| mehrere KIs, KI je Bereich, Ausweichen (z. B. auf Ollama) | [Mehrere KIs zugleich](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/integrations/README.md#mehrere-kis-zugleich-und-ausweichen) · [Claude über das Abo](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/integrations/README.md#claude-über-das-abo-ohne-api-guthaben) |
| die API ansprechen | [API](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/api/README.md) |
| wissen, was sich geändert hat | [Release-Verlauf](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/changelog/releases.md) · [Changelog je Bereich](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/changelog/README.md) |

## Server – Fernwartung

| Thema | Link |
|---|---|
| Überblick: Rechner anbinden, Befehle, Skripte, Checks | [Fernwartung](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/README.md) |
| Patchmanagement | [Patchen](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/patching.md) |
| Agent per Active Directory verteilen | [GPO](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/active-directory.md) |
| Hypervisoren (Proxmox, VMware, Hyper-V) | [Hypervisor-Überwachung](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/hypervisor.md) |
| RAID, Hardware, Schwachstellen | [RAID](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/raid.md) · [Hardware](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/hardware.md) · [Schwachstellen](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/vulns.md) |
| NAS, Raspberry Pi | [NAS und Spezialsysteme](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/nas.md) |
| iPhone, iPad, Android (MDM) | [Mobilgeräte](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/mdm/README.md) |
| Einstellungen eines Android-Handys steuern | [Einstellungen steuern](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/mdm/README.md#einstellungen-steuern-android) |
| Handy sichern, neues Handy | [Sicherungen](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/mdm/README.md#sicherungen-family) · [Neues Handy](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/mdm/README.md#neues-handy) |
| Kindersicherung | [Kindersicherung (Family)](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/family/README.md) |
| FRITZ!Box, Internetleitung, SNMP | [FRITZ!Box](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/fritzbox.md) · [Provider-Check](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/provider-check.md) · [SNMP](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/snmp.md) |

## Server – in den Code springen

| Was | Datei |
|---|---|
| Installations-Assistent · Installer | [`server/setup.sh`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/setup.sh) · [`install.sh`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/install.sh) |
| Compose-Stack | [`docker-compose.yml`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docker-compose.yml) · [`server/deploy/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/deploy) |
| Backend-Einstieg | [`server/backend/app/main.py`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/backend/app/main.py) |
| Datenmodelle | [`server/backend/app/models.py`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/backend/app/models.py) |
| API-Routen | [`server/backend/app/routes/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/backend/app/routes) |
| Agent-Schnittstelle (Check-in, Tunnel) | [`server/backend/app/routes/rmm.py`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/backend/app/routes/rmm.py) |
| App-Schnittstelle (`/api/app`) | [`server/backend/app/routes/mobile.py`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/backend/app/routes/mobile.py) |
| Oberfläche | [`server/frontend/src/views/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/frontend/src/views) |
| Syslog-Empfänger | [`server/syslog/syslog_server.py`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/syslog/syslog_server.py) |
| Agent (Go) | [`agent/cmd/rimperio-agent/main.go`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/agent/cmd/rimperio-agent/main.go) · [`agent/internal/core/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/agent/internal/core) |
| Agent: Patchen · Checks · Tunnel | [`patch.go`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/agent/internal/core/patch.go) · [`checks.go`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/agent/internal/core/checks.go) · [`tunnel.go`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/agent/internal/core/tunnel.go) |
| Installer &amp; Signatur | [`agent/installer/README.md`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/agent/installer/README.md) |
| Host-Helfer · OpenBao · Socket Proxy | [`agent/internal/hostd/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/agent/internal/hostd) · [`server/openbao/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/openbao) · [`server/docker-proxy/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/docker-proxy) |
| KI (Verbindungen, Ausweichen) | [`server/backend/app/ai.py`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/backend/app/ai.py) |
| Appliance-ISO · Cluster | [`server/iso/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/iso) · [`server/cluster/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/cluster) |
| n8n-Workflows | [`server/n8n/README.md`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/n8n/README.md) |
| Prüfungen und Version | [`scripts/check.sh`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/scripts/check.sh) · [`scripts/version.sh`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/scripts/version.sh) |
| CI | [Actions](https://github.com/Phydran6/RIMPERIO-Server/actions) · [`.github/workflows/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/.github/workflows) |

## App

| Was | Datei |
|---|---|
| README (alle Bereiche, Bauen, Play Store) | [README.md](https://github.com/Phydran6/RIMPERIO-App#readme) |
| App-Einstieg | [`lib/main.dart`](https://github.com/Phydran6/RIMPERIO-App/blob/main/lib/main.dart) |
| Schnittstelle zum Server | [`lib/core/api.dart`](https://github.com/Phydran6/RIMPERIO-App/blob/main/lib/core/api.dart) |
| Seiten | [`lib/screens/`](https://github.com/Phydran6/RIMPERIO-App/tree/main/lib/screens) |
| Plattform-Ordner erzeugen | [`scripts/setup_platforms.sh`](https://github.com/Phydran6/RIMPERIO-App/blob/main/scripts/setup_platforms.sh) |
| Play Store · Datenschutz | [PLAY-STORE.md](https://github.com/Phydran6/RIMPERIO-App/blob/main/docs/PLAY-STORE.md) · [DATENSCHUTZ.md](https://github.com/Phydran6/RIMPERIO-App/blob/main/docs/DATENSCHUTZ.md) |
| CI | [Actions](https://github.com/Phydran6/RIMPERIO-App/actions) · [`.github/workflows/ci.yml`](https://github.com/Phydran6/RIMPERIO-App/blob/main/.github/workflows/ci.yml) |

---

## Alle offenen Punkte

- [offene Issues in allen drei Repos](https://github.com/search?q=repo%3APhydran6%2FRIMPERIO-Server+repo%3APhydran6%2FRIMPERIO-App+repo%3APhydran6%2FRIMPERIO+is%3Aissue+is%3Aopen&type=issues)
- [offene Pull Requests in allen drei Repos](https://github.com/search?q=repo%3APhydran6%2FRIMPERIO-Server+repo%3APhydran6%2FRIMPERIO-App+repo%3APhydran6%2FRIMPERIO+is%3Apr+is%3Aopen&type=pullrequests)

---

## Weiter

- [Architektur](architektur.md)
- [Komponenten](komponenten.md)
