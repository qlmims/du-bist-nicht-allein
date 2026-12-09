# Lokale Antworten statt KI – Design

## Absicht
Die Antwortfunktion soll auch ohne Claude-Artifact-Laufzeit funktionieren, ohne Server, ohne Kosten und ohne dass Texte das Gerät verlassen.

## Ziele
- Die fünf Antwortarten bleiben: Keine Antwort, Nur zuhören, Fragen zum Nachdenken, Lösungsansätze, Passende Hilfe.
- Die Antwort wird im Browser aus vorbereiteten Bausteinen (DE/EN) zusammengesetzt, anhand von Stimmung, Stärke, Themen-Chips und Stichwörtern im Text.
- Krisenhinweise (Regex `R`) haben in jeder Antwortart Vorrang: Telefonseelsorge 116 123, Notruf 112.
- Knopf „Andere Formulierung“ wählt neue Bausteine.
- Kennzeichnung: automatisch aus vorbereiteten Texten, kein Mensch, keine KI, kein Ersatz für Beratung.

## Nicht-Ziele
- Keine Zitate aus dem Text der Person.
- Kein Server, keine KI, keine Speicherung über die bestehenden Einträge hinaus.

## Ansätze
1. **Lokale Bausteine (gewählt):** kein Datenabfluss, keine Kosten, vorhersehbar; weniger individuell.
2. Eigener KI-Server (Supabase oder Cloudflare + Claude API): individuell, aber API-Schlüssel, Kosten, Datenübertragung an Anthropic. Verworfen.

## Umsetzung
- `window.claude`-Code, Prompt und KI-Hinweise entfernen; Texte „wird an Claude gesendet“ / „es sei denn, du bittest um eine Antwort“ anpassen.
- Neues Modul in `index.html`: Themen aus Chips und Stichwörtern ermitteln, Bausteine je Antwortart, Zufallsauswahl.
- README aktualisieren.
