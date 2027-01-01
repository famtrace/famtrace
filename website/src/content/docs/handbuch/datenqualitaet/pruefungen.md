---
title: Prüfungen
description: So finden Sie widersprüchliche Angaben und mögliche Dubletten in Ihrem Projekt.
sidebar:
  order: 1
---

Famtrace prüft Ihre Daten auf Widersprüche, mögliche Dubletten, Medien ohne Verknüpfung und fehlende Mediendateien. Eine Dublette ist ein Eintrag, der doppelt erfasst wurde. Jede Auffälligkeit heißt **Hinweis**. Ein Hinweis ändert nichts an Ihren Daten.

## Wann wird geprüft?

Die Prüfung läuft von selbst nach einem Import und nach Ihren Änderungen. Ob Mediendateien fehlen, sieht Famtrace außerdem beim Öffnen des Projekts und der Seite **Prüfungen** nach. Die Dublettensuche startet erst, wenn Sie kurz nicht mehr bearbeiten. Mit **Alles neu prüfen** starten Sie einen vollständigen Durchlauf.

Sie finden die Hinweise in der Seitenleiste unter **Prüfungen**. Gehören sie zu einer Person oder Familie, stehen sie auch auf deren Seite.

![Seite Prüfungen: links die Personen mit Hinweisen, rechts die Zeitleiste einer Person](../../../../assets/handbook/pruefungen.png)

## Aufbau der Seite

Links steht jede Person mit Hinweisen einmal, auch wenn mehrere Angaben auffallen. Die Zahl rechts sagt, wie viele Hinweise es sind. Die Liste hat drei Abschnitte, die Sie mit einem Klick auf die Überschrift zuklappen:

- **Kann nicht stimmen**: Angaben, die sich widersprechen oder sehr unwahrscheinlich sind. Betrifft ein Hinweis nur eine Familie, etwa Scheidung und Annullierung zugleich, steht dort die Familie.
- **Vielleicht doppelt**: Personen, die dieselbe sein könnten, das ähnlichste Paar zuerst. Darüber stehen Orte, Quellen, Registerbegriffe und Familien, die doppelt sein könnten.
- **Zum Aufräumen**: Assoziationen ohne Person, nicht lesbare Daten, Medien ohne Verknüpfung, fehlende Mediendateien und Angaben aus anderen Programmen.

Bei vielen Einträgen zeigt ein Abschnitt zuerst 50. Mit **50 weitere anzeigen** holen Sie die nächsten.

Bei ungenauen Daten wie `um 1850` meldet Famtrace nur dann etwas, wenn der Widerspruch auch bei günstigster Auslegung bleibt. Freitext-Daten werden nicht auf Widersprüche geprüft, aber selbst als **Datum nicht einzuordnen** gemeldet.

## Einen Hinweis bearbeiten

1. Klicken Sie links auf eine Person. Rechts sehen Sie ihre Daten als Zeitleiste. Was auffällt, steht farbig darunter, zum Beispiel „mit 10 Jahren“. Unter jedem Datum steht die Quelle mit Fundstelle, ein Klick auf den Titel öffnet sie.
2. Passen mehrere Angaben zum selben Datum nicht, nennt Famtrace dieses Datum als wahrscheinliche Ursache und hebt es hervor.
3. Klicken Sie in der Zeile auf **Ändern**. Das Ereignis öffnet sich zum Bearbeiten. Ist das Datum berichtigt, verschwindet der Hinweis von selbst.

Das runde Fragezeichen neben dem Satz erklärt, was der Hinweis bedeutet und was Sie tun können. **Person öffnen** führt zur Seite der Person. Mit den Pfeilen unten blättern Sie zum nächsten Eintrag.

### Wenn die Angabe stimmt

Ist eine Angabe richtig, obwohl sie ungewöhnlich ist, klicken Sie auf **Stimmt alles so**. Der Eintrag verschwindet aus der Liste. Direkt danach nehmen Sie das mit **Rückgängig** zurück. Hat eine Person mehrere Hinweise, bestätigen Sie mit **Stimmt so** in der Zeile nur einen davon.

