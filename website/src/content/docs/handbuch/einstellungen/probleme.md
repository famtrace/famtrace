---
title: Hilfe bei Problemen
description: Lösungen nach Fehlerbild, vom Projekt, das sich nicht öffnet, bis zu falschen Umlauten.
sidebar:
  order: 6
---

## Projekt lässt sich nicht öffnen

Erscheint **Projekt konnte nicht geöffnet werden**, lesen Sie die Meldung.

- Die Meldung nennt eine **Sicherungskopie**: Vor dem Umstellen auf eine neue Version ließ sich keine Kopie anlegen. Prüfen Sie, ob auf dem Laufwerk genug Platz ist und ob Sie in den Projektordner schreiben dürfen.
- Das Projekt ist **bereits in einem anderen Famtrace-Fenster oder auf einem anderen Computer geöffnet**: Lesen Sie den Abschnitt „Meldung: Projekt ist bereits geöffnet“. Ein Projekt lässt sich nur einmal gleichzeitig öffnen, damit sich zwei Fenster nicht gegenseitig überschreiben.
- Die Projektdatei ist **beschädigt**: Lesen Sie den Abschnitt „Meldung: Projektdatei ist beschädigt“.
- Die Meldung nennt einen unerwarteten Fehler: Klappen Sie **Technische Details** auf und klicken Sie auf **Details kopieren**. Bewahren Sie den Text zusammen mit dem Protokoll auf.

Solange ein Projekt geöffnet ist, liegt daneben eine kleine Datei mit der Endung `.famtrace.lock`. Famtrace entfernt sie beim Schließen. Bleibt sie nach einem Absturz liegen, stört sie nicht.

## Meldung: Projekt ist bereits geöffnet

So geht es weiter:

- Schließen Sie das andere Famtrace-Fenster, auch auf anderen Computern.
- Ist keines zu sehen, läuft Famtrace vielleicht unsichtbar weiter. Starten Sie den Computer neu.
- Liegt das Projekt auf einem Netzlaufwerk und ist der andere Computer abgestürzt oder ohne Strom, warten Sie ein paar Minuten und versuchen Sie es erneut.

Klicken Sie danach auf **Erneut versuchen**.

Nach einem Stromausfall oder Absturz an Ihrem eigenen Computer müssen Sie nichts tun. Öffnen Sie das Projekt wie gewohnt.

## Meldung: Projektdatei ist beschädigt

Kurz nach dem Öffnen prüft Famtrace die Projektdatei im Hintergrund. Schäden entstehen zum Beispiel durch ein defektes Laufwerk oder einen abgezogenen USB-Stick. Erscheint **Projektdatei ist beschädigt**, ändern Sie im Projekt nichts mehr.

