---
name: neuigkeiten
description: Zeigt, was in der aktuellen Version der Schul-Befehle neu ist und ob etwas zu tun ist. Nutzen, wenn die Lehrkraft fragt, was neu ist, was sich geändert hat oder welche Version installiert ist.
---

> **Qualität (verbindlich):** Nichts erfinden – keine Studien, Zahlen, Lehrplan-Nummern, Paragrafen oder Quellen ohne Beleg; Unsicheres offen sagen und mit „[prüfen]“ kennzeichnen. Fehlen Angaben, die das Ergebnis inhaltlich verändern, oder widersprechen sich Anfrage und Dateien: **zuerst nachfragen** (max. 3 kurze Fragen), statt zu raten. Pädagogische Begründungen nur mit gut belegten Prinzipien (Skill `stundenwerk:unterricht`, `evidenz.md`). Verständlich für die Zielgruppe schreiben, Lösungen nachrechnen, am Ende „Bitte prüfen:“ mit offenen Punkten. Sprache: Schülermaterial passend zur Klassenstufe nach `sprache.md`, Texte für Erwachsene nach `schreibstil.md`. Ausführlich: `qualitaet.md` im Skill `stundenwerk:unterricht`.

Zeige der Lehrkraft in einfacher Sprache, was neu ist. Nutze genau die Angaben unten, erfinde nichts dazu.
Danach: Wenn unter „Zu tun“ etwas steht, biete an, es direkt zu erledigen.

## Aktuelle Version: 1.3.3 (14.12.2026)

Kleine technische Anpassungen für das Claude-Verzeichnis. Für dich ändert sich nichts.

## Version 1.3.2 (14.12.2026)

**Geändert**
- Neue Klassen bekommen ihr Profil jetzt in der Datei `Klassenprofil.md`, neue Fächer in `Fachprofil.md`. Deine bisherigen Profile funktionieren weiter, du musst nichts ändern.

## Version 1.3.1 (25.11.2026)

**Neu: Sprache passend zur Klasse**
- Arbeitsblätter, Klassenarbeiten und Tests richten sich jetzt nach Klassenstufe, Niveau und Sprachstand deiner Klasse: kurze, klare Arbeitsaufträge mit dem Operator am Anfang, ein Auftrag pro Satz.
- Neue Fachbegriffe werden beim ersten Mal erklärt und danach immer gleich benannt. Bei neuen Themen gibt es einen Wortspeicher.
- Vereinfacht wird nur die Sprache, nicht der Fachinhalt.
- Nach jedem Material steht im Chat eine Zeile, für welche Klassenstufe die Sprache gedacht ist und welche Fachbegriffe neu sind.
- Elternbriefe und andere Texte für Erwachsene sind knapper und klarer, ohne Floskeln.

**Zu tun (1.3.1)**
- Die Regeln für normale Gespräche wurden angepasst. Wie du sie aktualisierst, steht in der Anleitung des Projekts im Abschnitt „Updates und Neuigkeiten“. Die Befehle selbst aktualisieren sich automatisch.

## Version 1.3.0 (25.11.2026)

**Neu: Qualitätsregeln**
- Stundenwerk erfindet nichts: keine Studien, Zahlen, Lehrplan-Nummern oder Paragrafen ohne Beleg. Unsicheres wird mit „[prüfen]“ markiert.
- Pädagogische Vorschläge werden mit gut belegten Lernprinzipien begründet (z. B. Abrufübung, verteiltes Üben).
- Fehlen wichtige Angaben, fragt Stundenwerk zuerst nach (höchstens 3 kurze Fragen), statt zu raten.
- Am Ende längerer Ergebnisse steht „Bitte prüfen:“ mit den Punkten, die du gegenlesen solltest.

**Zu tun (1.3.0)**
- Damit die Regeln auch in normalen Gesprächen ohne Befehl gelten: siehe Anleitung des Projekts, Abschnitt „Updates und Neuigkeiten“.

## Version 1.2.0 (25.11.2026)

**Neu: Stundenwerk gilt für alle 16 Bundesländer**
- Länderprofile mit Lehrplan-Portal, Schularten, Abschlüssen und Regeln für Leistungsnachweise (z. B. Schulaufgabe in Bayern).
- Eigene, geprüfte Angaben in `_Schule/Landesvorgaben.md` haben Vorrang.
- Umbenannt: `/stundenwerk:kurztest` (vorher Wiederholungsarbeit), `/stundenwerk:praesentation` (vorher GFS), Ordner `_Lehrplan/` (vorher `_Bildungsplan/`).

**Zu tun (1.2.0)**
- Im Schulprofil die Zeile „Bundesland: …“ ergänzen, falls sie fehlt.
- Ordner `_Bildungsplan/` in den Fächern in `_Lehrplan/` umbenennen (Claude kann das für dich tun).

## Version 1.1.0 (24.11.2026)

**Neu**
- Die Befehle aktualisieren sich jetzt automatisch, wenn Auto-Update eingeschaltet ist.
- `/stundenwerk:neuigkeiten` (dieser Befehl) zeigt Änderungen an.
- `/stundenwerk:neue-klasse` legt neue Klassen- oder Kursordner an.
- `/stundenwerk:sichern` erstellt eine Sicherungskopie des Schulordners.
- Das Paket heißt jetzt **Stundenwerk**. Alle Befehle beginnen mit `stundenwerk:`, z. B. `/stundenwerk:klassenarbeit`. Tipp: `/` tippen und den Anfang des Namens eingeben.

**Zu tun**
- Falls noch nicht geschehen: automatische Updates einschalten (siehe Anleitung des Projekts).
- Wer vorher Version 1.0 hatte: doppelte alte Befehle ohne Vorsilbe entfernen (siehe Anleitung des Projekts).

## Frühere Versionen
- 1.0.0 (24.11.2026): erste Version mit 22 Befehlen (nur Baden-Württemberg).

## Schreibstil (verbindlich)
Texte für Eltern, Kollegium oder die Lehrkraft nach `schreibstil.md` (Skill `stundenwerk:unterricht`) schreiben: Ergebnis zuerst, alle Fakten (Was? Wann? Wo? Wer? Was ist zu tun, bis wann?), aktiv formulieren, keine Floskeln und keine aufgeblasenen Wörter, Fettdruck nur für Fristen, Beträge und Treffpunkte. Vor der Ausgabe die Prüfschritte aus `schreibstil.md` durchgehen.
