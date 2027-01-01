---
title: Datei erneut importieren
description: So übernehmen Sie eine neuere GEDCOM-Datei, ohne Ihre eigenen Änderungen in Famtrace zu verlieren.
sidebar:
  order: 3
---

Sie pflegen Ihren Stammbaum noch in einem anderen Programm oder haben eine neuere Fassung bekommen? Dann können Sie die Datei noch einmal importieren. Famtrace legt dabei nicht alles doppelt an, sondern gleicht die neue Datei mit dem früheren Import ab.

## Wie erkennt Famtrace die Datei wieder?

1. Öffnen Sie Ihr Projekt, klicken Sie oben links auf den Projektnamen und dann auf **GEDCOM-Import**.
2. Klicken Sie auf **GEDCOM-Datei auswählen** und wählen Sie die neue `.ged`-Datei.
3. Warten Sie, bis **Prüfe frühere Importe…** verschwunden ist.

Famtrace vergleicht die Personen der Datei mit Ihren früheren Importen. Es achtet vor allem auf die Kennungen. Das sind die Nummern, unter denen Personen in der Datei geführt werden. Auch das Ursprungsprogramm und der Dateiname zählen ein wenig.

- Steht dort **Neue Fassung eines früheren Imports**, gleicht Famtrace ab.
- Fehlt diese Zeile, behandelt Famtrace die Datei als neuen Import. Personen, die es schon gibt, ordnen Sie dann im Schritt **Personen vergleichen** zu, siehe [Datei importieren](/famtrace/handbuch/gedcom/import/).

Die weiteren Schritte sind dieselben wie beim ersten Import. Die Frage nach fehlenden Bildern im Schritt **Angaben prüfen** gibt es beim Abgleich nicht.