1. Klicken Sie auf **Zur Sicherung**.
2. Famtrace prüft Ihre Sicherungen und empfiehlt die neueste ohne Schaden. Klicken Sie oben auf **Wiederherstellen**. Mehr dazu unter [Wenn die Projektdatei beschädigt ist](/famtrace/handbuch/einstellungen/sicherung/#wenn-die-projektdatei-beschädigt-ist).

Öffnet sich das Projekt gar nicht erst, klicken Sie auf dem Startbildschirm auf **Sicherung wiederherstellen…** und legen Sie aus der Sicherung ein neues Projekt an.

Von einer beschädigten Projektdatei legt Famtrace keine Sicherung an und löscht dann auch keine älteren. Ihre bisherigen Sicherungen bleiben also erhalten. Kopieren Sie die beschädigte Datei an einen sicheren Ort, wenn Sie noch keine Sicherung haben.

## Versehentlich gelöscht

Personen, Familien, Ereignisse, Quellen, Orte, Medien und Registereinträge holen Sie aus dem [Papierkorb](/famtrace/handbuch/datenqualitaet/papierkorb/) zurück, solange Sie ihn nicht geleert haben. Die Seite nennt auch, was nicht dorthin kommt. Dafür und für versehentliche Änderungen gilt der nächste Abschnitt.

## Daten aus Versehen geändert oder gelöscht

Manche Schritte haben einen eigenen Weg zurück, etwa der [Import](#import-zurücknehmen) oder [Bereinigen](/famtrace/handbuch/datenqualitaet/bereinigen/). Sonst [stellen Sie eine Sicherung wieder her](/famtrace/handbuch/einstellungen/sicherung/). Meldet Famtrace, dass die automatische Sicherung fehlgeschlagen ist, hilft dieselbe Seite.

## Projekt fehlt unter „Zuletzt geöffnet“

Wurde die Datei verschoben oder umbenannt, verschwindet sie aus der Liste. Klicken Sie auf **Projekt öffnen…** und suchen Sie die Datei mit der Endung `.famtrace`. Die Liste merkt sich höchstens zehn Projekte.

## Meldung: Projekt braucht eine neuere Version

Das Projekt wurde mit einem neueren Famtrace bearbeitet. Die Datei wurde nicht verändert.

1. Öffnen Sie auf dem Startbildschirm **Einstellungen**, dann **Updates**.
2. [Installieren Sie das Update](/famtrace/handbuch/einstellungen/updates/).
3. Öffnen Sie das Projekt noch einmal.

## Projekt ist schreibgeschützt, Knöpfe fehlen

Oben steht ein Hinweis mit **Schreibgeschützt**. Das Projekt hat mehr als 250 Personen und Famtrace läuft ohne gültige Lizenz. Tragen Sie einen Schlüssel ein, siehe [Lizenz](/famtrace/handbuch/einstellungen/lizenz/).

Hatten Sie schon eine Lizenz, sehen Sie unter **Einstellungen**, **Lizenz** nach. Vielleicht steht dort **Abgelaufen**, **Uhr prüfen** oder **Verlängerung nötig**, siehe [Lizenz](/famtrace/handbuch/einstellungen/lizenz/).

## Umlaute werden falsch angezeigt

Dann wurde beim Import der falsche Zeichensatz verwendet. Er legt fest, wie die Buchstaben der Datei gelesen werden.

1. [Nehmen Sie den Import zurück](#import-zurücknehmen).
2. Importieren Sie die Datei erneut.
3. Ändern Sie im Schritt **Datei** den **Zeichensatz**, bis die Beispiele richtig aussehen.

Stehen Zeichenfolgen wie „Ã¼“ oder „ÃŸ“ in Ihren Daten und wollen Sie den Import behalten, öffnen Sie [Bereinigen](/famtrace/handbuch/datenqualitaet/bereinigen/#zeichenfehler) und dort **Fehlerhafte Umlaute korrigieren**. Andere falsche Stellen korrigieren Sie mit **Ein Wort überall ersetzen**.

## Medien werden nicht gefunden (Bilder fehlen)

Famtrace kopiert Bilder und Dokumente nicht, sondern merkt sich, wo sie liegen. Wurden sie verschoben, findet Famtrace sie nicht.

1. Klicken Sie in der Seitenleiste auf **Medien**.
2. Wählen Sie den Filter **Nicht gefunden**. Er erscheint nur, wenn Dateien fehlen.
3. Klicken Sie auf **Medienordner festlegen…**.
4. Wählen Sie den Ordner, in dem die Dateien jetzt liegen. Bei mehreren Gruppen wählen Sie je einen Ordner mit **Ordner wählen…** und klicken auf **Dateien suchen**.

Famtrace durchsucht auch die Unterordner. In schreibgeschützten Projekten fehlt der Knopf.

## Windows warnt beim Installieren (SmartScreen)

Bei „Der Computer wurde durch Windows geschützt“ lesen Sie den Abschnitt zum Installieren unter [Installation](/famtrace/handbuch/erste-schritte/installation/).

## Import zurücknehmen

Famtrace kann den letzten Import rückgängig machen.

1. Klicken Sie oben links auf den Projektnamen und dann auf **GEDCOM-Import**.
2. Klicken Sie unter **Letzter Import** auf **Rückgängig** und bestätigen Sie mit **Rückgängig machen**.

:::caution[Spätere Änderungen]
Famtrace stellt den Stand vor dem Import wieder her. Alles, was Sie seitdem geändert haben, ist danach nicht mehr im Projekt.
:::

Vorher sichert Famtrace den aktuellen Stand, ohne Mediendateien. Sie finden ihn auf der Seite **Sicherung** als **Vor dem Zurücknehmen** und können ihn dort [wiederherstellen](/famtrace/handbuch/einstellungen/sicherung/). Gelingt das Sichern nicht, wird nichts zurückgenommen. Prüfen Sie dann den Speicherplatz oder wählen Sie auf der Seite **Sicherung** einen anderen Ordner.

Für einen älteren Import gibt es unter **Frühere Importe** den Knopf **Entfernen**. Er löscht die Datensätze, die dieser Import neu angelegt hat, samt späterer Bearbeitungen daran. Lesen Sie die Sicherheitsabfrage genau.

Ist das Projekt schreibgeschützt, fehlt **Rückgängig**. Haben Sie gerade erst in ein neues Projekt importiert, legen Sie stattdessen ein weiteres neues Projekt an und importieren Sie dort.

## Protokoll finden (Log-Ordner)

Das Protokoll hält Abläufe und Fehlermeldungen fest, aber keine Inhalte Ihres Projekts.

1. Öffnen Sie **Einstellungen**, dann **Updates**.
2. Klicken Sie unter **Protokoll** auf **Log-Ordner öffnen**.

Die wichtigste Datei heißt `famtrace.log`. Protokolle von Importen und Dublettenprüfungen liegen im Unterordner `runs`.
