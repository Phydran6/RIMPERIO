# Architektur

Wie die Teile zusammenspielen – vom Agent auf dem verwalteten Rechner über den
Docker-Stack bis zur Weboberfläche und zur App am Handy.

← [Übersicht](../README.md) · [Komponenten](komponenten.md) · [Wegweiser](wegweiser.md)

---

## Das Gesamtbild

```mermaid
flowchart TB
    subgraph R["Verwaltetes Netz"]
        direction LR
        AW["Windows-Agent<br/>Dienst + Tray (Go)"]
        AL["Linux-/Pi-Agent<br/>systemd, Dienstkonto (Go)"]
        AN["Agent als DSM-Paket"]
        DEV["Switches, Firewalls,<br/>FRITZ!Box, NAS"]
        HV["Proxmox · vCenter/ESXi · Hyper-V"]
    end

    subgraph S["RIMPERIO-Server – ein Docker-Stack"]
        direction TB
        CA["caddy · 80/443, TLS"]
        BE["backend – FastAPI<br/>Logs, RMM, Patches, Backup,<br/>Alarme, KI, Autopilot<br/>ohne Rechte auf dem Host"]
        FE["frontend – Vue 3"]
        SY["syslog · UDP/TCP 514"]
        GU["guacd · Remotedesktop"]
        DB[("PostgreSQL")]
        BAO["openbao · Geheimnisse"]
        DP["docker-proxy"]
        OPT["optional: n8n, Open WebUI,<br/>Portainer, Postfix"]
    end

    HD["rimperio-hostd<br/>Host-Helfer (systemd)"]

    subgraph V["Nutzer und Dienste"]
        direction LR
        B["Browser"]
        APP["RIMPERIO-App (Flutter)"]
        EXT["Mail · Telegram · Webhooks<br/>mehrere KIs mit Ausweichen<br/>Vaultwarden<br/>Backup-Orte (S3, HiDrive, M365 …)"]
    end

    AW & AL & AN -->|"HTTPS + Geräteschlüssel<br/>Check-in, Long-Poll, Tunnel"| CA
    DEV -->|Syslog| SY
    BE -->|"HTTPS-API / SNMP"| DEV
    BE -->|"API"| HV
    CA --> BE
    CA --> FE
    SY --> DB
    BE --> DB
    BE --> GU
    BE --> BAO
    BE -->|"Docker lesen,<br/>starten/stoppen"| DP
    BE -->|"feste Aktionsliste"| HD
    HD -.->|entsperrt| BAO
    BE <--> OPT
    B --> CA
    APP -->|"/api/app (nativ)"| CA
    BE <--> EXT
```

