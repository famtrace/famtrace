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

## Welches Programm soll ich wählen?

Wählen Sie das Programm, das die Datei lesen soll. Dann kommen auch dessen besondere Angaben mit. Zur Wahl stehen Legacy Family Tree, Ancestry.com, Family Tree Maker, MyHeritage, RootsMagic, Gramps, webtrees / PhpGedView, Ahnenblatt, Ages!, Family Historian und Heredis. Bevor Sie ein Programm gewählt haben, lässt sich die Datei nicht speichern.

Ist das Programm nicht in der Liste oder ist die Datei für mehrere gedacht, lassen Sie die erste Auswahl stehen. Famtrace schreibt dann Standard-GEDCOM, das fast jedes Ahnenprogramm lesen kann.

## GEDCOM 5.5.1 oder 7.0?

GEDCOM 5.5.1 ist die ältere Fassung, 7.0 die neuere. Vorgewählt ist 5.5.1. Die Version ändern Sie unter **Weitere Möglichkeiten**. Nehmen Sie 7.0 nur, wenn Sie wissen, dass Ihr Zielprogramm es lesen kann. Zur Wahl steht 7.0 nur bei Standard-GEDCOM und webtrees / PhpGedView.

## Was geht beim Export verloren?

- Manche Programme speichern besondere Angaben, die nur sie selbst verstehen. Solche Angaben entfallen, wenn Sie für ein anderes Programm exportieren. Ihre eigenen Zusatzfelder werden immer übernommen.
- [Verwaltungsfelder](/famtrace/handbuch/datenqualitaet/pruefungen/#verwaltungsfelder) gehen nur an Programme, die sie kennen. Alles andere wird wie bisher immer exportiert. Ob die Felder in Famtrace angezeigt werden, spielt dafür keine Rolle.
- Bilder und Dokumente stecken nicht in der Datei. Sie nennt nur, wo die Dateien liegen. Geben Sie die Dateien bei Bedarf getrennt weiter.
- Meldet Famtrace ausgelassene Verweise, zeigten sie auf Einträge der ursprünglichen Datei, die es im Export nicht gibt.
- Notizen und GOV-Kennungen von Orten stehen in der Datei, wenn ein Ereignis den Ort nennt. Nicht jedes Programm liest diese Angaben.
- GEDCOM kennt keine Bilder, Dokumente oder Quellenangaben an Orten und keine Notizen zu Registereinträgen. Fehlt so etwas in der Datei, nennt das Ergebnis des Exports die Anzahl unter **Nicht in der Datei**.
- Die Datei nennt Orte nur an Ereignissen. Ein Ort ohne Ereignis fehlt deshalb ganz, auch mit Koordinaten und Namensvarianten. Das Ergebnis des Exports zählt auch diese Orte.
- Quellen und Medien stehen auch dann in der Datei, wenn sie mit nichts verknüpft sind.
- Ihre eigene Reihenfolge von Ereignissen ohne Datum im Lebenslauf steht nicht in der Datei.

:::tip[Keine Sicherung]
Der Export ist zum Weitergeben gedacht. Zum Sichern nehmen Sie die [Sicherung](/famtrace/handbuch/einstellungen/sicherung/).
:::
