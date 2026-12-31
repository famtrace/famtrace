---
title: Sicherung
description: So sichern Sie Ihr Projekt von Hand oder automatisch und stellen einen früheren Stand wieder her.
sidebar:
  order: 2
---

Eine Sicherung ist eine Kopie Ihres Projekts in einer einzigen Datei mit der Endung `.famtrace-backup`. Sie finden alles dazu auf der Seite **Sicherung**. Um sie zu öffnen, klicken Sie oben links auf den Projektnamen und dann auf **Sicherung**. Sichern und Wiederherstellen geht auch in einem [schreibgeschützten Projekt](/famtrace/handbuch/einstellungen/lizenz/).

![Seite Sicherung mit dem Bereich für eine neue Sicherung und den vorhandenen Sicherungen](../../../../assets/handbook/sicherung.png)

## Was steckt in einer Sicherung?

- Ihr Projekt mit allen Personen, Familien, Ereignissen und Quellen.
- Die GEDCOM-Dateien, die Famtrace aus Ihren Importen aufbewahrt.
- Auf Wunsch die verknüpften Bilder und Dokumente.

Programmeinstellungen und Lizenz gehören nicht dazu.

## Jetzt von Hand sichern

1. Klicken Sie oben links auf den Projektnamen und dann auf **Sicherung**.
2. Schalten Sie bei Bedarf **Verknüpfte Mediendateien mitsichern** ein. Darunter stehen Anzahl und Größe der Dateien und ob welche fehlen. Fehlende Dateien können nicht mitgesichert werden. Der Schalter erscheint nur, wenn Ihr Projekt Dateien verknüpft.
3. Klicken Sie auf **Jetzt sichern**.

Am Ende erscheint unten rechts die Meldung **Gesichert als** mit dem Dateinamen. **Im Ordner anzeigen** öffnet den Ordner. Die Meldung bleibt, bis Sie diese schließen oder die Seite verlassen. Während die Sicherung läuft, können Sie diese mit **Abbrechen** stoppen.

## Automatisch sichern: täglich oder wöchentlich

Auf der Seite steht, wann Famtrace von selbst sichert. Klicken Sie dort auf **Ändern** und wählen Sie bei **Automatisch sichern** zwischen **Aus**, **Täglich** und **Wöchentlich**. Vorgewählt ist **Täglich**.

Die automatische Sicherung läuft kurz nach dem Öffnen eines Projekts. Sie entsteht nur, wenn die letzte lange genug her ist und sich das Projekt seitdem geändert hat.

### Auch beim Schließen sichern

Famtrace sichert außerdem, wenn Sie das Fenster schließen, das Projekt wechseln oder ein Update installieren und sich seit der letzten Sicherung etwas geändert hat. Haben Sie noch nicht gespeicherte Eingaben, fragt Famtrace zuerst danach. Während der Sicherung sehen Sie **Projekt wird gesichert…**. Mit **Ohne Sicherung schließen** warten Sie nicht. Schlägt die Sicherung fehl, wählen Sie **Trotzdem schließen** oder **Zur Sicherung**. Mit **Zur Sicherung** bleibt das Projekt offen und Sie können dort zum Beispiel einen anderen Ordner wählen. Das **×** bricht nur das Schließen ab.

Der Schalter **Auch beim Schließen sichern** steht bei den Einstellungen der Automatik und ist eingeschaltet. Von einer beschädigten Projektdatei entsteht auch beim Schließen keine Sicherung.

### Bilder und Dokumente einmal pro Woche

Automatische Sicherungen enthalten keine Mediendateien. Verknüpft Ihr Projekt Dateien, können Sie bei den Einstellungen der Automatik **Einmal pro Woche mit Bildern und Dokumenten** einschalten. Darunter steht, wie groß die Dateien sind. Ist die letzte Sicherung mit Medien sieben Tage alt und hat sich das Projekt seitdem geändert, enthält die nächste automatische Sicherung beim Öffnen auch die Mediendateien. Beim Schließen sichert Famtrace nie mit Medien. Von den automatischen Sicherungen mit Medien bleiben die neuesten zwei erhalten.