So holen Sie einen bestätigten Hinweis später zurück:

1. Klicken Sie links ganz unten auf **Als richtig bestätigt**.
2. Klicken Sie beim Hinweis auf **Wiederherstellen**.

### Zwei Personen oder dieselbe?

Unter **Vielleicht doppelt** stehen beide Personen nebeneinander. Farbig ist, was sich unterscheidet. Unter Geburt und Tod stehen die Quellen mit Fundstelle, ein Klick auf den Titel öffnet die Quelle. Dort landen auch Geschwister, die weniger als 200 Tage auseinander geboren sind.

- **Dieselbe Person, vergleichen** öffnet den Vergleich mit allen Angaben und Quellen. Siehe [Dubletten zusammenführen](/famtrace/handbuch/datenqualitaet/dubletten/).
- **Zwei Personen, stimmt so** bestätigt, dass es zwei Personen sind.
- **Datum ändern…** gibt es bei Geschwistern. Sie wählen, bei wem Sie das Geburtsdatum bearbeiten.

## Hinweise zu Geburt, Tod und Ereignissen

| Hinweis | Bedeutung |
| --- | --- |
| Geburt nach Tod | Das Geburtsdatum liegt nach dem Sterbedatum. |
| Ereignis vor Geburt | Ein Ereignis liegt vor der Geburt. |
| Ereignis nach Tod | Ein Ereignis, das zu Lebzeiten geschieht, liegt nach dem Tod. |
| Bestattung o. Ä. vor Tod | Ein Ereignis nach dem Tod, etwa die Bestattung, liegt vor dem Sterbedatum. |
| Datum in Zukunft | Ein Datum liegt nach dem heutigen Tag. |
| Datum weit vor allen anderen | Ein Datum liegt mehr als 150 Jahre vor dem Hauptteil Ihrer Daten, oft ein Tippfehler. |
| Lebensspanne zu lang | Zwischen Geburt und Tod liegen mehr als 120 Jahre. |
| Datum nicht einzuordnen | In einem Datumsfeld einer Person oder Familie steht Text, den Famtrace zeitlich nicht einordnen kann, etwa `(kurz nach dem Krieg)` oder `1850?`. |

**Datum nicht einzuordnen** finden Sie unter **Zum Aufräumen**. Die Zeile nennt den Eintrag, das Ereignis und das Datum. Ein Klick auf das Ereignis führt direkt zum Ereignis bei der Person oder Familie. Korrigieren Sie dort das Datum, dann verschwindet der Hinweis. Welche Schreibweisen Famtrace liest, steht unter [Datum eingeben](/famtrace/handbuch/schreibweisen/datum/).

## Hinweise zu Eltern, Kindern und Ehen

Als Mutter gilt die Ehefrau der Familie, als Vater der Ehemann. Die Alters- und Geburtsprüfungen betrachten nur leibliche Kinder.

| Hinweis | Wird gemeldet, wenn |
| --- | --- |
| Mutter zu jung | die Mutter bei der Geburt unter 12 Jahre alt war |
| Mutter zu alt | die Mutter bei der Geburt über 60 Jahre alt war |
| Vater zu jung | der Vater bei der Geburt unter 14 Jahre alt war |
| Vater zu alt | der Vater bei der Geburt über 90 Jahre alt war |
| Kind vor Elternteil geboren | das Kind älter ist als Vater oder Mutter |
| Zeugung nach Tod des Vaters | das Kind mehr als 302 Tage nach dem Tod des Vaters geboren wurde |
| Geschwisterabstand unplausibel | zwei Geschwister weniger als 200 Tage auseinander liegen |
| Heirat vor Geburt | die Heirat vor der Geburt eines Partners liegt |
| Heirat im Kindesalter | ein Partner bei der Heirat unter 14 Jahre alt war |
| Scheidung und Annullierung | zu einer Ehe beides eingetragen ist |

Zwillinge und andere Mehrlinge meldet Famtrace beim Geschwisterabstand nicht, wenn sie höchstens zwei Tage auseinander liegen oder als Mehrlinge verknüpft sind.

## Hinweise zu Verknüpfungen