:::caution[Ohne Rückfrage, wenn nichts zu entscheiden ist]
Widerspricht sich nichts und gibt es keine Hinweise, wendet Famtrace den Abgleich sofort an. Sie können ihn danach noch [zurücknehmen](#import-zurücknehmen).
:::

## Was wird ohne Rückfrage übernommen?

Famtrace merkt sich, was beim letzten Import in der Datei stand. So kann es unterscheiden, wer etwas geändert hat.

- Nur die Datei hat etwas geändert: Die Änderung wird übernommen. Das gilt auch für neue und entfernte Ereignisse.
- Nur Sie haben etwas geändert: Ihre Angabe bleibt.
- Neue Personen, Familien und Quellen werden angelegt.
- Quellenangaben und Notizen an Namen, die ein früherer Import noch nicht übernommen hat, werden ergänzt. Das gilt auch für weitere Angaben am Namen, die Famtrace nur für den Export aufbewahrt. Rufnamen (`_RUFNAME`) werden ebenso ergänzt.
- Steht bei früher importierten Personen noch ein Sternchen für den Rufnamen bei den Vornamen (`John Paul*`), wird es entfernt und der Name als **Rufname** eingetragen, sofern Sie die Person nicht geändert haben.
- Von Ihnen gelöschte Datensätze bleiben gelöscht, solange die Datei sie nicht geändert hat.

## Wann fragt Famtrace nach?

Es erscheinen nur Angaben, die Sie entscheiden müssen. Das ist vor allem in diesen Fällen so:

- Sie und die Datei haben dieselbe Angabe unterschiedlich geändert.
- Die Datei hat ein Ereignis entfernt, das Sie geändert haben.
- Die Datei hat etwas geändert, das Sie gelöscht haben, oder sie verweist auf einen gelöschten Datensatz.
- Bei einem Datensatz fehlt ein Ereignis und ein anderes ist neu. Vielleicht wurde nur eines stark geändert.
- Die Angabe stammt von einer Dublette, die Sie zusammengeführt haben.

## Abweichungen entscheiden

Sie sehen einen Eintrag nach dem anderen, zum Beispiel eine Person. Famtrace fragt: **Welche Angabe soll gelten?**

1. Wählen Sie die Angabe aus Ihrem Projekt oder die Angabe aus der Datei. Manchmal gibt es auch **Beide behalten**. Meist ist die Angabe aus Ihrem Projekt schon ausgewählt.
2. Klicken Sie auf **Übernehmen und weiter**.
3. Klicken Sie beim letzten Eintrag auf **Jetzt importieren**.

Mit **Überall mein Projekt behalten** beantworten Sie alle offenen Fragen auf einmal. **Überall die Datei übernehmen** finden Sie unter **Weitere Möglichkeiten**. Manche Fälle müssen Sie trotzdem einzeln ansehen.

Bleibt bei einem Datensatz etwas offen, wird dieser Datensatz gar nicht geändert. Famtrace hält ihn auch zurück, wenn dabei zum Beispiel Medien oder Beziehungen verloren gingen. Beim nächsten Abgleich erscheint er wieder.

Unter **Hinweise und Vorschau** finden Sie Zahlen zum Abgleich und das Protokoll.

Wird eine Ortsnotiz oder GOV-Kennung der Datei nicht übernommen, nennt das Protokoll den Ort, aber nicht den Wert. Das geschieht, wenn der Ort schon eine andere Angabe hat oder Sie ihn inzwischen umbenannt haben.

:::caution[Datei neu nummeriert]
Meldet Famtrace, die Datei scheine neu nummeriert zu sein, prüfen Sie zuerst, ob es wirklich die richtige Datei ist.
:::

## Was passiert mit Personen, die in der Datei fehlen?

Famtrace löscht sie nicht. Fehlt ein ganzer Datensatz in der Datei, sehen Sie den Hinweis **In der Datei entfernt**. Wollen Sie ihn nicht mehr haben, löschen Sie ihn selbst.

## Bilder und Dokumente beim erneuten Import

- Famtrace sucht die Dateien im Ordner der `.ged`-Datei und darunter.
- Neue Verknüpfungen aus der Datei werden ergänzt.
- Eine Verknüpfung, die Sie gelöscht haben, kommt nicht zurück, wenn sie schon beim letzten Import in der Datei stand.
- Ein Porträt aus der Datei wird bei einer vorhandenen Person nur gesetzt, wenn sie noch keines hat.

Nicht gefundene Dateien suchen Sie später in der Medienliste über **Medienordner festlegen…**, siehe [Medien](/famtrace/handbuch/quellen/medien/).

## Import zurücknehmen

Zurücknehmen können Sie den letzten Import. Das ist ein neuer Import, ein Abgleich oder das Entfernen eines früheren Imports.

1. Klicken Sie oben links auf den Projektnamen und dann auf **GEDCOM-Import**.
2. Klicken Sie unter **Letzter Import** auf **Rückgängig**.
3. Bestätigen Sie mit **Rückgängig machen**.

Es gibt nur diesen einen Schritt zurück.

:::caution[Spätere Änderungen]
Famtrace stellt den Stand von vor dem Import wieder her. Alles, was Sie seitdem bearbeitet haben, ist danach nicht mehr im Projekt.
:::

Vorher sichert Famtrace den aktuellen Stand, ohne Mediendateien. Nach dem Zurücknehmen führt **Zur Sicherung** in der Meldung dorthin. Dort steht er als **Vor dem Zurücknehmen** und lässt sich [wiederherstellen](/famtrace/handbuch/einstellungen/sicherung/). Gelingt das Sichern nicht, etwa weil der Ordner nicht erreichbar ist, wird nichts zurückgenommen. Wählen Sie dann auf der Seite **Sicherung** einen anderen Ordner.

## Frühere Importe entfernen

Unter **Frühere Importe** steht jede importierte Datei mit Datum und Anzahl der Datensätze. Eine Datei und ihre späteren Aktualisierungen bilden einen Eintrag.

1. Klicken Sie beim Eintrag auf **Entfernen**.
2. Lesen Sie die Rückfrage und bestätigen Sie mit **Entfernen**.

Gelöscht werden die Personen, Familien und Quellen, die dieser Import neu angelegt hat, auch wenn Sie diese seitdem bearbeitet haben. Datensätze bleiben erhalten, wenn sie schon vorher im Projekt waren oder auch zu einem anderen Import gehören. Auch Orte und Registereinträge bleiben. Das Entfernen können Sie unter **Letzter Import** zurücknehmen.
