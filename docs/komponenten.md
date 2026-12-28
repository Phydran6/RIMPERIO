# Komponenten

Was in welchem Repo steckt, womit es gebaut ist und wo man hineinspringt.

← [Übersicht](../README.md) · [Architektur](architektur.md) · [Wegweiser](wegweiser.md)

---

## 🖥️ RIMPERIO-Server

> Der Kern. Sammelt Logs, nimmt Agents an, überwacht, patcht, sichert, zeigt
> alles im Browser und hält sich selbst aktuell. Enthält auch den Agent.

**[github.com/Phydran6/RIMPERIO-Server](https://github.com/Phydran6/RIMPERIO-Server)**
· [![Release](https://img.shields.io/github/v/release/Phydran6/RIMPERIO-Server?label=Release)](https://github.com/Phydran6/RIMPERIO-Server/releases/latest)

| | |
|---|---|
| **Technik** | Docker Compose, FastAPI (Python), Vue 3 + Tailwind, PostgreSQL 17, Caddy 2, guacd, OpenBao, Docker Socket Proxy; Agent und Host-Helfer in Go |
| **Installation** | Assistent `server/setup.sh` oder direkt `install.sh` – je ein Einzeiler; alternativ Appliance-ISO |
| **Betrieb** | alles im Browser – Updates, Sicherung, Container, Konsole (SSH als normaler Benutzer), Handbuch (*Hilfe → Handbuch*) |
| **Version** | Semantic Versioning, Maßstab ist die Datei [`VERSION`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/VERSION); Release automatisch beim Merge auf `main` |
| **Lizenz** | MIT; Server lizenzfrei (Community), optional Lizenz und Abrechnung je Gerät |

### Verzeichnisse

| Verzeichnis | Inhalt |
|---|---|
| [`server/backend/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/backend) | FastAPI: API, Anmeldung, Logs, RMM, Patchmanagement, Backup, Hypervisoren, NAS, FRITZ!Box, KI, Mail, Autopilot; KI mit mehreren Verbindungen, Auswahl je Bereich und Ausweichen |
| [`server/frontend/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/frontend) | Vue 3: Weboberfläche, Sprachen (Deutsch/Englisch), Handbuch |
| [`server/syslog/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/syslog) | Syslog-Empfänger UDP/TCP 514 |
| [`server/db/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/db) · [`server/caddy/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/caddy) · [`server/deploy/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/deploy) | Schema und Migration, Reverse Proxy, Compose-Varianten (externe DB, gehärtet, Zusatzdienste, Cluster) |
| [`server/openbao/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/openbao) · [`server/docker-proxy/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/docker-proxy) | Tresor für Zugangsdaten, Socket Proxy mit Regeln für Docker |
| [`server/install/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/install) · [`server/setup.sh`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/setup.sh) | Systemprüfung und Installations-Assistent |
| [`server/iso/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/iso) | Appliance-ISO: Ubuntu Server LTS mit Autoinstall, Bau und QEMU-Test |
| [`server/cluster/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/cluster) | Zwei-Knoten-Cluster: Peer, Failover, Abgleich |
| [`server/n8n/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/n8n) | fertige n8n-Workflows (Telegram, Analyse-Chat, KI) |
| [`agent/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/agent) | Go-Agent `rimperio-agent` und Windows-Tray `rimperio-tray` – Windows, Linux (amd64/arm64/armv7/armv6), Synology-Paket |
| [`agent/cmd/rimperio-hostd/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/agent/cmd/rimperio-hostd) · [`agent/internal/hostd/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/agent/internal/hostd) | Host-Helfer `rimperio-hostd`: feste Aktionsliste, Terminal-Zertifikate, OpenBao entsperren |
| [`agent/installer/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/agent/installer) | `.exe`/`.msi` bauen und über SignPath signieren, Linux-Installer |
| [`agent/logship/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/agent/logship) | reine Log-Agents für Linux und Windows |
| [`licensing/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/licensing) | Lizenzen über ein GitHub-Repository ausstellen und widerrufen |
| [`scripts/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/scripts) | `check.sh` (alle Prüfungen lokal), `version.sh`, `handbook.sh` |
| [`docs/`](https://github.com/Phydran6/RIMPERIO-Server/tree/main/docs) | Handbuch nach Aufgaben – dieselben Seiten zeigt RIMPERIO unter *Hilfe → Handbuch* |

### Workflows

| Workflow | Wann | Was |
|---|---|---|
| `ci.yml` | jeder PR, Push auf `main` | Version, Backend, Agent, Cluster, ISO-Skripte, Frontend, MSI, Sicherheit (Compose-Regeln, Proxy, Trivy) |
| `smoke.yml` | jeder PR, Push auf `main` | kompletter Stack einmal hochfahren – mit userns-remap, Host-Helfer, OpenBao und Ausbruchsversuchen |
| `auto-release.yml` | geänderte `VERSION` auf `main` | Tag `v<Version>` und Release |
| `agent-release.yml` | Tag `v*` | Agent bauen, signieren, ans Release hängen |
| `iso-release.yml` | Tag `v*`, PRs an `server/iso/` | ISO bauen und in QEMU testweise installieren |
| `dependabot-release.yml` | nach grüner CI | Release für gemergte Abhängigkeits-Updates |

---

## 📱 RIMPERIO-MGMT und RIMPERIO-MDM

> **RIMPERIO-MGMT:** die eigene Instanz am Handy – **nativ**, keine WebView. Spricht nur mit dem
> eigenen Server; kein Tracking, keine Werbung.
>
> **RIMPERIO-MDM:** läuft auf Android-Geräten, die der Server verwaltet; er verteilt sie selbst.
> Beide liegen in einem Repo und haben eigene Versionen und Releases.

**[github.com/Phydran6/RIMPERIO-App](https://github.com/Phydran6/RIMPERIO-App)**
· [![Release](https://img.shields.io/github/v/release/Phydran6/RIMPERIO-App?label=Release)](https://github.com/Phydran6/RIMPERIO-App/releases/latest)

| | |
|---|---|
| **Technik** | Flutter / Dart – Android und iOS aus einer Quelle |
| **Schnittstelle** | `/api/app/*` des Servers; fragt `capabilities` ab und zeigt bei älteren Servern den Hinweis auf ein Update |
| **Navigation** | Übersicht · Geräte · Meldungen · Mehr |
| **Anmeldung** | QR-Code aus der Weboberfläche, Benutzer/Passwort mit Zweitfaktor oder Microsoft 365; Biometrie zum Entsperren |
| **Herunterladen** | APK (Universal und je Prozessortyp) und AAB im [Release](https://github.com/Phydran6/RIMPERIO-App/releases/latest); die App aktualisiert sich selbst |
| **Version** | Semantic Versioning aus `pubspec.yaml`; Release automatisch beim Push auf `main` |

### Was die App kann

| | |
|---|---|
| **Geräte** | Rechnerseite mit Zustand und Last, **Live-Shell** (echtes Terminal), **RDP mit der Microsoft „Windows App“ durch den Agent-Tunnel – ohne VPN**, Agent aktualisieren |
| **Meldungen** | Benachrichtigungen; Antippen führt direkt zum betroffenen System; Alarme quittieren |
| **Analyse-Chat** | „Was ist los?“ – der Server prüft Logs, Alarme und Checks selbst; „automatisch“ oder eine bestimmte KI wählen, Hinweis, wer geantwortet hat |
| **Logs** | ansehen, suchen, Themenbereiche, Rauschen und Sperrregeln, „KI erklärt“ |
| **Updates &amp; Freigaben** | freigeben/ablehnen, installieren, Läufe, Zurückrollen, Snapshots aufräumen, Systemliste, DB-Updates |
| **Proxmox &amp; Hypervisoren** | Proxmox komplett verwalten (Gäste, Snapshots, Sicherungen, Migrieren, Klonen, Knoten patchen); Überwachung von Proxmox, VMware und Hyper-V |
| **NAS &amp; FRITZ!Box** | Zustand, Updates, Container, Shell; FRITZ!Box-Oberfläche, Protokolle, Einstellungen, Sicherung |
| **Mobilgeräte** | Zustand, Verstöße, sperren, Verloren-Modus, zurücksetzen, Freigaben, Geräte per E-Mail oder QR-Code hinzufügen, Einstellungen eines Android-Handys ändern; Family: Handys sichern, zurückholen, auf ein neues Handy umziehen |
| **Kindersicherung** | Pause, mehr Zeit, Wünsche und Regeln der Kinder |
| **Backup** | ein Auftrag je System mit mehreren Orten, Jetzt sichern, bearbeiten, Stand je Ort, Probe-Wiederherstellung |
| **Server** | Version, Update, Autopilot-Freigaben, Zusatzdienste aktualisieren, Dienste-Status, Mandant umschalten; **KI verbinden** – Claude-Abo per Assistent (mit Token-Ablauf und Nutzungslimit), Gemini, Ollama u. a., weitere KIs als Ausweich |

### Verzeichnisse

| Verzeichnis | Inhalt |
|---|---|
| [`lib/core/`](https://github.com/Phydran6/RIMPERIO-App/tree/main/lib/core) | API, Sitzung, Speicher, Biometrie, Benachrichtigungen, RDP-Tunnel, App-Update |
| [`lib/screens/`](https://github.com/Phydran6/RIMPERIO-App/tree/main/lib/screens) | alle Seiten der App |
| [`lib/ui/`](https://github.com/Phydran6/RIMPERIO-App/tree/main/lib/ui) | Design, gemeinsame Bausteine |
| [`android-agent/`](https://github.com/Phydran6/RIMPERIO-App/tree/main/android-agent) | RIMPERIO-MDM: die App auf verwalteten Android-Geräten (Kotlin) |
| [`scripts/`](https://github.com/Phydran6/RIMPERIO-App/tree/main/scripts) | erzeugt und richtet `android/` und `ios/` ein |
| [`store/`](https://github.com/Phydran6/RIMPERIO-App/tree/main/store) · [`docs/`](https://github.com/Phydran6/RIMPERIO-App/tree/main/docs) | Play-Store-Eintrag, Datenschutz |
| [`test/`](https://github.com/Phydran6/RIMPERIO-App/tree/main/test) | Tests (`flutter test`) |

---

## 🧭 RIMPERIO *(diese Repo)*

> Die Landkarte. Kein Code, keine Releases, keine Tags – nur Übersicht.

| Datei | Inhalt |
|---|---|
| [`README.md`](../README.md) | Einstieg: was RIMPERIO ist, die Bausteine, Schnellstart |
| [`docs/architektur.md`](architektur.md) | Stack, Datenwege, Zugänge, Betriebsarten |
| [`docs/komponenten.md`](komponenten.md) | diese Seite |
| [`docs/wegweiser.md`](wegweiser.md) | jeder wichtige Link an einer Stelle |

Versionen stehen hier bewusst nirgends von Hand – die Badges zeigen immer den
aktuellen Stand der Releases.

---

## Weiter

- [Architektur](architektur.md)
- [Wegweiser – alle Links](wegweiser.md)