| Hinweis | Bedeutung |
| --- | --- |
| Zirkel in der Abstammung | Eine Person ist ihr eigener Vorfahr. |
| Elternteil und Kind zugleich | Eine Person ist in derselben Familie Partner und Kind. |
| Mit sich selbst verheiratet | Beide Partner sind dieselbe Person. |
| Mehrere leibliche Elternpaare | Ein Kind ist in mehreren Familien als leiblich eingetragen. Die Beziehungsart ändern Sie beim Kind mit dem Stift im Kasten **Eltern**. |

## Hinweise zu Medien

| Hinweis | Bedeutung |
| --- | --- |
| Medium ohne Verknüpfung | Ein Medium ist mit keiner Person, keiner Familie, keinem Ereignis, keinem Ort und keiner Quelle verknüpft. |
| Fehlende Mediendateien | Die Datei eines Mediums wurde auf diesem Rechner nicht gefunden. Weblinks sind ausgenommen. |

Gemeint sind Medien, die in Famtrace unter **Medien** stehen. Dateien auf Ihrer Festplatte, zu denen es in Famtrace kein Medium gibt, werden nicht gesucht.

In der Zeile sehen Sie Vorschaubild, Name und Dateipfad, bei Weblinks die Adresse. Sie haben diese Möglichkeiten:

- Ein Klick auf den Namen öffnet das Medium zum Bearbeiten.
- **Löschen** entfernt nach einer Rückfrage nur den Eintrag in Famtrace. Die Datei auf Ihrer Festplatte bleibt erhalten. Gelöschte Medien finden Sie im [Papierkorb](/famtrace/handbuch/datenqualitaet/papierkorb/).
- **Stimmt so** blendet den Hinweis aus, wenn das Medium ohne Verknüpfung bleiben soll.

### Fehlende Mediendateien

Die Zeilen und Möglichkeiten sind dieselben. Die Spalte **Verknüpft mit** nennt die Anzahl der Verknüpfungen eines Mediums. Ein Klick auf die Zahl öffnet die Liste aller verknüpften Einträge. Mit dem Zurück-Pfeil kommen Sie wieder zur Prüfung.

Vor dem Löschen nennt die Rückfrage, wie viele Verknüpfungen mit dem Medium gelöscht werden.

Liegen die Dateien jetzt in einem anderen Ordner, etwa nach einem Umzug auf einen neuen Computer, klicken Sie über der Liste auf **Medienordner festlegen…**. Famtrace sucht die Dateien wie auf der Seite [Medien](/famtrace/handbuch/quellen/medien/) und zeigt, wie viele es gefunden hat. Die gefundenen Medien verschwinden aus der Liste.

## Hinweise zu doppelten Einträgen

- **Mögliche Dublette**: zwei Personen sehen nach derselben Person aus. Siehe [Dubletten zusammenführen](/famtrace/handbuch/datenqualitaet/dubletten/).
- **Ort möglicherweise doppelt**: Orte mit gleicher Schreibweise, zum Beispiel „München“ und „Muenchen“. Liegen ihre Koordinaten mehr als 5 km auseinander, wird nichts gemeldet.
- **Ort mit weniger Ebenen doppelt**: etwa „Ingelheim“ und „Ingelheim, Rheinland-Pfalz“.
- **Quelle möglicherweise doppelt**: gleicher Titel und passender Autor.
- **Registerbegriff möglicherweise doppelt**: gleicher Name im selben Register.
- **Paar hat mehrere Familien**: Zwei Familien desselben Paares gelten nicht als doppelt, wenn eine Scheidung oder Annullierung zwischen den Heiraten liegt. Fehlt die Scheidung oder sind keine Daten eingetragen, bleibt der Hinweis, und Sie können bei einer erneuten Heirat auf **Stimmt so** klicken.

## Assoziationen zuordnen

Wurde beim [Import](/famtrace/handbuch/gedcom/import/) oder unter [Bereinigen](/famtrace/handbuch/datenqualitaet/bereinigen/) „Als Assoziation“ gewählt, steht links unter **Zum Aufräumen** der Eintrag **Assoziation zuordnen**. Jede Zeile ist ein Ereignis, etwa „Pate“, das noch auf die passende Person wartet. Daneben steht der Vorschlag, die Anzahl möglicher Personen oder **Niemand gefunden**.

