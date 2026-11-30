# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist eine Sammlung von YAML-Vorlagen zum Übernehmen, kein Produkt mit
Bereitschaftsdienst. Eine Antwort kann ein paar Tage dauern. Ein Dankeschön
gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release.

## Angriffsfläche

Hier läuft nichts. Was hier liegt, sind Vorlagen, die **jemand in seine eigene
Home-Assistant-Konfiguration übernimmt** — dort laufen sie dann mit allem, was
Home Assistant darf. Genau deshalb sind zwei Stellen erklärungsbedürftig:

- **SQL gegen die Recorder-Datenbank.**
  [`examples/sql_sensors.yaml`](examples/sql_sensors.yaml) fragt die
  Recorder-Datenbank direkt ab. Die Abfragen sind lesend und enthalten keine
  Eingaben von außen — die `person.*`-Entitäten stehen fest im YAML. Wer eine
  dieser Abfragen so anpasst, dass Werte von außen hineingeraten, baut sich
  eine Injektionsstelle. Das ist dann eine Änderung am eigenen System, kein
  Fehler dieser Sammlung — aber wenn **die hier gezeigte Vorlage** eine
  solche Stelle schon enthält, ist das eine echte Meldung.
- **`shell_command` für das Monatsarchiv.**
  [`examples/automations/monthly-archive.yaml`](examples/automations/monthly-archive.yaml)
  schreibt die Zahlen des Vormonats in eine JSONL-Datei. Dabei geht JSON durch
  eine Shell, und das ist die klassische Stelle für einen Anführungszeichen-
  Fehler. Die Vorlage ist genau dafür gebaut, diesen Fehler **nicht** zu
  machen; der Kopfkommentar der Datei erklärt, wie. Wenn Sie dort eine Lücke
  finden, ist das der wertvollste Fund, den dieses Repository zu bieten hat.

Es wird kein Port geöffnet, kein Dienst betrieben und nichts aus dem Netz
nachgeladen.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Alle Beispiele werden geprüft, nicht nur abgelegt | `.github/workflows/validate.yml`, `scripts/` |
| Die Shell-Übergabe ist bewusst gebaut und im Kopfkommentar begründet | `examples/automations/monthly-archive.yaml` |
| SQL ohne Eingaben von außen, nur feste Entitäten | `examples/sql_sensors.yaml` |
| Verweise werden geprüft | `.github/workflows/link-check.yml` |
| Dependabot-Sicherheitswarnungen und private Meldung | Repository-Einstellungen |
