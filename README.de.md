<p align="center">
  <img src="https://odai-dev-team.github.io/assets/img/icon.png" width="96" alt="odAI">
</p>

<h1 align="center">odAI</h1>

<p align="center">
  <b>Private KI für Mac, iPhone und iPad.</b><br>
  Chat, Firmenwissen und Agenten in einer nativen Apple-App. Lokale Modelle zuerst, Cloud nur, wenn du willst.
</p>

<p align="center">
  <a href="https://odai-dev-team.github.io">Website</a> ·
  <a href="https://odai-dev-team.github.io/docs/">Dokumentation</a> ·
  <a href="../../releases">Download</a>
</p>

<p align="center"><a href="README.md">English</a> · Deutsch</p>

> **Vorabversion.** odAI befindet sich vor der Beta. Funktionen und Bezeichnungen können sich noch ändern.

## Was odAI kann

- **Lokale Modelle zuerst**: Apple On-Device und offene MLX-Modelle laufen direkt auf dem Mac, passend zur Hardware.
- **Große Modelle, wenig Speicher**: Experten-Streaming lädt nur die benötigten Teile eines Modells. Modelle mit rund 30 Milliarden Parametern laufen so auf einem Mac mit 16 GB mit etwa 10 Wörtern pro Sekunde.
- **Vorlagen-Galerie**: 30 fertige Vorlagen wie in Kurzbefehle, dazu Firmen-Vorlagen über odAI Node.
- **Cloud mit eigenem Schlüssel**: Claude (Anthropic) und OpenAI, dein Schlüssel bleibt im macOS-Schlüsselbund.
- **Chat für den Arbeitsalltag**: Projekte, Prompt-Bibliothek, Modellprofile, Anhänge, Diktieren, Sync per iCloud.
- **Wissen mit Quellen**: Dokumente und Ordner als Sammlungen (PDF, Office, iWork, Markdown, E-Mail, Webseiten), lokale semantische Suche, Antworten mit Datei und Seite.
- **Agenten**: mit Werkzeugen (MCP), Zeitplan und Budget. Schreibende Schritte nur nach Freigabe.
- **odAI Node**: macht einen Mac zum zentralen Modell-Router fürs Team, mit Auto-Routing, Kategorien, Teams, Budgets, Firmen-Token, Jugendschutz-Filter und Pseudonymisierung vor Cloud-Anfragen.
- **Für Unternehmen**: Verteilung per `.pkg` und MDM (z. B. Jamf), Vorkonfiguration per Profil.

- **Projekte und Projekt-Aufgaben**: Chats, Dateien, Anweisungen und Wissen pro Thema. Agenten arbeiten Aufgaben als Checkliste ab, auf Wunsch weiter auf dem Node.
- **Meeting-Aufnahme**: Mitschrift auf dem Gerät, Protokoll als Chat im Projekt, mit Zustimmungshinweis.
- **Modell-Werkstatt** (odAI Pro): lokale Modelle mit eigenen Beispielen anpassen (LoRA über MLX).
- **Cluster**: mehrere Macs teilen sich die Anfragen, mit Live-Ansicht. Ein Modell auf mehrere Macs aufteilen ist eine Vorschau, Thunderbolt 5 wird noch getestet.

## Varianten

| Variante | Beschreibung | Verteilung |
|---|---|---|
| **odAI Pro** | Mac-App mit vollem Umfang, inkl. lokaler MCP-Server | `.pkg`, Developer ID, notarisiert |
| **odAI für iPhone und iPad** | Chats und Wissen unterwegs | wird zur Beta bekanntgegeben |
| **odAI Node** | Server-App und Modell-Router fürs Team | `.pkg`, Developer ID, notarisiert |

## Systemvoraussetzungen

- macOS 27 oder neuer, Mac mit Apple Silicon
- iOS 27 / iPadOS 27 für die mobile App
- Für Apple On-Device: Apple Intelligence aktiviert
- Für größere lokale Modelle: 32 GB Arbeitsspeicher oder mehr empfohlen

## Installation

1. Das aktuelle Paket unter [Releases](../../releases) laden (`odAI-Pro-<Version>.pkg` oder `odAI-Node-<Version>.pkg`).
2. Paket öffnen und dem Installationsprogramm folgen.
3. odAI starten und ein Modell wählen.

Verteilung per MDM und Anbindung an odAI Node: siehe [Dokumentation](https://odai-dev-team.github.io/docs/verteilung.html).

## Datenschutz

- Lokale Modelle, Wissensindex und Suche laufen auf deinem Gerät.
- Cloud-Anfragen gehen direkt an den von dir gewählten Anbieter, mit deinem eigenen Schlüssel.
- odAI sendet keine Nutzungsdaten an uns.
- odAI Node protokolliert Nutzung ohne Inhalte von Anfragen und Antworten.

## Fehler melden

Fehler und Wünsche bitte als [Issue](../../issues) melden. Kontakt: odAIDevTeam@icloud.com

## Lizenz

odAI ist proprietäre Software. © 2026 Alexander Wolpert, alle Rechte vorbehalten. Die Nutzung richtet sich nach der [Lizenzvereinbarung (EULA)](https://odai-dev-team.github.io/lizenz.html), die auch dem Installationspaket beiliegt. Hinweise zu verwendeten Open-Source-Komponenten findest du in der App unter „Über odAI“.

---

© 2026 Alexander Wolpert. Apple, Mac, iPhone, iPad, iCloud und Mac Studio sind Marken der Apple Inc. Claude ist eine Marke von Anthropic, OpenAI eine Marke von OpenAI.
