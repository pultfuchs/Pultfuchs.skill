# Änderungen

Neueste Version oben. Bei jeder Änderung an den Befehlen: Version in `plugins/stundenwerk/.claude-plugin/plugin.json` erhöhen, hier eintragen **und** den Abschnitt in `plugins/stundenwerk/skills/neuigkeiten/SKILL.md` aktualisieren.

## 2.0.3 – 2026-12-15
- **BW Kursstufe:** § 7 AGVO (zuletzt geändert 4.2.2025): GFS in drei gewählten Fächern in Halbjahr 1–3, vierte freiwillig; Klassenarbeiten Leistungsfächer mind. 2/Halbjahr (4. HJ: 1), Basisfächer mind. 1/Halbjahr. Marker gestrichen.
- **BY Mittelschule:** § 12 MSO (Text gilt ab 15.12.2026): keine Zahl je Fach, Festlegungen der Lehrerkonferenz; Projektarbeit Jgst. 5–7. Marker gestrichen.
- **SN Oberschule:** VwV Klassenarbeiten Oberschulen gilt weiter (Sammel-VwV vom 9.12.2025); Mindestzahlen D/M 4 (Kl. 10: 3), E 3; mind. 2 Komplexe Leistungen je Schuljahr; Rückgabe ≤ 14 Tage (§ 24a Abs. 4 SOOSA, Fassung ab 1.8.2026). Marker gestrichen.
- **SL:** Erlass vom 9.7.2024 amtlich bestätigt über § 14 GemSVO (Stand 16.6.2026); Höchstzahlen weiter nur aus dem Abdruck der Amtsblattseiten, Marker bleibt.
- Offen: NI (Erlass „Schriftliche Arbeiten“ nicht in Kraft) und SL-Höchstzahlen. Belege: zweiter Nachtrag in `docs/pruefung-laenderprofile-2026-12.md`.

## 2.0.2 – 2026-12-15
- **Gegenlesen am amtlichen Text** (Landesrechtsdatenbanken BE, BW, HE, MV, TH; amtliche PDF SH; MK-Unterlagen NI): 10 von 12 nur aus Abdrucken belegten Stellen bestätigt bzw. berichtigt, „[prüfen]“ gestrichen. Offen bleiben SL (Amtsblatt-Server nicht erreichbar) und NI (Neufassung des Erlasses nicht verkündet).
- **BW:** GFS amtlich „gleichwertige Feststellung von Leistungen“; Pflicht nur am Gymnasium ab Kl. 7 (Aufbaugymnasium ab Kl. 8, berufliches Gymnasium), an WRS/RS/GMS Kl. 8/9 freiwillig; Präsentation und Reflexionsgespräch bei Leistungen außerhalb des Unterrichts (§ 9 Abs. 5 NVO, Stand 8.4.2026). `praesentation` entsprechend berichtigt. Dazu § 8 NVO: Klassenarbeiten max. 1 pro Tag und 3 pro Woche (Soll), Wiederholungsarbeiten i. d. R. bis 20 Minuten; die frühere Angabe „ohne Ankündigung“ steht nicht in der NVO und ist gestrichen.
- **TH:** § 58 ThürSchulO in der Fassung vom 6.6.2025: Klassenarbeiten und komplexe Leistungen, Kurzkontrollen; mind. 3 Leistungsnachweise je Halbjahr und Fach; Sek I mind. 1 Klassenarbeit je Halbjahr in D, M, 1. Fremdsprache; max. 1 Klassenarbeit an zwei aufeinanderfolgenden Unterrichtstagen.
- **NI:** RdErl. „Schriftliche Arbeiten“ (2012) laut MK seit 31.7.2017 außer Kraft; Grenzen nur noch als Orientierung.
- **HE:** VOGSV zuletzt geändert 22.6.2026; Ankündigung 5 Unterrichtstage, Rückgabe i. d. R. nach spätestens 3 Unterrichtswochen. **SH:** Korrekturzeit max. 4 Unterrichtswochen. **MV:** Gymnasium Jgst. 7–12. **BE:** keine Sport-Ausnahme bei Kurzkontrollen; § 20 GsVO bestätigt.
- Belege: Nachtrag in `docs/pruefung-laenderprofile-2026-12.md`.

