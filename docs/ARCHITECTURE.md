Technische Architektur

Übersicht

Der KI-Anfragen-Assistent verwendet n8n zur Steuerung des Workflows, Ollama zur lokalen KI-Verarbeitung und Telegram zur manuellen Prüfung der Antwortentwürfe.

Komponenten

Chat Trigger: Empfängt eine eingehende Anfrage.

Basic LLM Chain: Übergibt die Anfrage an das Sprachmodell.

Ollama: Erstellt einen Antwortentwurf lokal.

Telegram: Sendet den Entwurf zur menschlichen Prüfung.

Datenfluss

Anfrage wird empfangen.

n8n startet den Workflow.

Das lokale Sprachmodell verarbeitet die Anfrage.

Ein Antwortentwurf wird erstellt.

Telegram erhält den Entwurf zur Prüfung.

Ein Mensch entscheidet über die weitere Verwendung.

Sicherheitsprinzip

Es erfolgt kein automatischer Versand von Antworten an Kunden. Zugangsdaten werden separat verwaltet und nicht in der Projektvorlage gespeichert.
