---
title: Bereinigen
description: So korrigieren Sie Schreibweisen, Zeichenfehler, Ereignisarten und Angaben von Ereignissen in vielen Datensätzen auf einmal.
sidebar:
  order: 4
---

Unter **Bereinigen** in der Seitenleiste beheben Sie denselben Fehler an vielen Stellen auf einmal. Die Seite fragt **Was möchten Sie tun?** und bietet fünf Aufgaben an:

- **Ein Wort überall ersetzen**
- **Verschiedene Schreibweisen angleichen**
- **Fehlerhafte Umlaute korrigieren**
- **Eigene Ereignisse richtig einordnen**
- **Viele Ereignisse auf einmal ändern**

Ein Klick auf eine Zeile öffnet die Aufgabe. Mit **Alle Aufgaben** oben links kommen Sie zurück. Bei **Eigene Ereignisse richtig einordnen** steht nach kurzer Zeit, wie viele Vorschläge es gibt, oder **Nichts gefunden**. Darunter führt **Etwas rückgängig machen** zu den [früheren Änderungen](#änderungen-zurücknehmen). Vor größeren Änderungen lohnt sich eine [Sicherung](/famtrace/handbuch/einstellungen/sicherung/).

## Suchen und Ersetzen

Wählen Sie **Ein Wort überall ersetzen**.

1. Geben Sie bei **Suchen nach** den alten Text ein.
2. Geben Sie bei **Ersetzen durch** den neuen Text ein.
3. Wählen Sie bei **Suchen in** die Bereiche: **Orte**, **Ortsangaben in Ereignissen**, **Namen**, **Ereignistexte**, **Adressen**, **Quellen**, **Medien**, **Register**, **Referenznummern** und **Notizen**.
4. Sehen Sie sich die Treffer an. Jeder zeigt den Text vorher und nachher. Entfernen Sie den Haken, wo nichts geändert werden soll.
5. Klicken Sie auf **… Treffer ersetzen**. Die Rückfrage zeigt, wie viele Treffer auf welche Felder entfallen.
6. Bestätigen Sie mit **Ersetzen**. Bei vielen Treffern zeigt ein Balken den Fortschritt.

Zur Suche gibt es **Ganzes Wort**, **Groß-/Kleinschreibung** und **Regulärer Ausdruck**. Ein regulärer Ausdruck ist eine Suchsprache mit Platzhaltern. Sie brauchen ihn normalerweise nicht.

Manche Treffer sind gesperrt. Das passiert, wenn das Ergebnis leer wäre oder ein Ort danach so hieße wie ein vorhandener. Dasselbe gilt für einen Registereintrag, der danach so hieße wie ein anderer im selben Register. Solche Orte und Einträge führen Sie besser zusammen.

### Was die Bereiche durchsuchen

- **Orte**: die Namen der Orte und ihre Namensvarianten.
- **Ortsangaben in Ereignissen**: Ortsangaben, die mit keinem Ort verknüpft sind.
- **Namen**: Vornamen, Nachnamen, Spitznamen, Namenspräfixe sowie Titelpräfixe und -suffixe, auch bei weiteren Namen.
- **Ereignistexte**: Beschreibung, Ursache, frei eingegebene Art, Konfession und die Rolle bei Assoziationen.
- **Adressen**: alle Zeilen der Adresse eines Ereignisses, auch Telefon, E-Mail, Fax und Webseite. **Adresse (Freitext)** wird nur durchsucht, wenn keine Adresszeile von der Straße bis zum Land ausgefüllt ist. Ändern Sie eine dieser Zeilen, entfällt ein älterer Freitext derselben Adresse. **Rückgängig** holt ihn wieder.
- **Quellen**: Titel, Autor, Veröffentlichung und Archiv der Quellen sowie das **Zitat-Detail** der Quellenangaben.
- **Medien**: die Titel. Dateinamen und Pfade bleiben unverändert.
- **Register**: die Bezeichnung der Registereinträge. Eine Änderung gilt überall, wo der Eintrag verwendet wird.
- **Referenznummern**: Nummer und Typ.
- **Notizen**: alle Notizen und der **Vermerk zum fehlenden Partner**.

Nicht durchsucht werden Datumsangaben, Altersangaben, Dateipfade und die Angaben unter **Weitere Felder**.

:::caution[Leeres Feld bei Ersetzen durch]
Lassen Sie **Ersetzen durch** leer, wird der gesuchte Text gelöscht.
:::

## Schreibweisen vereinheitlichen

Wählen Sie **Verschiedene Schreibweisen angleichen**. Famtrace sammelt Werte, die sich nur in Umlauten, Großschreibung oder Leerzeichen unterscheiden.

1. Wählen Sie das Feld: **Nachname**, **Vorname**, **Ortsangabe (Freitext)** oder **Archiv der Quelle**.
2. Wählen Sie links eine Gruppe.
3. Wählen Sie unter **Ziel** die richtige Schreibweise. Vorgewählt ist die häufigste.
4. Entfernen Sie bei **Ersetzen** den Haken an Schreibweisen, die bleiben sollen.
5. Klicken Sie auf **Zu „…“ vereinheitlichen** und bestätigen Sie mit **Vereinheitlichen**.

Bei Namen können Sie **Klang ähnlich** zuschalten. Prüfen Sie diese Gruppen besonders gut. **Alte Schreibweise als Namensvariante behalten** ist bei Namen angehakt. So bleibt die Schreibung aus der Quelle erhalten.

Mit **Gruppe ignorieren** blenden Sie eine Gruppe aus. Das gilt nur, bis Sie die Ansicht wechseln.

## Zeichenfehler

Wurde eine Datei beim Import mit dem falschen Zeichensatz gelesen, steht etwa „StraÃŸe“ statt „Straße“ in Ihren Daten. Hier zeigt Famtrace solche Texte, ohne dass Sie etwas eingeben müssen. Durchsucht werden dieselben Felder wie bei **Suchen und Ersetzen**.

1. Wählen Sie **Fehlerhafte Umlaute korrigieren**. Die Liste wird geladen.
2. Sehen Sie sich die Treffer an. Jeder zeigt den Text vorher und nachher. Entfernen Sie den Haken, wo nichts geändert werden soll.
3. Klicken Sie auf **… Texte korrigieren**.
4. Bestätigen Sie mit **Korrigieren**.

Korrigiert werden nur die fehlerhaften Zeichen. Richtige Umlaute im selben Text bleiben, wie sie sind. Heißt ein Ort oder ein Registereintrag nach der Korrektur wie ein vorhandener, ist der Treffer gesperrt. Führen Sie beide besser zusammen. Ein Lauf lässt sich wie jeder andere [zurücknehmen](#änderungen-zurücknehmen). Findet Famtrace nichts, steht dort **Keine Zeichenfehler gefunden**. In einem schreibgeschützten Projekt sehen Sie die Treffer nur.

## Ereignisarten umstellen

Manche Programme erlauben eigene Namen für Ereignisse, etwa „Erneute Heirat“. Unter **Eigene Ereignisse richtig einordnen** machen Sie daraus Standard-Ereignisarten oder Assoziationen, also Verbindungen wie Pate oder Trauzeuge. Die Möglichkeiten sind dieselben wie beim Schritt **Ereignisse zuordnen** im [Import](/famtrace/handbuch/gedcom/import/).

1. Wählen Sie links einen Namen.
2. Sehen Sie sich die Beispiele an.
3. Wählen Sie, wie umgestellt werden soll. Unten steht, wie viele Ereignisse sich ändern.
4. Klicken Sie auf **… Ereignisse umstellen** und bestätigen Sie mit **Umstellen**.

Mit **Eigene Ereignisart behalten** und **Behalten** schlägt Famtrace den Namen nicht mehr vor. Unter **Behalten** links unten holen Sie ihn mit **Wiederherstellen** zurück. Ihre Wahl gilt auch für künftige Importe.

### Selbst benannte Ereignisse als Assoziation übernehmen

Steht zum Beispiel „Pate“ oder „Trauzeuge“ als eigenes Ereignis bei einer Person, lässt sich daraus eine [Assoziation](/famtrace/handbuch/personen/paten-und-trauzeugen/) machen. Das geht nur bei Ereignissen von Personen, nicht bei Familienereignissen oder Statuswerten.

1. Links den Namen wählen.
2. **Als Assoziation (z. B. Pate, Patin, Trauzeuge)** wählen.
3. Die **Rolle** kontrollieren. Vorgeschlagen wird der Name des Ereignisses.
4. Auf **Unter Prüfungen zuordnen** klicken.

Mit dem Klick wird noch nichts umgewandelt. Die Maske [Assoziationen zuordnen](/famtrace/handbuch/datenqualitaet/pruefungen/#assoziationen-zuordnen) öffnet sich mit den Einträgen dieses Namens. Dort wird jeder Eintrag der passenden Person oder dem Paar zugeordnet. Bis dahin bleibt er ein Ereignis.

Nach der Zuordnung stehen Rolle und Person bei der Assoziation. Der Text des Ereignisses und seine Notiz wandern zusammen in die Notiz der Assoziation. Ordnen Sie niemanden zu, kommen beide in die Notiz der Person.

Ein Ereignis mit weiteren Angaben, etwa einem Medium, einer Ursache oder einem Sperrvermerk, bleibt ein Ereignis, weil eine Assoziation dafür keinen Platz hat. Famtrace nennt die Zahl dieser Ereignisse vorab. Lässt sich kein Ereignis eines Namens umwandeln, fehlt der Knopf **Unter Prüfungen zuordnen**, und der Name wird nicht mehr als Assoziation vorgeschlagen.

## Ereignisse bearbeiten: viele Ereignisse auf einmal ändern

Hier suchen Sie Ereignisse einer Art nach ihren Angaben und ändern alle Treffer in einem Schritt. Ein Beispiel: Jede Eheschließung vor Juni 1798, bei der die Art fehlt, wird als kirchlich gekennzeichnet.

![Aufgabe Viele Ereignisse auf einmal ändern: Eheschließungen vor 1840 ohne Art der Heirat werden auf kirchlich gesetzt](../../../../assets/handbook/ereignisse-bearbeiten.png)

### Ereignisse suchen

1. Wählen Sie **Viele Ereignisse auf einmal ändern**.
2. Wählen Sie die **Ereignisart**, etwa **Eheschließung**.
3. Stellen Sie unter **Bedingungen** ein, was zutreffen muss. Mit **Bedingung** kommt eine Zeile dazu. Alle Bedingungen müssen zugleich zutreffen.

Beim Datum wählen Sie **vor**, **ab**, **zwischen**, **fehlt** oder **vorhanden**. Bei anderen Angaben gibt es zum Beispiel **ist** oder **enthält**. Eine Zeile ohne Wert zählt nicht mit. Ereignisse, deren Datum fehlt oder zu ungenau für den Vergleich ist, sind bei einer Datumsbedingung nicht enthalten. Famtrace nennt ihre Zahl.

### Treffer ändern

1. Legen Sie unter **Ändern** fest, was passieren soll: **setzen auf**, **leeren** oder, nur bei Notizen, **anhängen**. Mit **Änderung** ändern Sie weitere Angaben zugleich.
2. Prüfen Sie die Treffer. Jeder zeigt vorher und nachher. Entfernen Sie den Haken, wo nichts geändert werden soll. **Alle abwählen** hilft, wenn Sie nur wenige ändern wollen.
3. Klicken Sie auf **… Ereignisse ändern**.
4. Lesen Sie Bedingungen und Änderungen in der Rückfrage und bestätigen Sie mit **Ändern**.

Das Datum selbst können Sie hier nicht ändern. Ohne Bedingung trifft die Änderung alle Ereignisse der gewählten Art. In einem schreibgeschützten Projekt können Sie nur suchen.

## Änderungen zurücknehmen

Direkt nach dem Ersetzen, Vereinheitlichen, Korrigieren, Umstellen oder Ändern erscheint unten rechts eine Meldung mit **Rückgängig**. Sie bleibt, bis Sie diese schließen oder die Ansicht wechseln. Später gehen Sie so vor:

1. Klicken Sie auf **Etwas rückgängig machen**, auf der Startseite oder oben rechts in einer Aufgabe.
2. Klicken Sie beim gewünschten Lauf auf **Rückgängig** und bestätigen Sie mit **Rückgängig machen**.

Ein Lauf ist eine solche Änderung in einem Schritt. Unter **Etwas rückgängig machen** stehen auch die Zuordnungen, die Sie unter [Prüfungen](/famtrace/handbuch/datenqualitaet/pruefungen/) bei **Weitere Felder** vorgenommen haben. Was Sie seitdem erneut geändert haben, bleibt unangetastet. Famtrace sagt Ihnen, wie viele Werte zurückgesetzt und wie viele übersprungen wurden.
