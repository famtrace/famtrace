---
title: Exportieren
description: So speichern Sie Ihre Daten als GEDCOM-Datei für ein anderes Programm.
sidebar:
  order: 4
---

Mit dem Export geben Sie Ihre Daten weiter. GEDCOM ist das übliche Austauschformat für Stammbaumdaten. Exportiert wird immer das ganze Projekt: alle Personen, Familien, Quellen und Medien. Ihr Projekt wird dabei nicht verändert.

:::caution[Auch lebende Personen]
Beim Export gibt es keinen Datenschutzfilter. Die Datei enthält auch die Daten lebender Personen. Geben Sie die Datei nur an Menschen weiter, die diese Daten sehen dürfen.
:::

## GEDCOM-Datei speichern

1. Klicken Sie oben links auf den Projektnamen und dann auf **GEDCOM-Export**.
2. Beantworten Sie **Für welches Programm ist die Datei?**. Vorgewählt ist **Weiß ich nicht oder für mehrere**.
3. Kennen Sie das Programm, wählen Sie **Für ein bestimmtes Programm** und darunter das Programm.
4. Klicken Sie auf **Datei speichern…**.
5. Wählen Sie Ordner und Dateinamen und speichern Sie. Vorgeschlagen wird `famtrace.ged`.

Am Ende steht **Export abgeschlossen** mit der Zahl der Datensätze. **Im Ordner anzeigen** öffnet den Ordner mit der Datei. Brechen Sie den Export mit **Abbrechen** ab, wird keine Datei geschrieben.

## Sich als Absender eintragen

Die Datei kann nennen, von wem sie stammt. Das ist freiwillig und anfangs ausgeschaltet.

1. Setzen Sie vor dem Speichern den Haken bei **Mich als Absender eintragen**.
2. Darunter stehen Name, Anschrift, E-Mail und Telefon, die in die Datei kommen.
3. Mit **Angaben ändern** öffnen Sie die Angaben zum Autor in den Einstellungen. Es sind dieselben wie für [Berichte](/famtrace/handbuch/ausgabe/autor/).

Ohne eingetragenen Namen lässt sich der Haken nicht setzen. Über **Angaben eintragen** holen Sie das nach. Famtrace merkt sich den Haken. Ohne ihn steht in der Datei nur der Name des Programms und nichts Persönliches.

## Welches Programm soll ich wählen?

Wählen Sie das Programm, das die Datei lesen soll. Dann kommen auch dessen besondere Angaben mit. Zur Wahl stehen Legacy Family Tree, Ancestry.com, Family Tree Maker, MyHeritage, RootsMagic, Gramps, webtrees / PhpGedView, Ahnenblatt, Ages!, Family Historian und Heredis. Bevor Sie ein Programm gewählt haben, lässt sich die Datei nicht speichern.

Ist das Programm nicht in der Liste oder ist die Datei für mehrere gedacht, lassen Sie die erste Auswahl stehen. Famtrace schreibt dann Standard-GEDCOM, das fast jedes Ahnenprogramm lesen kann.

## GEDCOM 5.5.1 oder 7.0?

GEDCOM 5.5.1 ist die ältere Fassung, 7.0 die neuere. Vorgewählt ist 5.5.1. Die Version ändern Sie unter **Weitere Möglichkeiten**. Nehmen Sie 7.0 nur, wenn Sie wissen, dass Ihr Zielprogramm es lesen kann. Zur Wahl steht 7.0 nur bei Standard-GEDCOM und webtrees / PhpGedView.

## Was geht beim Export verloren?

- Manche Programme speichern besondere Angaben, die nur sie selbst verstehen. Solche Angaben entfallen, wenn Sie für ein anderes Programm exportieren. Ihre eigenen Zusatzfelder werden immer übernommen.
- Exportieren Sie für Legacy Family Tree, schreibt Famtrace die Art **Feuerbestattung** wieder als Schalter an der Bestattung und den Sperrvermerk **privat** wieder als Privat-Markierung.
- [Verwaltungsfelder](/famtrace/handbuch/datenqualitaet/pruefungen/#verwaltungsfelder) gehen nur an Programme, die sie kennen. Alles andere wird wie bisher immer exportiert. Ob die Felder in Famtrace angezeigt werden, spielt dafür keine Rolle.
- Bilder und Dokumente stecken nicht in der Datei. Sie nennt nur, wo die Dateien liegen. Geben Sie die Dateien bei Bedarf getrennt weiter.
- Meldet Famtrace ausgelassene Verweise, zeigten sie auf Einträge der ursprünglichen Datei, die es im Export nicht gibt.
- Notizen, GOV-Kennungen, Postleitzahlen und die übrigen importierten Angaben von Orten stehen in der Datei, wenn ein Ereignis den Ort nennt. Nicht jedes Programm liest diese Angaben.
- Teilen sich mehrere Orte einen Ortsdatensatz der ursprünglichen Datei, bleibt dieser, wie er importiert wurde. Eine geänderte Ortsart steht dann nicht in der Datei.
- Exportieren Sie für webtrees / PhpGedView, schreibt Famtrace das Geschlecht **X** auch in GEDCOM 5.5.1.
- GEDCOM kennt keine Bilder, Dokumente oder Quellenangaben an Orten und keine Notizen zu Registereinträgen. Fehlt so etwas in der Datei, nennt das Ergebnis des Exports die Anzahl unter **Nicht in der Datei**.
- Die Datei nennt Orte nur an Ereignissen. Ein Ort ohne Ereignis fehlt deshalb ganz, auch mit Koordinaten und Namensvarianten. Das Ergebnis des Exports zählt auch diese Orte.
- Quellen und Medien stehen auch dann in der Datei, wenn sie mit nichts verknüpft sind.
- Zu den Archiven stehen Anschrift, Kontaktangaben und Notiz in der Datei, bei den Quellen die Signatur und auch weitere Archive.
- Ihre eigene Reihenfolge von Ereignissen ohne Datum im Lebenslauf steht nicht in der Datei.

:::tip[Keine Sicherung]
Der Export ist zum Weitergeben gedacht. Zum Sichern nehmen Sie die [Sicherung](/famtrace/handbuch/einstellungen/sicherung/).
:::