Gelingt die Sicherung mit Medien nicht, etwa weil der Platz nicht reicht, sichert Famtrace das Projekt ohne diese und zeigt das auf der Seite an.

### Wie lange Sicherungen bleiben

Bei **Automatische Sicherungen behalten** wählen Sie 5, 10, 20 oder 50. Vorgewählt ist 10. So viele der neuesten bleiben erhalten. Dazu kommt je die neueste der letzten vier Wochen und der letzten zwölf Monate. Die übrigen automatischen Sicherungen werden gelöscht. Manuelle Sicherungen löscht Famtrace nicht.

Vor jeder Sicherung prüft Famtrace, ob die Projektdatei beschädigt ist. Ist sie es, entsteht keine neue Sicherung und keine ältere wird gelöscht. Was dann zu tun ist, steht unter [Projektdatei ist beschädigt](/famtrace/handbuch/einstellungen/probleme/#meldung-projektdatei-ist-beschädigt).

## Wo liegen die Sicherungen? Ordner wählen

Anfangs liegen sie in Ihren Dokumenten im Ordner `Famtrace Backups`. Solange Sie keinen eigenen Ordner gewählt haben, fragt die Seite **Wohin soll Famtrace sichern?** und zeigt bei **Zurzeit:** diesen Ordner. Sie können ihn stehen lassen und auf **Jetzt sichern** klicken. Am sichersten ist ein anderes Laufwerk, zum Beispiel ein USB-Stick oder eine externe Festplatte. So bleiben Ihre Daten auch bei einem Defekt des Computers erhalten.

1. Klicken Sie auf **Anderen Ordner wählen…**.
2. Wählen Sie den neuen Ordner.

Danach steht der Ordner in einem Satz oben auf der Seite. Mit **Ordner ändern…** wählen Sie einen anderen, mit **Standardordner** kehren Sie zum ursprünglichen Ordner zurück. Ordner und Automatik gelten für alle Projekte. Bereits vorhandene Sicherungen werden nicht verschoben.

Gibt es auf Ihrem Rechner keinen Dokumente-Ordner, erscheint **Jetzt sichern** erst, wenn Sie mit **Ordner wählen…** einen Ordner gewählt haben.

## Hinweis: Sicherungen auf demselben Laufwerk

Liegen die Sicherungen auf demselben Laufwerk wie das Projekt, gehen bei einem Defekt beide verloren. Famtrace weist auf der Seite **Sicherung** darauf hin und erinnert höchstens alle 30 Tage nach dem Öffnen eines Projekts daran. In der Meldung führt **Zur Sicherung** zur Seite, **Nicht mehr erinnern** schaltet die Meldung ab. Ohne Klick verschwindet sie nach 20 Sekunden. Lässt sich das Laufwerk nicht erkennen, erscheint kein Hinweis.

## Automatische Sicherung ist fehlgeschlagen

Dann erscheint oben links am Projektnamen ein Warnzeichen, ebenso im Menü bei **Sicherung**. Auf der Seite steht der Grund. Meist ist der Ordner nicht erreichbar, etwa weil ein USB-Laufwerk nicht angeschlossen ist. Schließen Sie das Laufwerk an oder wählen Sie einen anderen Ordner. Sichern Sie danach mit **Jetzt sichern**.

## Sicherung im geöffneten Projekt wiederherstellen

Unter **Vorhandene Sicherungen** stehen die Sicherungen dieses Projekts aus dem gewählten Ordner. Sie sehen Datum, Art, Zahl der Personen und Größe.

1. Zeigen Sie mit der Maus auf die gewünschte Sicherung und klicken Sie auf **Wiederherstellen**. Liegt die Datei anderswo, klicken Sie auf **Andere Datei wiederherstellen…**.
2. Lesen Sie die Rückfrage und bestätigen Sie mit **Wiederherstellen**.

:::caution[Der aktuelle Stand wird ersetzt]
Alles, was Sie seit dieser Sicherung geändert haben, ist danach nicht mehr im Projekt. Prüfen Sie Projektname und Datum in der Rückfrage.
:::

Famtrace sichert vorher den aktuellen Stand, ohne Mediendateien. Er steht in der Liste als **Vor dem Wiederherstellen**. Auch bevor Sie einen Import oder ein [Zusammenführen](/famtrace/handbuch/datenqualitaet/projekte-zusammenfuehren/) zurücknehmen, sichert Famtrace den Stand. Er steht als **Vor dem Zurücknehmen** in der Liste. Von beiden Arten zusammen bleiben die letzten drei erhalten. Wollen Sie zurück, stellen Sie diese wieder her. Gelingt das Sichern vorher nicht, wird nichts verändert. War das Projekt beschädigt, trägt dieser Eintrag den Zusatz **beschädigt** und lässt sich nicht wiederherstellen.

Nach dem Wiederherstellen lässt sich ein früherer [GEDCOM-Import](/famtrace/handbuch/gedcom/erneut-importieren/) nicht mehr mit **Rückgängig** zurücknehmen.

## Wenn die Projektdatei beschädigt ist

Meldet Famtrace eine beschädigte Projektdatei, zeigt die Seite **Sicherung** oben **Projekt wiederherstellen**. Famtrace prüft dann die Sicherungen dieses Projekts nacheinander, die neueste zuerst. Bei jeder steht in der Liste das Ergebnis:

- **Wird geprüft…**: Die Prüfung läuft noch oder wartet. Bei großen Projekten dauert sie einige Zeit.
- **Keine Schäden gefunden**: Die Sicherung lässt sich verwenden.
- **Beschädigt**: Diese Sicherung lässt sich nicht wiederherstellen.
- **Konnte nicht geprüft werden**: Zum Beispiel ist auf dem Laufwerk des Projekts nicht genug Platz. Die Sicherung muss deshalb nicht beschädigt sein.

Stammt eine Sicherung von einer neueren Version oder ist die Datei nicht mehr da, steht das ebenfalls dort.

Die neueste Sicherung ohne Schaden ist mit **Empfohlen** markiert. Klicken Sie oben auf **Wiederherstellen**. Änderungen, die Sie nach dem Zeitpunkt dieser Sicherung gemacht haben, fehlen danach. Gibt es keine unbeschädigte, wählen Sie **Andere Datei wiederherstellen…**, etwa für eine Sicherung auf einem anderen Laufwerk.

## Sicherung als neues Projekt öffnen, zum Beispiel auf einem neuen Rechner

1. Legen Sie die Sicherungsdatei auf den Rechner oder auf ein angeschlossenes Laufwerk.
2. Klicken Sie auf dem Startbildschirm auf **Sicherung wiederherstellen…**.
3. Wählen Sie die Datei.
4. Wählen Sie Ort und Namen für das neue Projekt und speichern Sie.

Famtrace legt das Projekt an und öffnet es. Ein vorhandenes Projekt wird dabei nicht überschrieben.

## Bilder und Dokumente nach dem Wiederherstellen

Liegt eine Datei noch an ihrem alten Platz, benutzt Famtrace sie weiter. Fehlt sie dort und steckt sie in der Sicherung, legt Famtrace sie im Ordner `media` beim Projekt ab. Dateien, die nicht in der Sicherung sind, suchen Sie mit [Medienordner festlegen](/famtrace/handbuch/quellen/medien/).

## Eine Sicherung löschen

Zeigen Sie mit der Maus auf die Sicherung, klicken Sie auf das Papierkorb-Symbol und bestätigen Sie. Die Datei wird endgültig entfernt.

## Meldung: Sicherung stammt von einer neueren Version

[Installieren Sie zuerst das Update](/famtrace/handbuch/einstellungen/updates/) und stellen Sie die Sicherung dann noch einmal wieder her.