## 2.0.1 – 2026-12-15
- **Länderprofile geprüft:** Alle 36 „[prüfen]“-Stellen am 14./15.12.2026 gegen Landesrecht abgeglichen: 11 bestätigt, 25 korrigiert oder ergänzt. Fundstellen mit Fassung stehen jetzt in den Zeilen.
- **Wochenhöchstzahlen korrigiert:** BB, MV, SH und SL max. 2 pro Woche (vorher 3 bzw. offen); HH max. 2 pro Woche und 7 pro Monat, keine Tagesgrenze in der Sek I; TH max. 1 Klassenarbeit an zwei aufeinanderfolgenden Tagen.
- **Neue Regelwerke eingearbeitet:** BY GSO/RSO/MSO ab 1.8.2026, MV LeistBewVO vom 8.6.2026, BB Sek I-V vom 6.8.2026, SH Erlass „Leistungsnachweise in der Sekundarstufe I“ 2025, SL Leistungsbewertungserlass 2024, NRW § 132b SchulG (PRIMUS).
- **Begriffe für kürzere Überprüfungen** ergänzt: BE schriftliche Kurzkontrollen, BB und MV schriftliche Lernerfolgskontrollen, SN Kurzkontrollen, SL schriftliche Überprüfung; Bayern: Mittelschule kennt keine Schulaufgaben.
- **Stand-Zeile** mit Datum oben in jedem Länderprofil; `unterricht` kennzeichnet Fristen und Höchstzahlen als „[aktuelle Fassung prüfen]“, wenn der Stand älter als ein Schuljahr ist.
- **telli heißt AIS.chat** (seit 19.5.2026) in allen Profilen; Microsoft Copilot in BY gestrichen (kein amtlicher Beleg); ST um emuKI ergänzt.
- 12 Stellen, deren Wortlaut nur aus Abdrucken stammt, behalten „[prüfen]“ bis zum Abgleich am amtlichen Text. Bericht mit allen Quellen: `docs/pruefung-laenderprofile-2026-12.md`.
- `klassenarbeit`: Begriff „Schulaufgabe“ nur für Gymnasium und Realschule in Bayern; `praesentation`: Kolloquium nur, wenn Land oder Schule es vorsehen.

## 2.0.0 – 2026-12-14
- **Neuer Name: Pultfuchs** (bisher Stundenwerk). Grund: Die Wortmarke „Stundenwerk“ wurde am 08.07.2026 von Dritten beim DPMA angemeldet (Klassen 9, 35, 42).
- Plugin heißt `pultfuchs`, Befehle `/pultfuchs:…`. `marketplace.json` enthält `renames: { "stundenwerk": "pultfuchs" }`, damit bestehende Installationen automatisch umziehen.
- Marketplace-Name (`stundenwerk`) und Plugin-Ordner (`plugins/stundenwerk`) bleiben vorerst gleich, damit Updates und die Listung im Claude-Verzeichnis nicht abreißen. Installation jetzt: `pultfuchs@stundenwerk`.
- Repository umgezogen: jetzt `pultfuchs/Pultfuchs.skill`. Die alte Adresse `stundenwerk-skill/Stundenwerk.skill` leitet weiter.
- Im Claude-Verzeichnis ist 2.0.0 noch nicht live: Die Namensänderung braucht eine Freigabe durch Anthropic (beantragt). Bis dahin bleibt dort Stundenwerk 1.3.4.
- Neues Logo und neue Wortmarke.
- Vorlage (`/einrichten`, Regeln, `CLAUDE.md`) auf den neuen Namen umgestellt. Bereits installierte Regeln aktualisieren sich nicht von selbst, siehe `neuigkeiten` unter „Zu tun“.

## 1.3.4 – 2026-12-14
- Weitere Anpassung an die Richtlinien des Claude-Verzeichnisses: Begriffe wie „Portal“, „Download“ oder „Verweis“ im Plugin-Text ersetzt, zusätzliche Link-Felder aus `plugin.json` entfernt (Datenschutz und Lizenz stehen in der README des Repos).

## 1.3.3 – 2026-12-14
- Weitere Anpassung an die Richtlinien des Claude-Verzeichnisses: keine Lizenzdatei mit Webadressen mehr im Plugin-Ordner (Lizenz steht in `plugin.json` und im Repo), Verzeichnis-Links zeigen auf Abschnitte der README statt auf Dateien.

## 1.3.2 – 2026-12-14
- Anpassung an die Richtlinien des Claude-Verzeichnisses: Der Plugin-Ordner enthält keine Installationsschritte, Shell-Befehle, Webadressen, E-Mail-Adressen oder Namen von Agenten- und Einstellungsdateien mehr. Installation und Links stehen weiter in der README des Repos.
- Profile heißen jetzt `Schulprofil.md`, `Fachprofil.md` und `Klassenprofil.md`; `/stundenwerk:neue-klasse` legt sie so an. Bestehende Profile aus der Ordnervorlage funktionieren weiter.
- `sichern` beschreibt die Sicherung ohne konkrete Befehle.

