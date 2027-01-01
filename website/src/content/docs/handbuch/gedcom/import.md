---
title: GEDCOM-Datei importieren
description: So übernehmen Sie Daten aus einem anderen Ahnenprogramm Schritt für Schritt in Famtrace.
sidebar:
  order: 1
---

## Wofür brauche ich den Import?

GEDCOM ist das übliche Austauschformat für Stammbaumdaten. GEDCOM-Dateien enden auf `.ged`. Mit dem Import übernehmen Sie Personen, Familien, Ereignisse, Quellen und Medien aus einem anderen Programm. Famtrace liest GEDCOM 5.5.1 und 7.0.

## Vorher sichern

Famtrace ist eine Beta-Version. Bewahren Sie Ihre GEDCOM-Datei und die Daten Ihres bisherigen Programms auf. Ihre `.ged`-Datei wird durch Korrekturen beim Import nicht verändert. Hat Ihr Projekt schon Daten, [sichern Sie es](/famtrace/handbuch/einstellungen/sicherung/) vor dem Import.

## Import starten

Es gibt zwei Wege.

**In ein neues Projekt:**

1. Klicken Sie auf dem Startbildschirm auf **GEDCOM-Datei importieren…**.
2. Wählen Sie Ihre `.ged`-Datei.
3. Wählen Sie Ort und Namen für das neue Projekt und speichern Sie.

**In ein geöffnetes Projekt:**

1. Klicken Sie oben links auf den Projektnamen und dann auf **GEDCOM-Import**.
2. Klicken Sie auf **GEDCOM-Datei auswählen**.

Der Import führt Sie durch fünf Schritte: **Datei**, **Angaben prüfen**, **Ereignisse zuordnen**, **Personen vergleichen** und **Importieren**. Gibt es in einem Schritt nichts zu klären, geht es dort gleich weiter.

## So sind die Schritte aufgebaut

Jede Seite stellt nur eine Frage. Darunter stehen die Antworten.

- Kennt Famtrace eine wahrscheinliche Antwort, ist sie mit **Vorschlag** gekennzeichnet und schon ausgewählt.
- Neben **Unsicher?** steht, welche Antwort Sie ohne Risiko wählen können. **Mehr dazu** oder die Taste F1 öffnet die Erklärung zu genau dieser Frage.
- **Übernehmen und weiter** speichert die Antwort und zeigt die nächste Frage.
- **Alle Vorschläge übernehmen** beantwortet alle offenen Fragen des Schritts auf einmal. Famtrace fragt vorher nach.
- Seltener gebrauchte Antworten stehen unter **Weitere Möglichkeiten**.
- Rechts sehen Sie, was schon erledigt und was noch offen ist. Ein Klick darauf öffnet die Frage wieder.

Bis Sie im letzten Schritt **Jetzt importieren** anklicken, kommen keine Personen und Ereignisse ins Projekt. Mit **Abbrechen** hören Sie jederzeit vorher auf.

## Schritt 1: Datei

Famtrace zeigt, was es über die Datei weiß.

1. Prüfen Sie Name und Herkunft der Datei. Ist es die falsche, klicken Sie auf **Andere Datei wählen…**.
2. Sehen Sie sich die Beispiele unter **Sind Umlaute und Sonderzeichen richtig?** an.
3. Klicken Sie auf **Weiter: Angaben prüfen**.

Hat Ihr Projekt schon Personen, steht das ebenfalls dort. Famtrace vergleicht sie dann mit der Datei, damit niemand doppelt angelegt wird.

Unter **Weitere Einstellungen** finden Sie das **Herkunftsprogramm** und den **Zeichensatz**. Famtrace erkennt beides selbst. Das Herkunftsprogramm ist wichtig, weil viele Programme ihre Eigenheiten haben. Ändern müssen Sie es nur, wenn Famtrace sich irrt. Auch Dateien aus Heredis erkennt Famtrace.

### Umlaute werden falsch dargestellt

Sehen Sie in den Beispielen seltsame Zeichen statt ä, ö, ü oder ß, klicken Sie auf **Sehen falsch aus…** und ändern Sie den **Zeichensatz**. Er legt fest, wie die Buchstaben der Datei gelesen werden. Vorgewählt ist **Automatisch**. Probieren Sie andere Einträge aus, bis die Beispiele richtig aussehen.

## Schritt 2: Angaben prüfen

Famtrace liest die Datei und fragt nach, wo etwas unklar ist. Das sind zum Beispiel nicht lesbare Daten, falsche Umlaute oder Verweise auf Einträge, die in der Datei fehlen.

![Schritt Angaben prüfen: ein nicht lesbares Datum mit dem Vorschlag von Famtrace und den anderen Antworten](../../../../assets/handbook/import-pruefen.png)

