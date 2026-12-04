# KI-Anfragen-Assistent

Ein lokaler KI-Assistent zur Unterstützung kleiner und mittlerer Unternehmen bei der Bearbeitung von Kundenanfragen.

## Projektziel

Der Assistent verarbeitet eingehende Kundenanfragen und erstellt einen Antwortentwurf mit einem lokal betriebenen KI-Modell. Der Entwurf wird anschließend über Telegram zur menschlichen Prüfung gesendet.

Der Versand an Kundinnen und Kunden erfolgt nicht automatisch. Jede Antwort muss vor der Verwendung manuell freigegeben werden.

## Ablauf

```text
Kundenanfrage
      │
      ▼
 n8n-Workflow
      │
      ▼
Lokales Ollama-Modell
      │
      ▼
Antwortentwurf
      │
      ▼
Telegram zur Prüfung
      │
      ▼
Menschliche Freigabe
```

## Technologien

- **n8n** – Workflow-Automatisierung
- **Ollama** – lokale KI-Verarbeitung
- **Open WebUI** – lokale KI-Oberfläche
- **Telegram Bot** – Freigabe von Antwortentwürfen
- **Docker** – lokale Bereitstellung

## Voraussetzungen

- Docker und Docker Compose
- Eine laufende Ollama-Installation
- n8n
- Ein Telegram-Bot und ein zugehöriger Chat
- Ein in Ollama verfügbares Sprachmodell

## Installation

> Die folgenden Befehle sind Platzhalter, bis eine Docker-Compose-Konfiguration und `.env.example` zum Repository hinzugefügt wurden.

```bash
git clone https://github.com/Explorer0606/ki-anfragen-assistent.git
cd ki-anfragen-assistent
cp .env.example .env
# Zugangsdaten und Modellname in .env eintragen
docker compose up -d
```

Danach:

1. n8n unter der in der Docker-Konfiguration festgelegten Adresse öffnen.
2. Den n8n-Workflow importieren.
3. Ollama und Telegram in den Workflow-Zugangsdaten konfigurieren.
4. Ein Beispielmodell in Ollama bereitstellen:

   ```bash
   ollama pull <modellname>
   ```

## Konfiguration

Verwenden Sie für lokale Einstellungen eine `.env`-Datei. Committen Sie keine echten Zugangsdaten.

```dotenv
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=<modellname>
TELEGRAM_BOT_TOKEN=<bot-token>
TELEGRAM_CHAT_ID=<chat-id>
```

Fügen Sie lokale Konfigurationsdateien zur `.gitignore` hinzu:

```gitignore
.env
.env.*
!.env.example
```

## Datenschutz und Sicherheit

- Ollama verarbeitet die Anfrage lokal.
- Es findet kein automatischer Antwortversand an Kundinnen und Kunden statt.
- Jede Antwort benötigt eine menschliche Freigabe.
- Zugangsdaten und API-Tokens werden nicht im Repository gespeichert.
- Kundendaten, Logs und Modellkontext sollten vor dem Einsatz datenschutzrechtlich geprüft werden.
- Für produktive Systeme sollten Zugriffe, Rollenrechte, Backups und Datenlöschung dokumentiert werden.

## Status

**Prototyp** – lokal getestet.

Die Anwendung eignet sich derzeit zur Demonstration und Weiterentwicklung. Sie ist nicht vollständig produktionsbereit.

## Bekannte Einschränkungen

- Antwortentwürfe können fehlerhaft, unvollständig oder unpassend sein.
- Die Qualität hängt vom verwendeten Modell, Prompt und bereitgestellten Kontext ab.
- Die Funktionalität kann je nach lokaler Konfiguration abweichen.
- Eine DSGVO-Konformität wird weder überprüft noch garantiert.

## Mitwirken

Verbesserungsvorschläge und Issues sind willkommen.

Bitte veröffentlichen Sie in Issues, Pull Requests oder Commits keine:

- echten Kundendaten,
- Telegram-Tokens,
- API-Schlüssel,
- persönlichen Zugangsdaten oder
- vertraulichen Dokumente.

## Lizenz

Für dieses Projekt wurde noch keine Lizenz festgelegt.

## Hinweis

Dieses Projekt ist eine Demonstration und keine Garantie für DSGVO-Konformität. Vor einem produktiven Einsatz sind eine rechtliche Prüfung, ein geeignetes Datenverarbeitungsverzeichnis und eine technische Datenschutzprüfung erforderlich.
