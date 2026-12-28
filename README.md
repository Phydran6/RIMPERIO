<div align="center">

<img src="docs/assets/rimperio-icon.png" alt="RIMPERIO" width="160">

# RIMPERIO

**Logs, Überwachung und Fernwartung – selbst gehostet.
Ein Server, eine Oberfläche, eine App.**

Diese Repo ist die **Übersicht**: kein Code, sondern Landkarte, Erklärung und
Einstieg in alle Teile des Projekts.

[![Server](https://img.shields.io/github/v/release/Phydran6/RIMPERIO-Server?label=Server&logo=github&color=1f6feb)](https://github.com/Phydran6/RIMPERIO-Server/releases/latest)
[![App](https://img.shields.io/github/v/release/Phydran6/RIMPERIO-App?label=App&logo=flutter&logoColor=white&color=02569B)](https://github.com/Phydran6/RIMPERIO-App/releases/latest)
[![Server CI](https://github.com/Phydran6/RIMPERIO-Server/actions/workflows/ci.yml/badge.svg)](https://github.com/Phydran6/RIMPERIO-Server/actions/workflows/ci.yml)
[![App CI](https://github.com/Phydran6/RIMPERIO-App/actions/workflows/ci.yml/badge.svg)](https://github.com/Phydran6/RIMPERIO-App/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## Wo will ich hin?

| Ich will … | Hier entlang |
|---|---|
| **sofort loslegen** | [Schnellstart](#schnellstart) · [Installation](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/install/README.md) |
| **RIMPERIO als Appliance aus dem ISO aufsetzen** | [Appliance-ISO](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/install/iso.md) |
| **verstehen, wie das Ganze zusammenhängt** | [Architektur](docs/architektur.md) |
| **wissen, wie RIMPERIO abgesichert ist** | [Sicherheit](docs/architektur.md#sicherheit) · [Rechte des Servers](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/hostd.md) · [OpenBao](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/openbao.md) |
| **wissen, welches Repo wofür da ist** | [Komponenten](docs/komponenten.md) |
| **direkt zu einer Datei oder Anleitung springen** | [Wegweiser – alle Links](docs/wegweiser.md) |
| **einen Rechner anbinden (Agent)** | [Agent](https://github.com/Phydran6/RIMPERIO-Server/blob/main/agent/README.md) · [Installer &amp; Signatur](https://github.com/Phydran6/RIMPERIO-Server/blob/main/agent/installer/README.md) · [per GPO verteilen](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/active-directory.md) |
| **iPhones, iPads und Android-Geräte verwalten** | [Mobilgeräte (MDM)](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/mdm/README.md) |
| **ein Android-Handy sichern oder auf ein neues umziehen** | [Sicherungen (Family)](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/mdm/README.md#sicherungen-family) |
| **die Einstellungen eines Handys aus der Ferne ändern** | [Einstellungen steuern (Android)](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/mdm/README.md#einstellungen-steuern-android) |
| **Gerätezeiten der Kinder regeln** | [Kindersicherung (Family)](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/family/README.md) |
| **das System vom Handy steuern** | [RIMPERIO-MGMT](https://github.com/Phydran6/RIMPERIO-App) · [APK herunterladen](https://github.com/Phydran6/RIMPERIO-App/releases/latest) |
| **wissen, was neu ist** | [Server-Releases](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/changelog/releases.md) · [App-Releases](https://github.com/Phydran6/RIMPERIO-App/releases) |

---

## Was RIMPERIO ist

RIMPERIO sammelt die **Logs** aller Systeme im Netz, **überwacht** Rechner,
Server, NAS, Hypervisoren und Netzwerkgeräte, **wartet sie aus der Ferne** und
**verwaltet Handys und Tablets** – in der Firma wie zu Hause,
selbst gehostet, ohne Cloud, ein Docker-Stack, ein Installationsbefehl, alles im
Browser und in der App.

Hervorgegangen ist es aus der früheren RMM-Fassung und dem Log-Server
[LogBot](https://github.com/Phydran6/Logbot-Server). LogBot bleibt nutzbar, neue
Funktionen kommen nur noch in RIMPERIO.

| Bereich | Kurz gesagt |
|---|---|
| **Logs** | Syslog UDP/TCP 514 und Agents; jede Zeile im Klartext („was ist passiert, was tun“), Themenbereiche, Rausch-Erkennung und Sperrregeln, Aufbewahrung nach Stufen, Suche, Export, Archivierung |
| **Fernwartung** | Agent für Windows (`.exe`/`.msi`, signiert), Linux und Raspberry Pi; Live-Werte, Inventur, Befehle und Skripte, **Live-Shell, Remotedesktop und RDP** durch einen verschlüsselten Agent-Tunnel (kein offener Port), Docker-Stacks, Verteilung per **Active Directory (GPO)** |
| **Patchen** | Windows, Linux, Docker, NAS und Proxmox-Knoten; Stufen (Grundpatch/Wichtig/Kritisch) und Dringlichkeit, Freigaben mit KI-Einschätzung, Snapshot vor dem Patchen, rollierend im Wartungsfenster, DB-Updates mit Probelauf |
| **Überwachen** | Checks, quittierbare Alarme, **RAID**, **Hardware** (SMART, RAM, Bluescreens), **Schwachstellen** (CVEs, ausgenutzte Lücken, Support-Ende – mit automatischer Behebung) |
| **Hypervisoren** | **Proxmox VE komplett verwalten** (auch in der App); Überwachung von Proxmox, **VMware vCenter/ESXi** und **Hyper-V** mit Alarmen und Verlauf |
| **NAS &amp; Netz** | Synology DSM und TrueNAS per HTTPS (Updates, Container, Hyper Backup), **FRITZ!Box über den Agent als Sonde**, SNMP, Netzwerk-Discovery, **Provider-Check** der Internetleitung |
| **Mobilgeräte** | Je Instanz **Enterprise** oder **Family**. MDM für **iPhone, iPad und Android**: registrieren per QR-Code oder Apple Business, Richtlinien, Apps, Kiosk, Regeln mit Folgen, Update-Fristen, Verloren-Modus, Zurücksetzen; Android mit eigener Verwaltungs-App ohne Google-Konto, **Einstellungen des Handys aus der Ferne**; Einladung per E-Mail; Vorlagen für **Firma** und **Zuhause** |
| **Family** | **Nie ein Arbeitsprofil:** RIMPERIO verwaltet das Handy selbst, mit Zustimmung der Person. **Sicherungen:** Android-Handys sichern täglich, was Android herausgibt – Apps, Bilder und Dateien, Kontakte, Kalender, Anrufliste, SMS, Einstellungen – und holen es zurück, auch auf ein neues Handy. **Kindersicherung** für Handy, Tablet, Windows- und Linux-PC, über die FRITZ!Box auch Konsole und Fernseher: Zeiten, Höchstzeit, Apps, Webfilter, Pause und Wünsche – für Eltern ohne Admin-Rechte |
| **Backup** | Aufträge für RIMPERIO, Rechner, NAS, FRITZ!Box und Proxmox-VMs; Orte: SMB, SFTP, FTP(S), S3, **STRATO HiDrive**, **SharePoint, OneDrive, Google Drive, Dropbox**; **ein Auftrag je System auf beliebig viele Orte**, smarte Aufbewahrung nach Generationen (Tag/Woche/Monat/Jahr); immer AES-256-GCM-verschlüsselt, mit Probe-Wiederherstellung |
| **Melden &amp; KI** | Mail, Telegram, Webhooks/n8n, App-Benachrichtigungen; KI-Auswertung (Claude – auch über das eigene Abo –, ChatGPT, Gemini, OpenRouter, Open WebUI, Ollama …); **mehrere KIs zugleich**: je Bereich wählbar, mit **Ausweichen** (z. B. auf Ollama, wenn das Claude-Limit erreicht ist); **KI-Chat** „Was ist los?“ im Browser, in der App und per Telegram |
| **Sicherheit** | Backend **ohne Rechte auf dem Server** (Host-Helfer mit fester Aktionsliste, Docker nur über einen Socket Proxy), **Container-Isolation** per userns-remap, **Zugangsdaten in OpenBao** statt in der Datenbank |
| **Zugang** | Rollen, MFA, Passkeys, LDAP, **Microsoft 365 (SSO)**; Zugangsdaten als Referenz in **Vaultwarden** |
| **Betrieb** | **Autopilot** (hält sich selbst aktuell), Updates per Klick, verschlüsselte Sicherungen, **Konsole im Browser** (SSH als normaler Benutzer, sudo mit zweitem Faktor), Zusatzdienste (n8n, Open WebUI, Portainer, Postfix) selbst aktualisieren |
| **Skalieren** | **Mandantenfähig** oder eine Instanz je Kunde; **Cluster** aus zwei Knoten (Cluster-IP oder DNS-Failover über Standorte); **Appliance-ISO** |
| **Lizenz** | Server lizenzfrei (Community, MIT); für Systemhäuser optional Lizenz und **Abrechnung je Gerät** |

→ Vollständige Liste mit allen Einzelheiten:
[RIMPERIO-Server → Was RIMPERIO kann](https://github.com/Phydran6/RIMPERIO-Server#was-rimperio-kann)

---

## Die Bausteine

```mermaid
flowchart LR
    subgraph Netz["Verwaltetes Netz"]
        AG["RIMPERIO-Agent<br/>Windows · Linux · Pi · DSM"]
        DEV["Switches, Firewalls,<br/>NAS, FRITZ!Box, Hypervisoren"]
    end

    subgraph Server["RIMPERIO-Server – ein Docker-Stack"]
        CA["caddy · HTTPS"]
        BE["backend (FastAPI)"]
        FE["frontend (Vue 3)"]
        SY["syslog :514"]
        DB[("PostgreSQL")]
        BAO["OpenBao · Geheimnisse"]
    end

    B["Browser"]
    APP["RIMPERIO-MGMT<br/>(Flutter, nativ)"]
    EXT["Mail · Telegram · n8n · KI<br/>Vaultwarden · Cloud-Speicher"]

    AG -->|"HTTPS + Geräteschlüssel<br/>+ Tunnel"| CA
    DEV -->|Syslog| SY
    BE -->|"HTTPS-API, SNMP"| DEV
    CA --> BE --> DB
    BE --> BAO
    CA --> FE
    SY --> DB
    B --> CA
    APP -->|"/api/app"| CA
    BE <--> EXT

    click BE "https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/backend"
    click FE "https://github.com/Phydran6/RIMPERIO-Server/tree/main/server/frontend"
    click AG "https://github.com/Phydran6/RIMPERIO-Server/tree/main/agent"
    click APP "https://github.com/Phydran6/RIMPERIO-App"
```

| Repo | Was drin ist | Technik | Einstieg |
|---|---|---|---|
| 🖥️ **[RIMPERIO-Server](https://github.com/Phydran6/RIMPERIO-Server)** | Der Kern: Backend, Weboberfläche, Syslog, Agent, Installer, Appliance-ISO, Cluster, Handbuch | Docker, FastAPI, Vue 3, PostgreSQL, Caddy, OpenBao, Go | [README](https://github.com/Phydran6/RIMPERIO-Server#readme) · [Doku](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/README.md) |
| 📱 **[RIMPERIO-MGMT](https://github.com/Phydran6/RIMPERIO-App)** | Die eigene Instanz am Handy – **native** App (keine WebView): Übersicht, Geräte, Meldungen, Live-Shell, RDP, Patches, Proxmox, NAS, Backup, KI-Chat … Im selben Repo: **RIMPERIO-MDM**, die App auf verwalteten Android-Geräten | Flutter / Dart, Android &amp; iOS; MDM in Kotlin | [README](https://github.com/Phydran6/RIMPERIO-App#readme) |
| 🧭 **[RIMPERIO](https://github.com/Phydran6/RIMPERIO)** *(hier)* | Übersicht, Architektur, Wegweiser – kein Code | Markdown | [Wegweiser](docs/wegweiser.md) |

→ Ausführlich je Baustein: **[docs/komponenten.md](docs/komponenten.md)**

---

## Schnellstart

**Server** – auf einem Linux-Host als root, mit **mindestens 4 GB RAM**. Der
Assistent zeigt, was schon installiert ist, und fragt alles Weitere ab
(auch die Domain für HTTPS):

```bash
curl -sSL https://raw.githubusercontent.com/Phydran6/RIMPERIO-Server/main/server/setup.sh | sudo bash
```

Ohne Rückfragen, gleich mit HTTPS
([alle Optionen](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/install/README.md)):

```bash
curl -sSL https://raw.githubusercontent.com/Phydran6/RIMPERIO-Server/main/install.sh \
  | sudo bash -s -- --domain rmm.example.de --email du@example.de --yes
```

Nur einen Teil von RIMPERIO? **RMM**, **MDM** und **LogM** sind einzeln wählbar, etwa mit
`--modules mdm` oder `--modules rmm,logm`
([Module](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/install/modules.md)).

Danach: Oberfläche unter `https://DOMAIN` bzw. `http://SERVER-IP`, Anmeldung
`admin` mit dem **Startpasswort, das der Installer am Ende anzeigt** – sofort
ändern. Oder als Appliance: [ISO](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/install/iso.md)
booten, Netzwerk angeben, fertig.

**Rechner anbinden** – in der Oberfläche unter *Geräte → Rechner → Agent
hinzufügen* stehen die fertigen Befehle (PowerShell, MSI, Linux) samt
Server-Adresse; für eine Windows-Domäne das
[GPO-Paket](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/rmm/active-directory.md).

**Handy** – APK aus dem
[neuesten App-Release](https://github.com/Phydran6/RIMPERIO-App/releases/latest)
installieren, in der Weboberfläche unter *Benutzer → App verbinden* den QR-Code
scannen (oder Server-Adresse und Anmeldung eintippen). Updates holt die App
danach selbst.

---

## Projektstand

| | |
|---|---|
| **Versionen** | [Semantic Versioning](https://semver.org/lang/de/) `MAJOR.MINOR.PATCH` – Server und App zählen **getrennt** (aktueller Stand: Badges oben) |
| **Releases** | entstehen automatisch beim Merge auf `main`: Server mit Agent-Dateien (`.exe`, `.msi`, Linux), App mit APK und AAB |
| **Zusammenspiel** | Die App fragt beim Server ab, was er kann (`capabilities`), und zeigt sonst den Hinweis auf ein Server-Update |
| **Signatur** | Windows-Agent signiert über die [SignPath Foundation](https://signpath.org/), gebaut nur von GitHub Actions aus dem Quellcode |
| **Lizenz** | [MIT](LICENSE) – wie alle Teile des Projekts |
| **Diese Repo** | trägt keine Releases und keine Tags – sie zeigt nur auf die anderen |

<div align="center">
<sub>Entwickelt von <a href="https://github.com/Phydran6">Phydran6</a></sub>
</div>
