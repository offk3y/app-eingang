# OFFK3Y-Kurier – Eingang des Code-Hauses

Hier liegt nur das **Programm** des OFFK3Y-Kuriers für das iPhone – keine Daten.
Von hier wird nichts direkt ausgeliefert: [offk3y/app](https://github.com/offk3y/app) prüft jede Fassung (`pruefen.py`) und
veröffentlicht sie nur, wenn der Offline-Server sie unterschrieben hat.
Nachrichten gehen Ende-zu-Ende verschlüsselt über den Daten-Server offk3y.de; der Server liefert kein Programm mehr aus.

**Offline unterschrieben.** Jede Fassung steht in `siegel.txt`: die SHA-256-Prüfsumme jeder Datei, unterschrieben mit dem
Siegel des Offline-Servers (ECDSA P-256), der nie im Internet ist. Der Kurier (`sw.js`) übernimmt eine neue Fassung nur,
wenn Unterschrift und alle Prüfsummen stimmen und die Fassung nicht älter ist als die bisherige.

Diese Fassung: `v1798391352`

## Selbst prüfen

1. `siegel.txt` laden. Zeile 1: `OFFK3Y-SIEGEL 2`, Zeile 2: `sig <Unterschrift>` (base64url, r||s, 64 Byte),
   danach der INHALT: `v <Fassung>` und je Datei `<sha256> <pfad>`.
2. Unterschrift prüfen (ECDSA P-256 mit SHA-256) über den Text
   `OKKS2|` + sha256hex(INHALT) + `|` + Fassung
   mit dem öffentlichen Siegel des Offline-Servers (roh, base64url):
   `BMNRDhpmtGuA-IdfqRfDyZlI5jg6M-IUqLnIdpYR-1vE47nr3ROSIXg8IBSTR8Jb0o677lsjIulzV-3cTZjT_vY`
3. Jede Datei dieser Seite laden und ihre SHA-256 mit der Liste vergleichen (`sha256sum`).

Weicht etwas ab: den Kurier nicht öffnen und dem OFFK3Y-Team Bescheid geben.