- Über der Liste lässt sich nach der Ereignisart und nach dem Namen der Person filtern.
- **Zuordnen** in einer Zeile öffnet die Maske bei diesem Eintrag. **Alle durchgehen** beginnt beim ersten.
- Die Maske blättert in der Reihenfolge der Liste. Filtern Sie nach einem Namen, zeigt sie nur diese Einträge. Die Ereignisart können Sie auch in der Maske wechseln.
- Auch der Hinweis auf der Seite der Person führt dorthin.

### Die Maske

Links steht, bei wem das Ereignis eingetragen ist, rechts, bei wem daraus die Verbindung wird. Die Tabelle vergleicht Name, Datum und Ort. **weicht ab** ist nur ein Hinweis und verhindert nichts.

1. Stimmt die vorgeschlagene Person nicht, **Andere Person wählen**. Gibt es mehrere oder keine Vorschläge, zuerst eine Person aus der Liste wählen oder über **Andere Person suchen (Nachname, Vorname)** finden. Ohne Vorschlag steht der Name aus dem Ereignistext schon im Suchfeld, und die Suche startet von selbst.
2. Bei **Verbinden mit** das Ereignis wählen, etwa die Taufe, oder **ohne Ereignis**.
3. Unter **Ergebnis** ist zu sehen, was danach im Lebenslauf steht.
4. Auf **Zuordnen und weiter** klicken oder die Eingabetaste drücken. Das Ereignis entfällt, seine Quellen wandern zur Assoziation.

Weitere Möglichkeiten:

- **Als Ereignis behalten**: Der Eintrag bleibt, wie er ist, und wird nicht mehr vorgeschlagen. Unter **Als richtig bestätigt** lässt er sich wiederherstellen.
- **Als Notiz behalten**: Aus dem Ereignis wird eine Notiz bei der Person.
- **Später**: weiter zum nächsten Eintrag. Mit den Pfeiltasten lässt sich blättern.

**Eindeutige übernehmen** ordnet in einem Schritt alle Einträge zu, zu denen genau eine Person mit passendem Ereignis am selben Tag gefunden wurde. Direkt danach lässt sich die Zuordnung mit **Rückgängig** zurücknehmen. 
Ein Ereignis mit eigener Notiz, Medien, Ursache, Alter, Religion, Adresse oder anderen Zusatzangaben, die eine Assoziation nicht aufnehmen kann, bleibt ein Ereignis und erscheint nicht in der Prüfung.

## Doppelte Orte, Quellen, Register und Familien

Doppelte Orte, Quellen, Registerbegriffe und Familien stehen in einer Tabelle. Mit **Zusammenführen** öffnen Sie ein Paar, mit **Alle durchgehen** sehen Sie alle nacheinander an. Die Reihenfolge ist dieselbe wie in der Liste, und ein Filter gilt auch dort. Direkt nach dem Zusammenführen bietet Famtrace **Rückgängig** an.

## Mehrere Hinweise auf einmal bearbeiten

Dafür gibt es die Tabelle. Bei den Einträgen unter **Zum Aufräumen** und bei doppelten Orten, Quellen, Registerbegriffen und Familien sehen Sie sie sofort. Für die anderen Hinweise wählen Sie oben links statt **Alle Hinweise** eine Art, zum Beispiel **Mutter zu jung**, und klicken Sie darunter auf **Als Tabelle zeigen**.

1. Haken Sie links vor den Zeilen die Hinweise an, die Sie bearbeiten möchten. Mit dem Kästchen links in der Kopfzeile der Tabelle haken Sie alle angezeigten an. Filtern Sie nach einem Namen, sind das nur die gefilterten.
2. Klicken Sie über der Liste auf die Aktion:
   - **Löschen** gibt es bei den Hinweisen zu Medien. Die Rückfrage nennt die Anzahl der Medien und ihrer Verknüpfungen. Die Verknüpfungen werden mitgelöscht.
   - **Stimmt so** bestätigt alle ausgewählten Hinweise.
   - **Wiederherstellen** holt unter **Als richtig bestätigt** alle ausgewählten Hinweise zurück.

