---
title: Projekte zusammenführen
description: So übernehmen Sie alles aus einem anderen Famtrace-Projekt in das geöffnete.
sidebar:
  order: 3
---

Zwei Projekte lassen sich zu einem machen, zum Beispiel wenn Sie eine Linie getrennt erforscht haben oder an zwei Rechnern gearbeitet haben. Das geöffnete Projekt nimmt alles auf. Das andere Projekt wird nur gelesen und bleibt, wie es ist.

Klicken Sie oben links auf den Projektnamen und dann auf **Projekt zusammenführen**. Die Seite führt in vier Schritten durch den Vorgang. An Ihrem Projekt ändert sich erst etwas, wenn Sie im letzten Schritt bestätigen. In einem schreibgeschützten Projekt lässt sich nichts übernehmen.

## Schritt 1: Projekt wählen

Klicken Sie auf **Projekt oder Sicherung wählen…** und wählen Sie eine Projektdatei (`.famtrace`) oder eine Sicherung (`.famtrace-backup`).

Famtrace zeigt beide Projekte mit der Zahl der Personen, Familien und Quellen und dem Tag der letzten Änderung. Außerdem sehen Sie:

- ob beide Projekte einen gemeinsamen Ursprung haben. Personen, die in beiden stecken, erkennt Famtrace an ihrer Kennung und legt sie nicht doppelt an.
- wie viele Bilder und Dokumente des anderen Projekts auf diesem Rechner nicht zu finden sind. Sie können die Dateien nach dem Zusammenführen unter **Medien** suchen.
- ob das Projekt danach ohne Lizenz schreibgeschützt wäre.

Ist das Projekt nach dem Zusammenführen ohne Lizenz schreibgeschützt, lässt sich auch das Zusammenführen erst mit einer Lizenz zurücknehmen.

## Schritt 2: Personen vergleichen

Famtrace schlägt Personen vor, die es in Ihrem Projekt schon geben könnte, eine nach der anderen. Sie sehen alle Angaben beider Personen mit Quellen und Fundstellen. Gibt es mehrere ähnliche Personen, wählen Sie rechts, mit welcher Sie vergleichen.

- **Ja, dieselbe Person** führt die beiden zusammen.
- **Nein, neue Person** legt die Person neu an.
- **Alle Vorschläge übernehmen** bestätigt für alle noch offenen Personen den Vorschlag von Famtrace. Wo es keinen klaren Vorschlag gibt, werden sie neu angelegt. Ähnliche Quellen sehen Sie danach trotzdem.

Danach folgen ähnliche Quellen, falls es welche gibt. Dort legt **Alle übrigen neu anlegen** jede noch offene Quelle neu an, denn für Quellen wählt Famtrace keinen Vorschlag vor. Gezeigt werden höchstens 500 Personen und 500 Quellen, die ähnlichsten zuerst. Alle anderen werden neu angelegt. Hat Famtrace nichts gefunden, entfällt der Schritt. Mit den Pfeiltasten blättern Sie, mit den Zifferntasten wählen Sie eine ähnliche Person.

Wenn Sie unsicher sind, legen Sie die Person neu an. [Dubletten zusammenführen](/famtrace/handbuch/datenqualitaet/dubletten/) geht später leicht, Trennen nicht.

## Schritt 3: Abweichungen klären

Famtrace prüft zuerst, was sich ändern würde. Dabei wird nur gelesen. Das Ergebnis steht auf drei Registern.

**Abweichungen:** Hier steht in beiden Projekten etwas anderes, ein Eintrag je Seite. In jeder Zeile wählen Sie unter **Was gilt?**:

- **Meins** behält die Angabe aus Ihrem Projekt. Das ist vorgewählt.
- **Anderes** übernimmt die Angabe aus dem anderen Projekt.
- **Beide** behält beides. Das geht nur bei Ereignissen und bei Namen.

Quellen und die Notiz zum Namen bleiben bei dem Namen, zu dem sie gehören. Übernimmt Ihr Projekt den anderen Namen nicht, stehen sie am weiteren Namen, falls Sie **Beide** wählen oder es diesen Namen bei Ihnen schon gibt. Sonst werden daraus Quellen und Notizen der Person.

Die Spalte **So steht es danach da** zeigt das Ergebnis. Zeilen mit **kommt dazu** brauchen keine Entscheidung. Mit **Übernehmen und weiter** kommen Sie zum nächsten Eintrag. **Überall mein Projekt behalten** verwirft Ihre Entscheidungen und geht zum letzten Schritt. Die Tasten M, A und B wählen aus, die Pfeiltasten wechseln Zeile und Eintrag.

**Ergänzungen:** Angaben, Quellen und Bilder, die bei Ihnen fehlen und dazukommen. Hier müssen Sie nichts entscheiden. Steht bei einer Zeile **verschieden**, klären Sie den Unterschied unter **Abweichungen**.

Bei Personen stehen über beiden Seiten Bild und Name. Das Bild aus einer Sicherung wird nicht angezeigt. Hat ein Eintrag sehr viele Angaben, lädt **Weitere anzeigen** den Rest. Kennt die eine Seite eine Familie mit nur einem Elternteil und die andere mit beiden, und haben sie ein gemeinsames Kind, führt Famtrace sie zu einer Familie zusammen.

**Neue Personen:** alle, die es in Ihrem Projekt noch nicht gibt.

Ihre Antworten und Entscheidungen bleiben erhalten, wenn Sie zurück- und wieder vorgehen. Ändern Sie eine Antwort in Schritt 2, prüft Famtrace neu.

## Schritt 4: Zusammenführen

Sie sehen, wie viele Personen und Familien neu sind und was ergänzt und geklärt wird. **Ansehen** führt zurück zu der Stelle. Mit **Jetzt zusammenführen** beginnt der Vorgang. Solange er läuft, lässt sich im Projekt nichts bearbeiten. Mit **Abbrechen** beenden Sie ihn, dann bleibt Ihr Projekt unverändert.

## Zusammenführen rückgängig machen

Auf der Ergebnisseite machen Sie das Zusammenführen rückgängig. Den Knopf finden Sie auch später, wenn Sie **Projekt zusammenführen** wieder öffnen.

Vorher sichert Famtrace den aktuellen Stand, ohne Mediendateien. Nach dem Zurücknehmen führt **Zur Sicherung** in der Meldung dorthin. Dort steht er als **Vor dem Zurücknehmen** und lässt sich [wiederherstellen](/famtrace/handbuch/einstellungen/sicherung/). Gelingt das Sichern nicht, wird nichts zurückgenommen. Wählen Sie dann auf der Seite **Sicherung** einen anderen Ordner.

:::caution[Grenzen der Rücknahme]
- Wiederhergestellt wird der Stand vor dem Zusammenführen. Alle Änderungen seitdem sind danach nicht mehr im Projekt.
- Haben Sie danach eine GEDCOM-Datei importiert oder ein weiteres Projekt übernommen, können Sie nur noch diesen letzten Vorgang zurücknehmen.
- Ist das Projekt nach dem Zusammenführen ohne Lizenz schreibgeschützt, geht die Rücknahme erst mit einer Lizenz.
:::