Ausführlich mit allen Containern, Namen und Labels:
[`docker-compose.yml`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docker-compose.yml)
und [`server/deploy/`](https://github.com/Phydran6/RIMPERIO-Server/blob/main/server/deploy/README.md).

---

## Der Stack

| Container | Herkunft | Aufgabe |
|---|---|---|
| `rimperio-app-backend` | aus dem Quellcode gebaut | FastAPI: die ganze API, Hintergrundaufgaben (Checks, Patches, Backups, Abfragen), Autopilot |
| `rimperio-app-frontend` | aus dem Quellcode gebaut | Vue 3 + Tailwind: Weboberfläche und eingebautes Handbuch |
| `rimperio-app-syslog` | aus dem Quellcode gebaut | Syslog-Empfänger auf UDP/TCP 514, Parser für RFC 5424/3164, UniFi, Cisco, Fortinet … |
| `rimperio-ext-postgres` | fremdes Image | PostgreSQL 17 – Logs, Geräte, Einstellungen |
| `rimperio-ext-caddy` | fremdes Image | Reverse Proxy, automatisches HTTPS |
| `rimperio-ext-guacd` | fremdes Image | Remotedesktop und Live-Sitzung im Browser |
| `rimperio-ext-openbao` | fremdes Image | Tresor für alle Zugangsdaten und Schlüssel; eigenes Netz nur mit dem Backend, schreibgeschützt |
| `rimperio-ext-docker-proxy` | fremdes Image, eigene Regeln | einziger Weg des Backends zu Docker: lesen und starten/stoppen ja, Container erzeugen, `exec`, Images ziehen nein |
| `rimperio-app-hostd-bootstrap` | aus dem Quellcode gebaut | Einmal-Dienst: richtet bei älteren Installationen beim Update den Host-Helfer ein |
| `rimperio-hostd` | systemd-Dienst auf dem Host | Host-Helfer: Update, Rückfall, Neustart, Zusatzdienste, Terminal-Zertifikate, OpenBao entsperren – nur eine feste Liste von Aktionen |
| optional | fremde Images | n8n, Open WebUI, Portainer, Postfix – im Installer wählbar, aus RIMPERIO heraus aktualisierbar |

`app-*` wird über *System → Updates* aktualisiert (neuer Stand von GitHub, neu
bauen), `ext-*` über *System → Container* (neueres Image). Der **Autopilot**
erledigt beides auf Wunsch selbst; Kritisches wartet auf eine Freigabe – auch
per App.

---

## Datenwege

- **Agent → Server** (nur ausgehend): Anmeldung mit einer **Einladung**, die der
  Agent sofort gegen einen eigenen **Geräteschlüssel** tauscht. Danach im Takt
  Check-in (`/api/rmm/agent/checkin`) mit Messwerten, dazu Inventur, Logs
  (Journal bzw. Ereignisprotokoll), Check-, Patch- und Befehlsergebnisse. Eine
  zweite, offene **Warte-Verbindung** (`/api/rmm/agent/wait`, Long-Poll) liefert
  Aufträge in Bruchteilen einer Sekunde. Der Server verbindet sich **nie** zum
  Agent.
- **Tunnel:** Für Live-Shell, Remotedesktop, RDP aus der App und die
  Weiterleitung zu Geräten am Standort baut der Agent auf Auftrag eine
  WebSocket-Verbindung zum Server auf (`/api/rmm/agent/tunnel/…`). Kein offener
  Port, kein VPN.
- **Agent als Sonde:** Steht ein Agent im selben Netz wie eine FRITZ!Box oder ein
  NAS an einem anderen Standort, spricht der Server diese Geräte **durch den
  Agent** an.
- **iPhone und iPad → Server:** Apples MDM-Protokoll (`/api/mdm/…`), jedes Gerät
  mit eigenem Zertifikat aus der Zertifizierungsstelle von RIMPERIO. Der Server
  weckt sie über Apples Push-Dienst; Inhalte gehen nicht über Apple.
- **Android → Server:** Die Verwaltungs-App holt sich ihren Soll-Zustand und
  hält eine offene Verbindung – ohne Google-Dienste.
- **Kindersicherung:** Der Server rechnet die Regeln in einen Plan für acht Tage
  um. Android-Geräte und PCs setzen ihn selbst durch, auch ohne Netz; iPhones
  und die FRITZ!Box schaltet der Server zur richtigen Zeit um.
- **Geräte ohne Agent:** Syslog an Port 514; NAS (Synology, TrueNAS), Proxmox,
  VMware und Hyper-V über ihre HTTPS-API; Netzwerkgeräte per SNMP und Discovery;
  Linux-Rechner auch per SSH.
- **Browser → Server:** REST unter `/api/*` mit Sitzungs-Token (JWT);
  Ereignisströme, Terminal und Downloads mit einem Ticket, das 60 s gilt.
- **App → Server:** eigene, schlanke Schnittstelle `/api/app/*`. Beim Start
  liefert `/api/app/bootstrap` API-Level und `capabilities` – so weiß die App,
  was der Server kann, und zeigt sonst den Hinweis auf ein Server-Update.
  Benachrichtigungen holt sie selbst ab (kein Push-Dienst), mit einem eigenen
  Geräteschlüssel.
- **Server → außen:** Meldungen per Mail, Telegram, App und Webhook/n8n;
  KI-Auswertung und Analyse-Chat über die je Bereich gewählte KI – ist sie
  nicht erreichbar oder das Claude-Limit erreicht, antwortet die nächste
  (z. B. Ollama im eigenen Netz); Zugangsdaten live aus Vaultwarden;
  verschlüsselte Sicherungen an die Backup-Orte.

---

## Zugänge

| Zugang | Wer | Wofür |
|---|---|---|
| **Sitzungs-Token** (JWT) | Benutzer in Browser und App | die API nach Rolle (Administrator/Benutzer, dazu Mandanten-Konten); Anmeldung mit Passwort + MFA, Passkey, LDAP oder **Microsoft 365** |
| **Ticket** | Browser | ein Zweck, 60 s gültig (Terminal, Ereignisstrom, Download) |
| **Einladung** | Installer | genau einen Geräteschlüssel anfordern |
| **Geräteschlüssel** | Agent | nur für sein eigenes Gerät liefern; einzeln entwertbar |
| **Generalschlüssel** | Sammler wie n8n | für beliebige Geräte einliefern |
| **App-Geräteschlüssel** | App | nur Meldungen abholen, läuft nicht nach 24 h ab |
| **Webhook-Token** | Abholdienste | gefilterte Logs ohne Anmeldung, gebremst |

Schlüssel werden genau einmal angezeigt; in der Datenbank steht nur die
Prüfsumme. Gespeicherte Zugangsdaten und die Geheimnisse der Einstellungen
(Mail, SSO, KI-Schlüssel, LDAP, Telegram …) liegen in **OpenBao** – die
Datenbank und damit jede Sicherung enthält nur Verweise. Fremde Zugangsdaten
(NAS, FRITZ!Box, Proxmox, vCenter) können außerdem als **Referenz auf
Vaultwarden** liegen und werden bei jedem Gebrauch live gelesen.

→ Einzelheiten: [Betrieb → Benutzer und Anmeldung](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/operate/README.md#benutzer-und-anmeldung)
· [Zugangsschlüssel für Agents](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/operate/README.md#zugangsschlüssel-für-agents)
· [API](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/api/README.md)

---

## Sicherheit

Wer das Backend übernimmt, soll damit nicht den Server haben. Dafür ist der
Stack in Schritten umgebaut worden:

| Schritt | Was | Mehr |
|---|---|---|
| **Rechte des Servers** | Backend als eigenes Konto ohne Fähigkeiten, schreibgeschützt, kein `privileged`; Docker nur über den Socket Proxy; alles am Host über den Host-Helfer `rimperio-hostd` mit fester Aktionsliste | [hostd](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/hostd.md) |
| **Container-Isolation** | Docker mit `userns-remap`: root im Container ist auf dem Host ein Konto ohne Rechte; ISO und Installer richten es selbst ein | [userns](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/userns.md) |
| **Konsole** | SSH als normaler Benutzer mit kurzlebigem Zertifikat (nie root); root nur über `sudo`, auf Wunsch mit Code aus einer Authenticator-App; SSH-Härtung auf Knopfdruck | [Terminal](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/terminal.md) |
| **Geheimnisse** | Zugangsdaten und Schlüssel in OpenBao; der Host-Helfer entsperrt, das Backend bekommt nur eine einmal nutzbare Anmeldung | [OpenBao](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/security/openbao.md) |

Die CI prüft das mit: der Job `security` (Compose-Regeln, Aktionsliste, Proxy,
Trivy) und der Smoke-Test mit Ausbruchsversuchen, userns-remap und der Suche
nach Geheimnissen in Datenbank und Dump.

---

## Betriebsarten

```mermaid
flowchart LR
    E["Einzelserver<br/>Docker-Stack"] --> M["Mandantenfähig<br/>eine Instanz, viele Kunden"]
    E --> I["Instanz je Kunde<br/>--instance kunde1"]
    E --> C["Cluster<br/>Knoten 1 Primary · Knoten 2 Hot Standby"]
    ISO["Appliance-ISO<br/>Ubuntu LTS + Autoinstall"] --> E
```

| | |
|---|---|
| **Einzelserver** | ein Linux-Host, ein Installationsbefehl – der Normalfall |
| **Appliance** | ISO booten, Netzwerk angeben; Einrichtung im Browser per Einmalcode oder auf der Konsole – [mehr](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/install/iso.md) |
| **Mandanten** | eine Instanz, mehrere Kunden sauber getrennt – oder eine Instanz je Kunde auf demselben Server – [mehr](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/tenants/README.md) |
| **Cluster** | zwei Knoten, eine Adresse: Cluster-IP (gleiches Netz) oder DNS-Failover über Standorte; Failover nach 60 s, automatische Rückkehr zu Knoten 1 – [mehr](https://github.com/Phydran6/RIMPERIO-Server/blob/main/docs/cluster/README.md) |

---

## Weiter

- [Komponenten](komponenten.md)
- [Wegweiser – alle Links](wegweiser.md)