Ausgeblendete Zeilen werden nie mitbearbeitet. Bei **Assoziation zuordnen** und bei den Angaben aus anderen Programmen gibt es keine Auswahl, in einem schreibgeschützten Projekt ebenfalls nicht.

## Hinweise suchen, filtern und sortieren

- Mit **Namen suchen…** oben links finden Sie die Hinweise zu einer Person oder Familie.
- Im Feld darunter wählen Sie eine Art von Hinweisen. Dort gibt es auch **Nur Personen**, **Nur Familien** und Ähnliches, wenn Hinweise zu mehreren davon vorliegen.
- In einer Tabelle wählen Sie bei **Sortieren:** **Name**, **Ähnlichkeit**, **Abstand** oder **Datum**. **Ähnlichkeit** gibt es bei **Mögliche Dublette** und ist dort vorgewählt, das ähnlichste Paar zuerst. Der Abstand sagt, wie weit die Angabe daneben liegt. Ein zweiter Klick dreht die Reihenfolge um. **Ähnlichkeit**, **Abstand** und **Datum** gibt es nur, wo solche Werte vorhanden sind.

## Weitere Felder

Manche Angaben aus einer GEDCOM-Datei haben in Famtrace kein eigenes Feld. Sie bleiben unverändert unter **Weitere Felder** beim Datensatz erhalten. Die Seite **Prüfungen** zeigt Ihnen, welche das sind. Statt des Kürzels aus der Datei steht überall im Programm, was das Feld bedeutet, soweit das belegt ist. Das Kürzel sehen Sie, wenn Sie mit der Maus auf den Namen zeigen. Auch Unterfelder wie **Datum** oder **Ort** tragen verständliche Namen. Dafür muss keine Prüfung laufen, und Sie können nichts davon als richtig bestätigen.

1. Klicken Sie links unter **Zum Aufräumen** auf **Angaben aus anderen Programmen**. Die Zeile darunter sagt, wie viele verschiedene Felder es gibt. Den Eintrag sehen Sie nur, wenn solche Felder vorhanden sind. Ausgeblendete Felder zählen nicht mit.
2. Klicken Sie auf ein Feld. Die Tabelle nennt unter **Vorkommen bei**, ob Personen, Familien oder Quellen das Feld tragen, und unter **Anzahl**, wie oft. Die häufigsten stehen oben. Statt des Kürzels steht dort, was das Feld bedeutet. Darunter stehen das Kürzel und woher die Bedeutung bekannt ist, etwa **Bekannt aus Heredis** oder **GEDCOM-Standard**. **Bedeutung nicht bekannt** heißt: Für dieses Kürzel liegt keine belegte Erklärung vor. Ein Name, den Sie selbst vergeben, geht vor.
3. Klicken Sie auf einen Eintrag, um die Person, Familie oder Quelle zu öffnen. Angaben zu einem Ereignis stehen bei der Person oder Familie, zu der das Ereignis gehört. Sie sehen die Angabe dort, wenn Sie das Ereignis auf der Personen- oder Familienseite zum Bearbeiten öffnen. Die Felder einer Quelle ändern Sie auf der Seite **Quellen**, wenn Sie die Quelle bearbeiten.

Mit dem Auswahlfeld oben links schränken Sie auch die Weiteren Felder auf Personen, Familien oder Quellen ein.

### Verwaltungsfelder

Manche Programme führen Angaben nur für sich selbst, zum Beispiel das Anlagedatum oder den Suchstatus. Famtrace blendet diese **Verwaltungsfelder** aus, auf der Seite **Prüfungen**, bei Personen, Familien, Ereignissen und Quellen und im Personenbericht. Gespeichert bleiben sie trotzdem, auch wenn Sie andere Felder ändern.