1. Lesen Sie, was in der Datei steht. Mit **Stelle in der Datei ansehen** sehen Sie auch die Zeilen darum herum.
2. Wählen Sie die passende Antwort.
3. Klicken Sie auf **Übernehmen und weiter**.

Kommt derselbe Fehler öfter vor, bietet Famtrace ein Kästchen an, mit dem Ihre Antwort auch für die weiteren Fälle gilt. Findet Famtrace nichts, steht dort **Die Datei ist in Ordnung**.

Hier kann Famtrace auch aus kirchlichen Feiertagen wie `Ostern 1756` ein Datum berechnen. Mehr zu Daten steht unter [Datum eingeben](/famtrace/handbuch/schreibweisen/datum/).

Was die einzelnen Fragen bedeuten, steht unter [Prüfungen und Zuordnungen beim Import](/famtrace/handbuch/gedcom/import-entscheidungen/).

### Die Datei ist wahrscheinlich unvollständig

Bricht ein Export ab, fehlt der Datei hinten ein Teil. Famtrace erkennt das daran, dass das Dateiende (`0 TRLR`) fehlt, oder daran, dass die Datei auf Familien oder Quellen verweist, aber keine einzige enthält. Dann steht oben im Schritt **Angaben prüfen** der Hinweis **Die Datei ist wahrscheinlich unvollständig** mit den Gründen.

Wiederholen Sie in diesem Fall den Export in Ihrem alten Programm und importieren Sie die neue Datei. Gehen Sie trotzdem weiter, fragt Famtrace erst nach. Die Frage nennt, was beim Import fehlen wird. Erst mit **Trotzdem importieren** geht es weiter.

### Bilder und Dokumente (Medien)

Fehlen Bilder oder Dokumente, die in der Datei genannt sind, fragt Famtrace nach den Angaben: **Wo liegen diese Bilder heute?** Sie sehen jeden Ordner aus der Datei und wie viele Bilder dort fehlen.

- Mit **Ordner wählen…** zeigen Sie Famtrace, wo die Bilder eines Ordners heute liegen.
- Unter **Einzelne Dateien ansehen, zuordnen oder weglassen** ordnen Sie mit **Datei wählen…** eine einzelne Datei zu. Entfernen Sie dort den Haken bei Medien, die Sie nicht übernehmen wollen.
- Mit der Tastatur gehen Sie dort mit den Pfeiltasten durch die Liste, markieren mit der Leertaste und erweitern die Markierung mit Umschalt und Pfeiltaste.

Haben Sie die Bilder gerade nicht zur Hand, gehen Sie einfach weiter. Sie können sie nach dem Import suchen.

Am einfachsten liegen die Medien im selben Ordner wie die `.ged`-Datei oder in Unterordnern davon. Dort sucht Famtrace selbst.

:::caution[Medien werden nicht kopiert]
Famtrace verknüpft die Dateien nur. Verschieben oder löschen Sie die Dateien nach dem Import nicht.
:::

## Schritt 3: Ereignisse zuordnen

Diese Fragen gibt es nur, wenn die Datei Ereignisse enthält, die Ihr altes Programm selbst benannt hat. Famtrace fragt für jede Bezeichnung einmal: **Was ist mit „…“ gemeint?** Ihre Antwort gilt für alle Einträge mit dieser Bezeichnung.

Meist passt eine dieser Antworten:

