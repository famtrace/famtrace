---
title: Dubletten zusammenführen
description: So gehen Sie mögliche doppelte Personen durch und führen sie zu einer zusammen.
sidebar:
  order: 2
---

Eine Dublette ist eine Person, die zweimal in Ihrem Projekt steht. Famtrace schlägt mögliche Paare vor. Ob es wirklich dieselbe Person ist, entscheiden Sie.

## Dubletten durchgehen

1. Klicken Sie in der Seitenleiste auf **Prüfungen**.
2. Wählen Sie links **Mögliche Dublette**.
3. Klicken Sie auf **Nacheinander durchgehen**.

Sie sehen ein Paar nach dem anderen, in derselben Reihenfolge wie in der Übersicht. Dort steht anfangs das ähnlichste Paar oben. Haben Sie dort nach einem Namen oder nach der Art gefiltert, blättern Sie nur durch diese Paare. Die Prozentzahl sagt, wie sehr sich die beiden ähneln. Klicken Sie bei einem Hinweis auf **Vergleichen**, beginnen Sie bei diesem Paar.

Jedes Paar bearbeiten Sie in zwei Schritten: Zuerst entscheiden Sie, ob es dieselbe Person ist. Danach wählen Sie, welche Angaben gelten.

![Schritt 1: alle Angaben zweier ähnlicher Personen nebeneinander, mit den Quellen](../../../../assets/handbook/dubletten.png)

## Zwei selbst gewählte Personen vergleichen

Sie müssen nicht auf einen Vorschlag warten. Kreuzen Sie in der [Personenliste](/famtrace/handbuch/personen/personenliste/) genau zwei Personen an und klicken Sie auf **Zusammenführen**. Sie sehen dann nur dieses Paar. Nach dem Abschluss führt Sie **Zur Personenliste** zurück.

**Nein, zwei Personen** erscheint hier nur, wenn Famtrace das Paar auch selbst vorschlägt.

## Schritt 1: Ist das dieselbe Person?

Sie sehen alle Angaben beider Personen nebeneinander, mit den Quellen darunter. In der Mitte steht **gleich** oder **verschieden**. Ist eine Seite leer, steht dort nichts. **Keine Quelle angegeben** heißt, dass zu diesem Ereignis keine Quelle erfasst ist. Zitieren beide Personen dieselbe Quelle mit verschiedenen Fundstellen, sind die Fundstellen hervorgehoben.

- Klicken Sie auf den Titel einer Quelle, um den Beleg mit den verknüpften Bildern zu sehen. Sie bleiben dabei auf der Seite.
- **Person ansehen** öffnet die Seite der Person. Mit **Zurück** kommen Sie wieder zum selben Paar.

Dann antworten Sie:

- **Ja, dieselbe Person**: weiter zu Schritt 2. Noch wird nichts geändert.
- **Nein, zwei Personen**: Famtrace schlägt das Paar nicht mehr vor. Sie können es unter [Prüfungen](/famtrace/handbuch/datenqualitaet/pruefungen/) wiederherstellen.
- **Später entscheiden**: geht zum nächsten Paar, alles bleibt, wie es ist.

Manche Paare lassen sich nicht zusammenführen. Das gilt, wenn beide Partner in einer Familie sind oder eine Person Vorfahr der anderen ist. Warnungen, etwa bei verschiedenem Geschlecht, sollten Sie genau prüfen.

## Schritt 2: Welche Angaben sollen gelten?

Hier stehen die Unterschiede. Die linke Person bleibt erhalten, die rechte wird in sie aufgenommen und danach gelöscht. Mit **tauschen** wechseln Sie die Rollen. Dabei beginnt die Auswahl für dieses Paar von vorn.

![Schritt 2: je Zeile die Wahl Links, Rechts oder Beide und rechts das Ergebnis](../../../../assets/handbook/dubletten-auswahl.png)

In jeder Zeile wählen Sie unter **Was gilt?**. Famtrace schlägt etwas vor. Die Spalte **So steht es danach da** zeigt das Ergebnis, auch mit den Quellen.

- **Links** behält den Wert der bleibenden Person.
- **Rechts** übernimmt den Wert der anderen Person.
- **Beide** behält beides. Ein anderer Name wird mit dem ganzen Namen als weiterer Name gespeichert, eine Notiz wird angehängt, Ereignisse bleiben getrennt.

Wählen Sie bei einem Ereignis, das beide haben, **Links** oder **Rechts**, entsteht daraus ein Ereignis. Die Quellen beider bleiben daran erhalten, auch die zum verworfenen Wert. Hat nur eine Person ein Ereignis und Sie wählen die leere Seite, entfällt es samt seinen Quellen.

Identische Ereignisse mit verschiedenen Quellen werden von selbst zu einem, alle Quellen bleiben. Eltern, Partner, Kinder und die Quellen zur Person legt Famtrace selbst zusammen. Das steht unter **Wird automatisch zusammengelegt**.

