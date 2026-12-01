# Ellis Schlaf-Tracker – Übersicht

**Adresse:** https://syuux77.github.io/schlaf-tracker/ (GitHub Pages)

## Was die App kann
- Start/Stopp für Schläfchen und Nachtschlaf, nächtliche Wachphasen
- Schlafempfehlung (Fenster für Schläfchen und Bettzeit, passt sich nach ca. 1 Woche an Elli an)
- Woche: Zeitstrahl, Durchschnittswerte, Vergleich vor unruhigen und ruhigen Nächten
- Einträge bearbeiten/nachtragen, Sicherung herunterladen/laden

## Wer macht was
| Wer | Aufgabe | Im Restaurant |
|---|---|---|
| Claude | Schreibt den Code und legt jede Änderung bei GitHub ab | Koch, der Rezepte schreibt |
| GitHub | Bewahrt den Code mit allen Versionen auf (privates Repository `schlaf-tracker`) | Rezeptbuch |
| GitHub Pages | Stellt die App unter einer Adresse bereit, aktualisiert sie bei jeder Änderung an `main` | Küche und Service |

Kein Supabase, kein Vercel: **Die Daten liegen nur auf dem jeweiligen Handy** (Browser-Speicher). Nichts davon landet bei GitHub.

## Kosten / Grenzen
Kostenlos. GitHub Pages braucht bei einem kostenlosen Konto ein **öffentliches** Repository (der Code ist dann sichtbar, die Schlafdaten nicht).

## Wichtig
- Auf dem iPhone über Safari → Teilen → „Zum Home-Bildschirm“ installieren und immer darüber öffnen.
- Christian und Lisa haben getrennte Daten. Übertragen geht über „Sicherung herunterladen“ → Datei schicken → „Sicherung laden“.
- Wird die App gelöscht oder der Safari-Verlauf samt Website-Daten gelöscht, sind die Einträge weg – vorher Sicherung herunterladen.

## Verlauf
- 30.11.2026: Erste Version (aus dem Claude-Tracker übernommen, lokale Speicherung, App-Symbol, offline nutzbar, GitHub Pages)
- 30.11.2026: Bedienung überarbeitet (Leiste unten, Schnellknöpfe, Uhrzeit-Rad, einfacheres Nachtragen), Resümee morgens/abends mit recherchierten Tipps
- 30.11.2026: Nachtbewertung (3 Smileys, altersgerechte Stichwörter, Notiz) mit Auswertung in der App und persönlichen Tipps
- 01.12.2026: Farbige, antippbare Karten zum Ändern, automatische Nachtansicht ab 19 Uhr, Tagesereignisse im Abend-Resümee (fließen in die Auswertung ein)
- 01.12.2026: Knopf „Uhrzeit“ ohne Punkte
- 01.12.2026: Eigene Karte „Letzte Nacht“ mit Mond und Bewertungsfarbe (grün/lila/rosa)
- 01.12.2026: Richtwerte wachsen mit Ellis Alter (Geburtsdatum 13.11.2025, 10 Monate bis 3 Jahre); Beschriftung im Wochen-Zeitstrahl repariert
- 01.12.2026: Profile: Elli (13.11.2025) und Olivia (11.07.2026), weitere hinzufügbar; Richtwerte ab Babyalter (3–4 Schläfchen), altersgerechte Tipps

## Nächste Schritte
- GitHub Pages einschalten (Settings → Pages → Branch `main`, Ordner `/ (root)`) und auf dem Handy installieren
- Später möglich: gemeinsame Daten über Supabase, Push-Erinnerungen

## Wenn etwas nicht funktioniert
Screenshot an Claude. App ganz schließen und neu öffnen (lädt die neueste Version). Unter „Actions“ im Repository prüfen, ob die Veröffentlichung durchgelaufen ist.