Unter der Liste steht, wie viele Verwaltungsfelder ausgeblendet sind. Ein Klick auf **Anzeigen** blendet sie überall ein, sie sind dann mit **Verwaltung** gekennzeichnet. **Verwaltungsfelder ausblenden** macht das wieder rückgängig. Denselben Schalter finden Sie in den [Einstellungen](/famtrace/handbuch/einstellungen/allgemein/) unter **Eigene Tags**.

Haben Sie ein solches Feld selbst benannt, gilt Ihre Einstellung **Ausblenden** für dieses Feld.

### Ein Feld benennen oder ausblenden

Ein kryptisches Kürzel wie `_HTITL` können Sie benennen. Öffnen Sie das Feld und klicken Sie auf **Benennen**, bei einem schon benannten Feld auf **Bearbeiten**. Mit **Ausblenden (Daten bleiben erhalten)** verstecken Sie ein Feld. Es erscheint dann weder in dieser Liste noch beim Datensatz. Alle benannten Felder finden Sie auch in den **Einstellungen** unter **Eigene Tags** bei **Feld-Tags (Zusatzfelder)**.

### Ein Feld neu zuordnen

Wenn die Angaben eines Felds an eine andere Stelle gehören, ordnen Sie diese in einem Schritt für alle Datensätze neu zu.

1. Öffnen Sie das Feld und klicken Sie auf **Neu zuordnen…**.
2. Kommt das Feld an mehreren Stellen vor, wählen Sie bei **Gilt für** eine davon: Personen, Familien, Ereignisse oder Quellen. Ein Lauf betrifft genau eine Stelle.
3. Wählen Sie das **Ziel**:
   - **Ereignis oder Merkmal** (nur bei Personen und Familien): Aus jeder Angabe wird ein Eintrag der gewählten Art. Datum, Ort und Adresse landen in den passenden Feldern. Was Famtrace nicht zuordnen kann, bleibt als weiteres Feld am Ereignis. Bei den Arten `EVEN` und `FACT` geben Sie zusätzlich eine **Bezeichnung** an.
   - **Festes Textfeld**, zum Beispiel Spitzname, Notizen oder Autor: Notizen werden als neue Zeile angehängt. Alle anderen Felder füllt Famtrace nur, wenn sie leer sind. Angaben mit Unterfeldern bleiben, wo sie sind.
   - **Anderes Feld**: Die Angabe zieht unter ein anderes Kürzel. Steht dort schon etwas, bleiben beide Werte erhalten.
4. Prüfen Sie die Vorschau. Sie zeigt, wie viele Einträge umgestellt werden, wie viele warum unverändert bleiben, und einige Beispiele.
5. Klicken Sie auf **Umstellen** und bestätigen Sie.

Direkt danach erscheint unten rechts eine Meldung. Mit **Rückgängig** nehmen Sie den Lauf dort zurück. Später finden Sie ihn unter **Bereinigen** unter **Etwas rückgängig machen**. Wurde ein Datensatz oder ein dabei angelegtes Ereignis seitdem geändert, bleibt beides so, wie es ist. In einem schreibgeschützten Projekt können Sie nichts benennen, neu zuordnen oder löschen.

### Ein Feld löschen

Brauchen Sie die Angaben eines Felds nicht mehr, entfernen Sie das Feld in einem Schritt.

1. Klicken Sie in der Liste beim Feld auf den Papierkorb, oder öffnen Sie das Feld und klicken Sie auf **Löschen**.
2. Prüfen Sie die Rückfrage. Sie nennt die Anzahl der Einträge und, wenn das Feld bei mehreren Arten vorkommt, die Anzahl je Art. Angaben zu einem Ereignis zählen bei der Person oder Familie.
3. Klicken Sie auf **Löschen**.

Gelöscht wird immer im ganzen Projekt, unabhängig von der Auswahl oben links. Personen, Familien, Ereignisse und Quellen selbst bleiben erhalten. In einem späteren GEDCOM-Export fehlen die gelöschten Angaben.

Direkt danach erscheint unten rechts eine Meldung mit **Rückgängig**. Später nehmen Sie den Lauf unter **Bereinigen** unter **Etwas rückgängig machen** zurück. Datensätze, die seitdem geändert wurden, bleiben dabei so, wie sie sind.