In der Zeile **Angaben aus anderem Programm** stehen Felder, die Famtrace aus einer importierten Datei behalten hat, je Feld eine Zeile. Haben beide Personen solche Felder, ist **Beide** vorgewählt. Dann bleiben alle erhalten, bei demselben Feld mit verschiedenen Angaben beide Angaben. Mit **Links** oder **Rechts** behalten Sie nur die Felder dieser Person. Verwaltungsfelder erscheinen nur, wenn sie in den Einstellungen eingeblendet sind.

Nach **Zusammenführen** fragt Famtrace noch einmal nach. Die Rückfrage zeigt beide Personen mit Bild und Lebensdaten und sagt, welche bleibt. Erst mit **Zusammenführen** in dieser Rückfrage werden sie zusammengeführt, mit **Abbrechen** ändert sich nichts.

Mit **Zurück** kommen Sie zu Schritt 1, Ihre Auswahl bleibt erhalten. Sie bleibt auch erhalten, wenn Sie über **Person ansehen** eine Person öffnen und zurückkehren. Wurde eine der beiden Personen inzwischen geändert, gilt wieder die Vorauswahl.

Mit den Tasten L, R und B wählen Sie aus. Die Pfeiltasten nach oben und unten wechseln die Zeile, nach links und rechts das Paar.

## Text verschieben oder bearbeiten

Notizen, Beschreibungen und Ursachen können Sie in Schritt 2 vor dem Zusammenführen ändern.

1. Klicken Sie am Wert auf **⋯** oder mit der rechten Maustaste darauf.
2. Wählen Sie unter **Verschieben nach** ein Zielfeld, zum Beispiel die Notiz der Geburt. Oder wählen Sie **Text bearbeiten …** und danach **Übernehmen**.

Mit **zurück** machen Sie das Verschieben rückgängig, mit **zurücksetzen** die Bearbeitung.

## Zusammenführen rückgängig machen

Direkt danach erscheint ein Hinweis mit **Rückgängig**. Sie finden ihn auch auf der Seite der Person, die geblieben ist. Die gelöschte Person kommt dann wieder.

:::caution[Grenzen der Rücknahme]
- Zurücknehmen können Sie immer nur die neueste Zusammenführung von Personen. Danach ist die vorherige an der Reihe. Famtrace merkt sich die letzten drei.
- Haben Sie seitdem etwas bearbeitet, das die Zusammenführung verändert hat, geht die Rücknahme nicht mehr.

Prüfen Sie das Ergebnis deshalb gleich, bevor Sie an diesen Personen weiterarbeiten.
:::

## Weniger oder mehr Vorschläge

Öffnen Sie **Einstellungen**, dann **Prüfungen**. Bei **Wie genau soll Famtrace nach doppelten Personen suchen?** wählen Sie eine Stufe:

- **Nur sichere Treffer**: wenige Hinweise. Name und Lebensdaten müssen fast gleich sein.
- **Ausgewogen**: findet auch ähnlich klingende Namen wie Meyer und Maier oder Hans und Johann. Diese Stufe ist vorgewählt.
- **Gründlich**: mehr Hinweise, darunter auch falsche. Vergleicht auch Namen aus anderen Sprachen. Die Prüfung kann länger dauern.

Lassen Sie im Zweifel **Ausgewogen** stehen. Famtrace führt nie von selbst Personen zusammen. Nach einer Änderung wird im Hintergrund neu geprüft.

## Die Werte genau einstellen

Unter **Genau einstellen** ändern Sie die einzelnen Werte. Passen diese zu keiner Stufe, ist **Eigene Einstellung** gewählt. Wählen Sie wieder eine Stufe, ersetzt sie Ihre eigenen Werte.

Bei **Mögliche Dubletten anzeigen ab** wählen Sie einen Wert von 50 % bis 95 %. Vorgewählt ist 50 %. Ein höherer Wert zeigt weniger, aber sicherere Treffer.

## Ähnlich klingende Namen: Phonetik

Phonetische Verfahren vergleichen Namen nach ihrem Klang. Unter **Genau einstellen** wählen Sie, welche Famtrace nutzt:

- **Kölner Phonetik**: deutsche Schreibweisen wie Meyer und Maier.
- **Daitch-Mokotoff**: mittel- und osteuropäische sowie jiddische Namen.
- **Double Metaphone**: englische und gängige romanische Namen.
- **Beider-Morse**: gute Treffer über Sprachen hinweg, aber deutlich langsamer.

Mehr Verfahren finden mehr Paare, die Prüfung dauert dann länger.

## Namensvarianten

Unter **Genau einstellen** finden Sie auch die Namensvarianten. Mit **Namensvarianten berücksichtigen** erkennt Famtrace auch Kurzformen und lateinische oder weibliche Formen, etwa Hans und Johann oder Molitor und Müller. **Sprachübergreifende Namensvarianten** setzt zusätzlich Namen wie Johann, Jean und Giovanni gleich. Das ist anfangs aus, weil es auch verschiedene Personen verbinden kann.