## 1.3.1 – 2026-11-25
- **Sprache passend zur Klassenstufe:** neue Datei `unterricht/sprache.md` mit Richtwerten von Klasse 1 bis zur Oberstufe, Regeln für Arbeitsaufträge, Operatoren in Schülersprache, Aufbau von Fach- und Bildungssprache, Unterschied Einfache/Leichte Sprache (DIN 8581-1, DIN SPEC 33429), Lesbarkeits-Abschätzung (Wiener Sachtextformel) und Sprach-Check
- **Klarer Schreibstil:** neue Datei `unterricht/schreibstil.md` für Texte an Eltern und Kollegium (ohne Floskeln, aufgeblasene Wörter und typische KI-Muster)
- Alle Befehle mit verbindlichem Abschnitt „Sprache und Aufgabenstellung“ bzw. „Schreibstil“
- Klarere Anweisungen in `stunde` (Aufbau des Arbeitsblatts, Stundenziel in Schülersprache), `klassenarbeit` (Kopf, Version B, nur eingeführte Begriffe, Zeitschätzung), `kurztest`, `differenzieren` (Sprache je Niveau, DaZ-Hilfen), `tafelbild`, `vertretung`, `berichtigung`, `elternbrief`
- `evidenz.md` um Gestaltung von Text und Bild (Mayer), Scaffolding (Gibbons, Leisen), Bildungssprache (Gogolin & Lange) und Verständlichkeit (Langer, Schulz von Thun & Tausch) ergänzt
- Regeln `qualitaet.md` und `arbeitsblatt-layout.md` in der Vorlage angepasst

## 1.3.0 – 2026-11-25
- **Neuer Name: Stundenwerk** (Arbeitstitel waren „Kreide“ und „Klassenkompass“; beide geändert, weil es diese Namen schon gibt). Befehle: `/stundenwerk:…`, Installation: `stundenwerk@stundenwerk`
- **Qualitätsregeln** in allen Befehlen: nichts erfinden, Herkunft kennzeichnen (Beleg – anerkannt – Vorschlag – [prüfen]), bei Unklarheiten zuerst nachfragen (max. 3 Fragen), verständlich schreiben, Lösungen nachrechnen, „Bitte prüfen:“ am Ende
- Neu: `unterricht/qualitaet.md` und `unterricht/evidenz.md` (gut belegte Prinzipien mit Quellen)
- Neue Regel `qualitaet.md` für jedes Gespräch (wird mit `/einrichten` installiert)
- Lizenz: Inhalte CC BY-NC-SA 4.0 (kostenlos für Lehrkräfte, Ausnahme ohne SA auf Anfrage), kommerzielle Lizenz und Kooperationen (`KOMMERZIELL.md`), Skripte MIT, Name und Logo geschützt (`MARKE.md`), Beitragsvereinbarung

## 1.2.0 – 2026-11-25
- **Bundesweit**: Länderprofile für alle 16 Bundesländer (`skills/unterricht/laender/`), Skill `unterricht-bw` → `unterricht`
- Neu: `_Schule/Landesvorgaben.md` für eigene, geprüfte Angaben (Vorrang vor dem Länderprofil)
- `/einrichten` fragt das Bundesland ab
- Umbenannt: `wiederholungsarbeit` → `kurztest`, `gfs` → `praesentation`, `_Bildungsplan/` → `_Lehrplan/`
- Marketplace heißt jetzt `stundenwerk` (Installation: `stundenwerk@stundenwerk`)

## 1.1.0 – 2026-11-24
- Neu: automatische Updates über den Plugin-Marketplace `stundenwerk`
- Neu: `/stundenwerk:neuigkeiten` zeigt, was sich geändert hat
- Neu: `/stundenwerk:neue-klasse`, `/stundenwerk:sichern`
- `/einrichten` installiert das Plugin und richtet Zugriff und Datenschutz-Sperren ein
- Neuer Name: **Stundenwerk** (Plugin `stundenwerk`, Marketplace `stundenwerk`), Befehle heißen `/stundenwerk:…` (z. B. `/stundenwerk:klassenarbeit`)
- Logo in `assets/`

## 1.0.0 – 2026-11-24
- Erste Version: 22 Befehle, Rules für Datenschutz, Klassenarbeiten und Arbeitsblätter, Vorlagen für Schule, Fach und Klasse
