---
title: Prüfungen und Zuordnungen beim Import
description: Was die einzelnen Fragen beim GEDCOM-Import bedeuten und welche Antwort passt.
sidebar:
  order: 2
---

Beim [Import einer GEDCOM-Datei](/famtrace/handbuch/gedcom/import/) stellt Famtrace Fragen, wenn eine Angabe nicht eindeutig ist. Hier steht zu jeder Frage, was sie bedeutet und welche Antwort passt.

:::tip[Sie können nichts kaputt machen]
Ihre Entscheidungen wirken nur auf den Import. Ihre `.ged`-Datei bleibt unverändert. Den letzten Import können Sie [zurücknehmen](/famtrace/handbuch/gedcom/erneut-importieren/#import-zurücknehmen).
:::

## Datum nicht lesbar

**Was bedeutet das?** An der Stelle für das Datum steht etwas, das Famtrace nicht als Datum versteht. Das kann ein Tippfehler sein wie `192ß-10-12`, ein Hinweis wie `Kirchenbuch S. 14` oder ein Wort, das in ein anderes Feld gehört.

**Welche Antwort passt?**

- Der **Vorschlag**, wenn er stimmt. Darunter steht, wie Famtrace darauf kommt.
- **Anderes Datum eingeben** oder **Datum eingeben**, wenn Sie das richtige Datum kennen. Neben dem Feld sehen Sie, wie Famtrace Ihre Eingabe liest.
- **Text „…“ so stehen lassen**, wenn der Text genau so beim Datum bleiben soll. Famtrace kann das Ereignis dann nicht nach Datum einordnen.

Unter **Weitere Möglichkeiten** stehen seltenere Antworten:

- **Als Notiz übernehmen**, wenn dort ein Hinweis steht und kein Datum. Der Text bleibt erhalten, das Datum bleibt leer.
- **Datum weglassen**, wenn der Text wertlos ist. Das Ereignis kommt ohne Datum ins Projekt.
- **Als anderes Ereignis übernehmen**, wenn der Text sagt, dass es ein anderes Ereignis ist. Steht bei der Geburt als Datum zum Beispiel `Wohn`, war ein Wohnort gemeint.
- **In anderes Feld verschieben**, wenn der Text ein Ort oder eine Adresse ist.

**Wenn Sie unsicher sind**, übernehmen Sie den Vorschlag. Gibt es keinen, lassen Sie den Text so stehen. Nach dem Import können Sie das Datum bei der Person ändern.

## Verweis ins Leere

**Was bedeutet das?** Ein Eintrag der Datei verweist auf einen anderen, den es in der Datei nicht gibt. Zum Beispiel nennt eine Person eine Familie, die beim Export verloren ging.

**Welche Antwort passt?**

- **Verweis weglassen** ist fast immer richtig. Alles andere bleibt erhalten.
- **So lassen** bringt keinen Gewinn für Ihre Daten. Der Import vermerkt dann im Protokoll, dass der Verweis ins Leere zeigt.

**Wenn es viele sind**, ist die Datei vielleicht [unvollständig](/famtrace/handbuch/gedcom/import/#die-datei-ist-wahrscheinlich-unvollständig). Wiederholen Sie dann den Export in Ihrem alten Programm.

## Zeichen falsch kodiert

**Was bedeutet das?** Umlaute oder andere Sonderzeichen wurden irgendwann falsch gespeichert. Statt `Müller` steht zum Beispiel `MÃ¼ller` in der Datei.

**Welche Antwort passt?**

- Der **Vorschlag**, wenn er richtig aussieht.
- **Anderen Text eingeben**, wenn Sie es besser wissen.
- **So stehen lassen**, wenn die Zeichen so gemeint sind.

**Wenn fast alle Umlaute falsch sind**, liegt es am Zeichensatz. Gehen Sie zurück zum Schritt **Datei** und wählen Sie einen anderen, siehe [Umlaute werden falsch dargestellt](/famtrace/handbuch/gedcom/import/#umlaute-werden-falsch-dargestellt).

## Unlesbares Zeichen

**Was bedeutet das?** An einer Stelle steht ein Zeichen, das im Zeichensatz der Datei nicht vorkommt. Famtrace kann nicht erraten, welches gemeint war.

**Welche Antwort passt?**

- **Richtigen Text eingeben**, wenn Sie wissen, wie der Text heißen muss. Tippen Sie ihn vollständig ein.
- **So stehen lassen**, wenn Sie es nicht wissen. Den Text können Sie später im Projekt berichtigen.

## Geschlecht ungültig

**Was bedeutet das?** Beim Geschlecht steht ein Wert, den GEDCOM nicht kennt. Gültig sind `M`, `F`, `U` und `X`.

**Welche Antwort passt?** Wählen Sie **Männlich**, **Weiblich**, **Divers** oder **Unbekannt**. Der Name der Person hilft meist weiter.

**Wenn Sie unsicher sind**, wählen Sie **Unbekannt**. Sie können das Geschlecht später bei der Person ändern.

## Fehlende Bilder und Dokumente

**Was bedeutet das?** Die Datei enthält keine Bilder, sondern nur die Angabe, wo sie lagen. Liegen sie heute woanders, etwa auf einem neuen Rechner, findet Famtrace sie nicht.

**Was soll ich tun?**

1. Klicken Sie beim Ordner auf **Ordner wählen…** und zeigen Sie Famtrace, wo die Bilder heute liegen. Das gilt für alle Dateien dieses Ordners.
2. Fehlt danach noch eine einzelne Datei, öffnen Sie **Einzelne Dateien ansehen, zuordnen oder weglassen** und wählen Sie diese mit **Datei wählen…**.
3. Medien, die Sie nicht brauchen, lassen Sie mit **Weglassen** oder ohne Haken weg.

Adressen, die mit `https://` beginnen, liegen im Internet und nicht auf Ihrem Rechner. Dafür müssen Sie keinen Ordner wählen. Famtrace übernimmt sie als Link.

**Wenn Sie die Bilder gerade nicht haben**, gehen Sie einfach weiter. Famtrace merkt sich den alten Ort, und Sie suchen sie später in der Medienliste über **Medienordner festlegen…**, siehe [Medien](/famtrace/handbuch/quellen/medien/).

## Eigene Ereignisarten zuordnen

**Was bedeutet das?** Ihr altes Programm kennt Ereignisse, die es im GEDCOM-Standard nicht gibt, oder Sie haben selbst welche angelegt. Famtrace fragt einmal je Bezeichnung, was daraus werden soll. Die Antwort gilt für alle Einträge mit dieser Bezeichnung.

**Welche Antwort passt?**

| Antwort | Passt, wenn | Beispiel |
| --- | --- | --- |
| **Als eigenes Ereignis behalten** | es nichts Passendes in Famtrace gibt | „Auswanderungsantrag“ |
| **Ist dasselbe wie ein Ereignis in Famtrace** | es dafür schon eine Ereignisart gibt | „Wohnung“ wird zu **Wohnort** |
| **Nennt eine andere Person** | der Eintrag eine zweite Person nennt | „Pate“, „Trauzeuge“ |
| **Ist die Adresse zu einem anderen Ereignis** | nur Straße und Hausnummer darin stehen | „Adresse“ gehört zum Wohnort |
| **Ist eine zweite Angabe zu einem Ereignis** | sie von der ersten Angabe abweicht | „Alt. Geburt“ neben der Geburt |

Die letzten beiden Antworten stehen unter **Weitere Möglichkeiten**.

**Wenn Sie unsicher sind**, behalten Sie es als eigenes Ereignis. Dabei geht nichts verloren, und Sie können die Einträge später unter [Bereinigen](/famtrace/handbuch/datenqualitaet/bereinigen/) umstellen.

## Person vielleicht schon vorhanden

**Was bedeutet das?** Eine Person aus der Datei ähnelt jemandem in Ihrem Projekt. Famtrace zeigt alle Angaben beider nebeneinander, mit Quellen und Fundstelle, und möchte wissen, ob es dieselbe ist. **gleich** und **verschieden** stehen dort, wo beide Seiten etwas zu einer Angabe sagen. Quellen aus Ihrem Projekt können Sie anklicken, die Quellen der Datei erst nach dem Import.

**Woran erkenne ich das?** Vergleichen Sie Geburt, Tod und Eltern und sehen Sie sich die Quellen an. **Warum Famtrace diese Person vorschlägt** nennt, was dafür und was dagegen spricht.

**Welche Antwort passt?**

- **Ja, dieselbe Person:** Neue Angaben aus der Datei kommen dazu. Was sich widerspricht, entscheiden Sie direkt nach dem Import.
- **Nein, als neue Person anlegen:** Das gilt auch bei Vater und Sohn mit gleichem Namen.

Ist jemand anderes aus Ihrem Projekt gemeint, sehen Sie unter **Weitere Möglichkeiten** nach.

**Wenn Sie unsicher sind**, legen Sie die Person neu an. Zwei Einträge lassen sich später leicht [zusammenführen](/famtrace/handbuch/datenqualitaet/dubletten/), zwei vermischte Personen dagegen nur mühsam trennen.

## Quelle vielleicht schon vorhanden

**Was bedeutet das?** Ihr Projekt hat eine Quelle mit gleichem oder ähnlichem Titel.

**Welche Antwort passt?** Ist dasselbe Buch oder Register gemeint, wählen Sie **Ja, dieselbe Quelle**. Sonst wählen Sie **Nein, als neue Quelle anlegen**. Doppelte Quellen können Sie später [zusammenführen](/famtrace/handbuch/quellen/quellen-und-zitate/#doppelte-quellen-zusammenführen).

## Abweichende Angaben vergleichen

**Was bedeutet das?** Person, Familie oder Quelle gibt es in der Datei und in Ihrem Projekt, aber einzelne Angaben unterscheiden sich. Übereinstimmende Angaben sind zunächst eingeklappt, ebenso das, was unter **Wird automatisch übernommen** steht: Angaben, die Famtrace ohne Frage aus der Datei übernimmt, hinzufügt oder entfernt.

**Welche Antwort passt?** Unter jeder Angabe steht, woher sie kommt.

- **So steht es in Ihrem Projekt** behält Ihre Angabe.
- **So steht es in der Datei** übernimmt die Angabe aus der Datei.
- **Beide behalten** lässt beide nebeneinander stehen, zum Beispiel zwei Geburtsangaben aus verschiedenen Quellen.

**Wenn Sie unsicher sind**, lassen Sie die Angabe aus Ihrem Projekt stehen. Ihr Projekt bleibt dann, wie es ist. Mit **Später entscheiden** verschieben Sie den Vergleich nach einem neuen Import.
