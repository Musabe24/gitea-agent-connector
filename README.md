# Gitea Agent Connector

**Quellstand:** Spezifikation und Implementierungsplan. In diesem Branch gibt es noch keinen Dienst, kein Docker-Image und keinen Installationsweg. Die Dateien dokumentieren beabsichtigtes Verhalten, keinen verifizierten Produktivbetrieb.

| Dokument | Zweck |
| --- | --- |
| [Produktanforderungen](GITEA_AGENT_REQUIREMENTS.md) | Was der Connector tun soll, welche Gitea-Ereignisse zählen und welche Grenzen gelten. |
| [Implementierungsplan](GITEA_AGENT_IMPLEMENTIERUNGSPLAN.md) | Technische Umsetzung und Arbeitsreihenfolge. |
| [Repository-Regeln](AGENTS.md) | Arbeitsregeln für Änderungen an diesem Repository, nicht die Laufzeitkonfiguration. |

## Zentrale Entscheidungen

Ein Container betreibt eine Agent-Identität mit eigener Gitea-Berechtigung. V1 beginnt mit Polling für exakte Erwähnungen, dauerhafter FIFO-Warteschlange und genau einem aktiven Vorgang. Das Sprachmodell ist über einen konfigurierbaren OpenAI-kompatiblen Endpunkt austauschbar. Der Connector selbst muss erlaubte Aktionen, Limits und Berechtigungen erzwingen; das Sprachmodell erteilt keine Berechtigungen. Es ist kein dauerhaftes LLM-Gedächtnis vorgesehen.

## Erste Abnahme

Zuerst gegen eine isolierte Testinstanz prüfen: exakte Erwähnung versus Zitat/ähnlicher Name, Wiederholung desselben Ereignisses für Idempotenz, Neustart bei wartendem Job und verweigerte Aktion außerhalb des erlaubten Repos. Erst danach Laufzeit- und Schreibzugriffe erproben. Tokens, Hostdaten und echte Vorgänge gehören weder in Beispieldateien noch in öffentliche Logs.
