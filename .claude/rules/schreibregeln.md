# Schreibregeln

Diese Regeln gelten für Code-Kommentare, Commits, Pull Requests und Issues. Sie sind verbindlich.

## Code-Kommentare

- Kommentare beschreiben den aktuellen Zustand des Codes. Sie beschreiben nie seine Entstehung oder Änderungshistorie.
- In Kommentaren verboten sind:
  - Zeitwörter wie „jetzt“, „neu“, „nun“ und „früher“
  - Änderungsvokabular wie „geändert“, „Fix für“, „hinzugefügt, weil“ und „Update:“
  - Vergleiche mit alten Lösungen wie „statt X verwenden wir“
  - Bezüge auf Absprachen wie „wie besprochen“
  - Hinweise auf Tickets oder Sessions ohne fachlichen Grund
- Kommentiere das Warum: nicht offensichtliche Gründe, Randfälle, externe Zwänge und Workarounds samt Begründung. Kommentiere nicht das Was. Selbsterklärender Code bekommt keinen Kommentar.
- Wer Code ändert, passt veraltete Kommentare an oder löscht sie. Ergänze keine Kommentare, die die Änderung erklären.

## Commits

- Format: Conventional Commits mit den Typen `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `build`, `ci`.
- Betreff im Imperativ, höchstens 72 Zeichen, ohne Punkt am Ende.
- Body nur, wenn das Warum nicht aus dem Diff hervorgeht. Kein Arbeitsprotokoll.
- Keine `Co-Authored-By`-Zeile, kein „Generated with Claude Code“, keine Emojis.

## Pull Requests

- Aufbau:
  1. Zusammenfassung (1–3 Sätze)
  2. Motivation
  3. wesentliche Änderungen
  4. Testhinweise
  5. Breaking Changes, falls vorhanden
- Kein Erzählstil („Zuerst habe ich …, dann …“), keine Auflistung jeder Datei, keine Selbstbewertung wie „robust“, „umfassend“ oder „sauber“.
- Kein Attributions-Footer, keine Emojis.
- Gibt es `.github/pull_request_template.md`, wird dieses Template verwendet.

## Issues

- Aufbau:
  1. Problem
  2. erwartetes und tatsächliches Verhalten
  3. Schritte zur Reproduktion
  4. Umgebung
  5. Akzeptanzkriterien
- Sachlich und knapp. Lösungsvorschläge nur, wenn sie ausdrücklich gewünscht sind.
- Gibt es `.github/ISSUE_TEMPLATE/`, wird die passende Vorlage verwendet.

## README-Hinweis zur KI-Unterstützung

- Die `README.md` endet mit genau einem Abschnitt „Entwicklung mit KI-Unterstützung“. In englischen READMEs heißt er „Development with AI assistance“.
- Dieser Abschnitt bleibt immer der letzte der Datei. Neue Abschnitte kommen davor.
- Der Abschnitt wird nicht dupliziert und nicht in Commits oder PRs wiederholt.
