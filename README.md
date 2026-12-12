<!-- MGD-HEADER -->
<p align="center"><a href="https://Michael-Gahn.de"><img src="assets/mgd-logo.png" alt="Michael Gahn DESIGN" width="48"></a></p>

<p align="center"><img src="assets/banner.svg" alt="MGD Backup" width="100%"></p>

<p align="center">
  <img alt="Lizenz" src="https://img.shields.io/github/license/MichaelGahnDESIGN/MGD_Backup_SKILL?label=Lizenz">
  <a href="https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/MichaelGahnDESIGN/MGD_Backup_SKILL?label=Release"></a>
  <a href="https://Michael-Gahn.de"><img alt="by Michael Gahn DESIGN" src="https://img.shields.io/badge/by-Michael%20Gahn%20DESIGN-cd1616"></a>
</p>
<!-- /MGD-HEADER -->

# MGD Backup-Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: Active](https://img.shields.io/badge/Status-Active-brightgreen.svg)](#)
[![Language: Deutsch](https://img.shields.io/badge/Language-Deutsch-blue.svg)](#)

Ein Skill für **Claude Code**, **ChatGPT Codex** und andere KI-Assistenten, der lokale Projekte, Docker-Container, Live-Server und Cloud-Systeme über eine einheitliche Sammlung von Slash-Befehlen sichert.

## Das Problem

KI-Agenten arbeiten oft an vielen Projekten gleichzeitig, ohne dass es einen einheitlichen Weg gibt, sie zu sichern. Jedes Projekt bekommt eigene Ad-hoc-Skripte, niemand prüft automatisch, ob ein Backup tatsächlich wiederherstellbar ist, und Secrets (`.env`, Keys, Datenbank-Dumps) landen leicht versehentlich in der Sicherung. Der MGD Backup-Skill definiert dafür elf Slash-Befehle mit automatischer Secrets-Filterung und SHA256-Integritätsprüfung.

## Installation

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Das Repository ist kein fertiges Programm, sondern eine Skill-Definition: `skill.yaml` beschreibt Befehle, Konfigurationsschema und Sicherheitsregeln, die Markdown-Dateien liefern die Anleitungen dazu. Es gibt keine Shell-Skripte im Repo — ein KI-Assistent führt die eigentlichen Bash-Befehle (`tar`, `curl`, `git` …) zur Laufzeit aus, gesteuert durch diese Dokumente.
>
> ```bash
> # Skill-Verzeichnis klonen
> git clone https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL.git ~/.claude/skills/backup
>
> # Oder manuell in Claude Code:
> # Settings → Skills → "MGD-Backup-Skill" → Enable
> ```

## Erste Schritte

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Einstieg für einen neuen Nutzer: zuerst `/backup-install` (einmalig, richtet Verzeichnisse und Konfiguration ein), danach `/backup-MASTER` (Haupt-Assistent für alle Backup-Aufgaben) oder `/backup-info` zur Übersicht bestehender Backups. Nutze ausschließlich die elf in `skill.yaml` definierten Befehle.
>
> ```bash
> # 1. Backup-System einrichten
> /backup-install
>
> # 2. Erstes Backup erstellen
> /backup-MASTER
>
> # 3. Backups anzeigen
> /backup-info
> ```

> [!WARNING]
> **⚠️ FALLSTRICK** — Ein schnellerer Befehl `/backup-quick` wird in `docs/wiki/01-anfaengerleitfaden.md` als Alternativweg angedeutet, existiert aber nicht — die Datei kommentiert ihn selbst als „noch nicht implementiert in dieser Basis-Version". Er taucht auch nicht in `skill.yaml` auf. Für einen Erstnutzer bleibt `/backup-MASTER` der einzige dokumentierte Weg zum ersten Backup.

## Die wichtigsten Befehle

| Befehl | Funktion | Schwierigkeit |
|--------|----------|---------------|
| `/backup-install` | Richtet Backup-Ordner und -System ein | Anfänger |
| `/backup-test` | Überprüft alle Backups auf Integrität | Anfänger |
| `/backup-delete` | Löscht alte Backups (mit Aufbewahrung) | Anfänger |
| `/backup-info` | Zeigt alle Backups mit Metadaten | Anfänger |
| `/backup-uninstall` | Deinstalliert Backup-System sauber | Anfänger |
| `/backup-MASTER` | Intelligenter Assistent für alle Backup-Vorgänge | Anfänger |
| `/backup-restore` | Assistent zum Wiederherstellen | Fortgeschritten |
| `/backup-cloud` | Richtet Cloud-Backup ein (AWS S3, Azure, Google Cloud) | Fortgeschritten |
| `/backup-Snapshot` | Sichert nur neue/geänderte Dateien | Fortgeschritten |
| `/backup-Assistent` | Interaktiver Assistent (Menü-gesteuert) | Fortgeschritten |
| `/backup-GODMODE` | Erweiterte Befehle und Entwickler-Tools (`dangerous: true`) | Experte |

Automatisch ausgeschlossen werden laut `skill.yaml` (`security.secret_filtering`): `*.env*`/`.env*`, `*.key`, `*.pem`, `*.sql`, `PlayTest*`.

> [!WARNING]
> **⚠️ FALLSTRICK** — Verschlüsselung ist **nicht** der Standard: `config_schema.encryption` in `skill.yaml` hat den Typ `boolean` mit Default `false`. Ein frisch installiertes System (`/backup-install` mit Standardwerten) erzeugt also unverschlüsselte Backups, auch wenn README und `SECURITY.md` Sicherheit als „höchste Priorität" bewerben. AES-256 muss aktiv über `/backup-install` (Frage „Verschlüsselung aktivieren?") oder in der Konfiguration eingeschaltet werden.

## Grenzen

- Keine ausführbaren Skripte im Repo: ohne einen KI-Agenten, der die Befehle in echte Bash-Aufrufe übersetzt, passiert nichts von allein.
- Verschlüsselung ist standardmäßig deaktiviert (siehe Fallstrick oben) — für sensible Daten muss sie aktiv eingeschaltet werden.
- Selektiver Restore einzelner Dateien ist in der Basisversion nicht vorgesehen; nur über den als `dangerous: true` markierten Befehl `/backup-GODMODE`.
- Native Datenbank-Backups (PostgreSQL/MySQL) sind laut `CHANGELOG.md` erst für v1.1+ geplant; aktuell müssen Datenbank-Dumps manuell erstellt werden (z. B. `pg_dump`, `mysqldump`).
- Wasabi, DigitalOcean Spaces und Minio tauchen im interaktiven Menü von `/backup-cloud` auf, sind aber unter `integrations:` in `skill.yaml` nicht als eigene Integration deklariert — nur AWS S3, Azure Blob Storage und Google Cloud Storage.
- Getestet auf macOS, Linux und Docker; unter Windows kann es laut Dokumentation zu Pfad-Problemen (`\` vs. `/`) kommen.

## Wiki

| Seite | Inhalt |
|---|---|
| [Home](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/wiki) | Überblick, alle elf Befehle, Fallstricke |
| [Schnellstart](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/wiki/Schnellstart) | Installation und erstes Backup |
| [Befehlsreferenz](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/wiki/Befehlsreferenz) | Alle elf Befehle im Detail |
| [Konfiguration](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/wiki/Konfiguration) | `skill.yaml`-Konfigurationsschema |
| [Cloud-Integration](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/wiki/Cloud-Integration) | AWS S3, Azure, Google Cloud |
| [Sicherheit](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/wiki/Sicherheit) | Secrets-Filterung, Verschlüsselung, Meldeweg |
| [Praxisbeispiele](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/wiki/Praxisbeispiele) | Flutter, Node.js, Django, Website, Docker, Multi-Projekt |
| [Fehlerbehebung](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/wiki/Fehlerbehebung) | Häufige Fehler und FAQ |
| [Mitwirken](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL/wiki/Mitwirken) | Bugs melden, Beiträge einreichen, Style-Guide |

<!-- MGD-RELATED:START -->
## Skill-Empfehlungen

Passt gut dazu:

| Skill | Befehl | Wofür |
|---|---|---|
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_Software-Updater_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL) | `/software-updater` | Update-Systeme planen und umsetzen |

## Verwandte MGD Projekte

<details><summary>Alle MGD-Skills und Werkzeuge anzeigen</summary>

| Projekt | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_Autopilot_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Autopilot_SKILL) | `/autopilot` | Projektziele sicher unbeaufsichtigt abarbeiten |
| [MGD_AI-Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | `/thread` | Ehrliche Übergabe, bevor das Kontextfenster voll ist |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_Living-Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation) | `/doku` | Lebendige Dokumentation: keine Entscheidung geht verloren |
| [MGD_BugReport_SKILL](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | `/bugreport` | Handbuch für Bug-Reports, Feedback und QA in Apps |
| [MGD_AI-PlayTest_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL) | `/playtest` | Test aus Nutzerperspektive für KI-gebaute Funktionen |
| [MGD_AI-Testaccount_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-Testaccount_SKILL) | `/testaccount` | Testkonten per Plus-Adresse mit klaren Sicherheitsregeln |
| [MGD_Software-Updater_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL) | `/software-updater` | Update-Systeme planen und umsetzen |
| [MGD_Divi5-Dev_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL) | `/divi` | WordPress und Divi 5: Animationen, Plugins, Child-Themes |
| [MGD_JTL-OPC_SKILL](https://github.com/MichaelGahnDESIGN/MGD_JTL-OPC_SKILL) | `/jtl-opc` | JTL-Shop-5-Seiten im OnPage Composer automatisch befüllen |
| [MGD-SEO](https://github.com/MichaelGahnDESIGN/MGD-SEO) | `/seo` | SEO-Skill mit lokalem Prüfkern |
| [MGD-Motion-Graphics-Video-Skill](https://github.com/MichaelGahnDESIGN/MGD-Motion-Graphics-Video-Skill) | `/mgd-video` | Reels, YouTube, Werbefilme und Animationen |
| [MGD-Foundry-VTT_Skill](https://github.com/MichaelGahnDESIGN/MGD-Foundry-VTT_Skill) | `/vttl-notizbuch` | Foundry VTT und D&D-Notizbücher |
| [MGD_AI-Basic-Projektordner_TOOL](https://github.com/MichaelGahnDESIGN/MGD_AI-Basic-Projektordner_TOOL) | `Vorlage` | Projektordner für ChatGPT Codex, Cowork und Claude Code |
| [MGD_Docker_Projektbuilder](https://github.com/MichaelGahnDESIGN/MGD_Docker_Projektbuilder) | `Generator` | Docker-Plattform-Gerüste aus sechs Fragen |
| [MGD_Claude-Codex_MCP](https://github.com/MichaelGahnDESIGN/MGD_Claude-Codex_MCP) | `MCP` | Lokales MCP für Aufgaben, Chat und Übergaben zwischen KI-Agenten |

</details>

Mit `/skill-update` (im Todo-Skill) holst du alle lokal installierten MGD-Skills auf den neuesten Stand.
<!-- MGD-RELATED:END -->

## Lizenz

MIT License — siehe [LICENSE](LICENSE)

---

## Impressum

Angaben gemäß § 5 DDG — Siehe [`IMPRESSUM.md`](IMPRESSUM.md).

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Die Nutzung dieses Projekts erfolgt auf eigene Verantwortung. Prüfe Funktionen, Anleitungen und Ergebnisse für deinen konkreten Einsatzzweck und sichere betroffene Daten vor Änderungen. Tests und Beispiele können nicht alle Systemumgebungen und Anwendungsfälle abdecken.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Der Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt.
<!-- MGD-USAGE-SUPPORT:END -->

<!-- MGD-LEGAL -->
---

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](https://opensource.org/license/mit). Den vollständigen Text enthält die Datei [LICENSE](LICENSE).

## Impressum

**Angaben gemäß § 5 DDG (Digitale-Dienste-Gesetz)**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de

Umsatzsteuer-Identifikationsnummer gemäß § 27 a Umsatzsteuergesetz:  
Steuernummer: 223/222/02451  
Ust-ID: DE288143343

Wir sind zur Teilnahme an einem Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle weder verpflichtet noch bereit.

**Redaktionell verantwortlich:**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de
<!-- /MGD-LEGAL -->