- **Als eigenes Ereignis behalten**: Die Bezeichnung bleibt, wie sie ist.
- **Ist dasselbe wie ein Ereignis in Famtrace**: Aus „Wohnung“ wird zum Beispiel **Wohnort**.
- **Nennt eine andere Person**: Das passt für Paten und Trauzeugen. Im Import wird noch keine Person zugeordnet. Die Einträge kommen als Ereignisse ins Projekt und stehen danach unter **Prüfungen**, siehe [Assoziationen zuordnen](/famtrace/handbuch/datenqualitaet/pruefungen/#assoziationen-zuordnen).

Famtrace merkt sich Ihre Antworten für das Projekt und schlägt sie beim nächsten Import wieder vor. Sie bleiben auch gespeichert, wenn Sie den Import danach abbrechen.

## Schritt 4: Personen vergleichen

Famtrace vergleicht die Datei mit Ihrem Projekt, damit niemand doppelt angelegt wird. In einem neuen, leeren Projekt gibt es hier keine Fragen.

Ähnelt jemand aus der Datei einer Person in Ihrem Projekt, fragt Famtrace: **Ist das dieselbe Person?** Links steht die Person **In der Datei**, rechts die Person **In Ihrem Projekt**, mit allen Angaben, auch zu Eltern, Heiraten und Kindern, samt Quellen und Fundstelle.

- **gleich** heißt, dass beide Seiten zu dieser Angabe dasselbe sagen. **verschieden** heißt, dass sie sich unterscheiden. Steht nur auf einer Seite etwas, erscheint keines von beiden.
- Verweisen beide auf dieselbe Quelle, aber auf verschiedene Fundstellen, weist ein **Tipp** darauf hin.
- Eine Quelle aus Ihrem Projekt öffnen Sie mit einem Klick. Die Quellen der Datei lassen sich erst nach dem Import öffnen.

Die Antworten stehen darunter:

- **Ja, dieselbe Person**: Neue Angaben aus der Datei kommen zur vorhandenen Person dazu.
- **Nein, als neue Person anlegen**: Die Person wird zusätzlich angelegt.

Unter **Weitere Möglichkeiten** sehen Sie andere ähnliche Personen aus Ihrem Projekt, falls es welche gibt. Für Quellen stellt Famtrace dieselbe Frage. Personen, die genau übereinstimmen, ordnet Famtrace selbst zu. Rechts unten zeigt **Ansehen**, welche das sind.

## Schritt 5: Importieren

Famtrace fasst zusammen, was in das Projekt kommt, und fragt: **Alles geklärt. Jetzt importieren?** Mit **Zurück** können Sie Ihre Antworten noch ändern. Erst ein Klick auf **Jetzt importieren** startet den Import.

Sie sehen den Fortschritt. Mit **Abbrechen** können Sie den Import stoppen, dann kommen keine Daten ins Projekt. Ganz am Ende, beim Speichern und Aufräumen, ist das nicht mehr möglich.

### Datei und Projekt widersprechen sich

Haben Sie in Schritt 4 Personen zugeordnet, können sich einzelne Angaben unterscheiden. Dann fragt Famtrace direkt nach dem Import: **Welche Angabe soll gelten?**

![Schritt Importieren: Bei einer Geburt stehen die Angabe aus dem Projekt, die Angabe aus der Datei und die Antwort Beide behalten zur Wahl](../../../../assets/handbook/import-abgleich.png)

Wählen Sie die Angabe aus Ihrem Projekt, die Angabe aus der Datei oder, wo angeboten, **Beide behalten**. Bei Ereignissen stehen die Quellen mit Fundstelle unter jeder Antwort. Ein Klick auf eine Quelle aus Ihrem Projekt öffnet sie, ohne die Antwort auszuwählen.

Mit **Überall mein Projekt behalten** beantworten Sie alle offenen Fragen auf einmal. Mit **Später entscheiden** verschieben Sie das. Bis dahin bleiben Ihre bisherigen Angaben stehen.

Unter den Fragen klappen Sie auf, was Sie nicht entscheiden müssen:

- **Wird automatisch übernommen** zeigt, was Famtrace ohne Frage aus der Datei übernimmt: neue und geänderte Angaben, neue Quellen und was entfernt wird.
- **Übereinstimmende Angaben ansehen** zeigt, was in Datei und Projekt gleich ist, mit Wert und Quellen.

### Neue Fassung eines früheren Imports

Erkennt Famtrace die Datei als neuere Fassung eines früheren Imports, steht das schon im Schritt **Datei**. Dann übernimmt Famtrace Änderungen aus der Datei selbst, wenn Sie die Angabe seit dem letzten Import nicht bearbeitet haben. Gibt es nichts zu entscheiden, geschieht das sofort. Sonst zeigt der Vergleich die Fälle, die Sie klären müssen. Mehr dazu unter [Datei erneut importieren](/famtrace/handbuch/gedcom/erneut-importieren/).

## Angaben zu Orten

Dateien aus webtrees und anderen Programmen nach der deutschen GEDCOM-Vereinbarung (GEDCOM-L) bringen oft mehr zu Orten mit, etwa Postleitzahl, Ortsart, Einwohnerzahl, amtliche Kennungen oder übergeordnete Orte. Famtrace übernimmt diese Angaben. Postleitzahl, Ortsart, Koordinaten, Notiz, GOV-Kennung und Namensvarianten füllen die leeren Felder des Ortes. Alles Übrige bleibt beim Ort erhalten und steht beim Export wieder in der Datei.

Die Platzhalter `@P.N.` und `@N.N.` von webtrees bedeuten, dass der Vorname oder der Nachname unbekannt ist. Famtrace lässt das Feld dann leer.

## Angaben zu Archiven

Nennt die Datei zu einer Quelle ein Archiv, übernimmt Famtrace dessen Namen, Anschrift, Kontaktangaben und Notiz sowie die Signatur der Quelle. Das gilt auch, wenn das Archiv direkt bei der Quelle steht. Weitere Archive einer Quelle bleiben ebenfalls erhalten. Haben Sie die Archive einer Quelle geändert, lässt ein erneuter Import Ihre Änderungen stehen. Sie finden alles beim Bearbeiten der [Quelle](/famtrace/handbuch/quellen/quellen-und-zitate/#archive-einer-quelle).

Haben Sie die Datei mit einer früheren Version von Famtrace importiert, ergänzt Famtrace die Anschriften beim Öffnen des Projekts aus den Daten, die beim Import aufbewahrt wurden. Die Signatur kommt erst dazu, wenn Sie die [Datei erneut importieren](/famtrace/handbuch/gedcom/erneut-importieren/). Einen erneuten Import brauchen auch Archive, die direkt bei der Quelle stehen, und Archive, deren Name in der Datei für zwei verschiedene Archive vorkommt.

## Quellenangaben als Text

Manche Programme schreiben eine Quellenangabe als Text direkt zur Person, Familie oder zum Ereignis, ohne eigene Quelle. Famtrace legt für jeden unterschiedlichen Text eine Quelle an und verknüpft die Angaben damit. Ist der Text lang oder hat er mehrere Zeilen, wird sein Anfang zum Titel, und der ganze Text steht in den Notizen der Quelle. Nennt die Datei eine Quelle mit genau diesem Titel, gehört die Angabe zu ihr.

Haben Sie die Datei mit einer früheren Version von Famtrace importiert, ergänzt ein [erneuter Import](/famtrace/handbuch/gedcom/erneut-importieren/) diese Quellen.

## Nach dem Import

Am Ende steht **Fertig. Ihre Daten sind im Projekt.** Darunter sehen Sie, wie viele Personen und Familien dazugekommen sind, und was Sie jetzt noch tun können:

- **Paten und Zeugen zuordnen**, wenn Ereignisse auf ihre Person warten. **Assoziationen zuordnen** öffnet die Maske dafür.
- Fehlende Bilder mit **Bilder suchen** nachholen.
- **Abweichende Angaben prüfen**, wenn Sie den Vergleich verschoben haben.
- **Import rückgängig machen…**, wenn der Import falsch war.

**Zu den Personen** zeigt Ihre Daten. **Weitere Datei importieren** beginnt von vorn.

Unter **Einzelheiten und Protokoll** stehen alle Zahlen und mit **Protokoll anzeigen** die Einzelheiten. Warnungen stehen dort unter **Warnungen**, nach Art gruppiert und mit einem Hinweis, was Sie tun können. Hat ein Ort schon eine andere Notiz oder GOV-Kennung als die Datei, bleibt Ihre Angabe erhalten, und das Protokoll nennt den Ort und den Wert der Datei. Beim [erneuten Import](/famtrace/handbuch/gedcom/erneut-importieren/) nennt es nur den Ort. Bei fehlenden Mediendateien führt Sie **Unter „Prüfungen“ ansehen** zur Liste der betroffenen Medien.

Später öffnen Sie das Protokoll auf der Seite **GEDCOM-Import** unter **Frühere Importe** mit **Protokoll anzeigen**. Importe aus Versionen bis 0.12.0 haben dort kein Protokoll. Die Protokolle liegen auf diesem Rechner, nicht im Projekt.

Famtrace prüft die Daten nach dem Import automatisch. Die Hinweise finden Sie in der Seitenleiste unter **Prüfungen**.

Haben Sie die Seite schon verlassen, öffnen Sie über den Projektnamen wieder **GEDCOM-Import**. Unter **Letzter Import** können Sie den Import mit **Rückgängig** zurücknehmen. In einem schreibgeschützten Projekt fehlt dieser Knopf.

:::caution[Zurücknehmen]
Dabei verschwinden auch alle Änderungen aus dem Projekt, die Sie seit dem Import gemacht haben. Famtrace [sichert den Stand vorher](/famtrace/handbuch/gedcom/erneut-importieren/#import-zurücknehmen).
:::

## Import und freie Version

Ohne Lizenz können Sie Projekte mit bis zu 250 Personen bearbeiten. Größere Dateien lassen sich trotzdem importieren. Das Projekt ist danach schreibgeschützt: Sie können lesen, suchen und exportieren, aber nichts ändern. Auch ein weiterer Import in dieses Projekt ist dann nicht möglich.

## Häufige Fragen

### Geht meine GEDCOM-Datei dabei kaputt?

Nein. Korrekturen wirken nur auf das, was importiert wird. Die Datei bleibt unverändert.

### Kann ich eine neuere Datei noch einmal importieren?

Ja. Famtrace vergleicht sie mit dem früheren Import, wenn es sie wiedererkennt. Datensätze, die in der Datei fehlen, werden nicht automatisch gelöscht.

### Was passiert mit fehlenden Bildern?

Medien, die nicht gefunden und nicht zugeordnet wurden, werden mit dem alten Pfad übernommen. Ein Pfad ist die Angabe, wo eine Datei liegt.
