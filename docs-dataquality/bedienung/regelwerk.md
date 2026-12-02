---
title: Regelwerk
sidebar_position: 3
---

# Regelwerk

Der **Regel-Editor** erlaubt das Anlegen, Bearbeiten und Löschen von Regeln. Eine Regel
besteht aus:

- **Objekttyp** (z. B. Server, Switch).
- **Kategorie** (z. B. „Modell" oder eine Custom-Kategorie).
- **Attribut** (das konkrete Feld in der Kategorie).
- **Regeltyp** — die zentrale Logik:

| Regeltyp | Bedeutung |
|---|---|
| **Muss ausgefüllt sein** | Das Feld **muss** einen Wert enthalten. |
| **Darf nicht ausgefüllt sein** | Das Feld muss **leer** bleiben. |
| **Bestimmter Wert** | Ein Auswahlfeld muss einen bestimmten Wert haben. |
| **Mindestanzahl Einträge** | Eine mehrwertige Kategorie muss mindestens **N Einträge** enthalten. |
| **Mindestens ein Eintrag gefüllt** | Eine mehrwertige Kategorie: mindestens ein Eintrag hat das Feld gefüllt. |
| **Mindestens ein Eintrag mit Wert** | Eine mehrwertige Kategorie: mindestens ein Eintrag hat das Feld auf einem bestimmten Wert. |
| **Kein Eintrag gefüllt** | Eine mehrwertige Kategorie: **kein** Eintrag hat das Feld gefüllt. |

Über das Speichern-Symbol werden alle Regeln des Objekttyps gemeinsam gespeichert.
Danach kann direkt eine erneute Auswertung angestoßen werden.

## Mehrere Regeln für dasselbe Attribut

Bei **mehrwertigen** Kategorien — der Kontaktzuweisung etwa — dürfen mehrere Regeln
auf demselben Attribut liegen. Typischer Fall: Ein Server soll sowohl einen Kontakt
mit der Rolle **Benutzer** als auch einen mit der Rolle **Administrator** haben. Legen
Sie dafür einfach zwei Regeln vom Typ *Mindestens ein Eintrag mit Wert* an. Beide
zählen als eigene Prüfung, und beide sind erfüllbar, weil zwei verschiedene Einträge
sie abdecken.

Bei **einwertigen** Attributen bleibt es bei einer Regel: Dort gibt es nur einen Wert,
eine zweite Regel wäre entweder überflüssig oder nie erfüllbar. Der Editor bietet ein
bereits belegtes Attribut deshalb nur bei mehrwertigen Kategorien erneut an.

## Widersprüche

Beim Speichern prüft Data Quality, ob sich Regeln widersprechen.

**Abgelehnt** werden Kombinationen, die kein Objekt je erfüllen kann — etwa „muss
gepflegt sein" zusammen mit „darf nicht gepflegt sein" auf demselben Feld. Solche
Paare sind nicht bloß unschön: Das Objekt bliebe dauerhaft unter 100 % und würde nie
als konform gelten. Das Regelwerk wird in diesem Fall **nicht gespeichert**; die
betroffenen Regeln werden einzeln benannt.

**Als Hinweis gemeldet** werden überflüssige Kombinationen, bei denen eine Regel die
andere bereits einschließt — etwa ein geforderter Wert neben „muss gepflegt sein".
Gespeichert wird trotzdem.

Beide Meldungen nennen in Klammern die Objekttypen, bei denen der Befund liegt, zum
Beispiel „Kontaktzuweisung › Rolle (Client, Server)“.

Überflüssige Regeln sehen Sie schon vor dem Speichern: Die Regel trägt im Editor das
Kennzeichen **„überflüssig“**, und im Kopf des Objekttyps steht ihre Anzahl. Entfernen
Sie die gekennzeichnete Regel über das Kreuz am Zeilenende.

## Eigene Sprachkonstanten

Benennen Sie Kategorien oder Felder über eigene Sprachkonstanten, zeigt Data Quality
den übersetzten Text — unabhängig davon, wie die Konstante heißt.

:::note Beide Sprachdateien anlegen
Die Konstanten müssen in `src/lang/de_custom.inc.php` **und**
`src/lang/en_custom.inc.php` stehen. Gibt es nur die deutsche Datei, zeigt die
englische Oberfläche die rohe Konstante. Das ist Verhalten von i-doit selbst und gilt
für die gesamte Oberfläche, nicht nur für Data Quality.
:::


## Regelwerk aus einem Objekt lernen

Wer Data Quality in einer bereits gepflegten Umgebung einführt, muss das Regelwerk
nicht Feld für Feld von Hand aufbauen. Über **„Aus Objekt lernen"** wählen Sie ein
Objekt aus, das exemplarisch gut gepflegt ist — etwa einen Server, bei dem alles
hinterlegt ist, was Sie sich für alle Server wünschen. Data Quality prüft, welche
Felder dort gefüllt sind, und schlägt daraus passende Regeln vor.

**So gehen Sie vor:**

1. Im Regelwerk auf **„Aus Objekt lernen"** klicken.
2. Objekt suchen — über den Namen oder direkt über die Objekt-ID mit vorangestellter
   Raute, z. B. `#1373`. (Beziehungsobjekte werden ausgeblendet, da sie sich nicht als
   Vorlage eignen.)
3. Vorschläge prüfen. Sie sind in drei Abschnitte gegliedert:

| Abschnitt | Bedeutung |
|---|---|
| **Noch nicht im Regelwerk** | Am Objekt gepflegte Felder, für die noch keine Regel existiert. Vorausgewählt. |
| **Bereits im Regelwerk** | Regeln, die es schon gibt und die das Objekt erfüllt. Bleiben erhalten. |
| **Im Regelwerk, aber von diesem Objekt nicht erfüllt** | Bestehende Regeln, die selbst dieses gut gepflegte Objekt nicht erfüllt — ein guter Anlass zu prüfen, ob die Regel wirklich gewollt ist. |

4. Auswahl anpassen. Das Häkchen bedeutet durchgängig: **„soll am Ende im Regelwerk
   stehen"**. Felder, die etwa nur einmalig per Import befüllt wurden und künftig nicht
   gepflegt werden sollen, haken Sie einfach ab. Bei einer **bestehenden** Regel
   bedeutet das Abhaken, dass sie **entfernt** wird — die Zeile wird dann rot und
   durchgestrichen dargestellt.
5. **Übernehmen** klicken. Die Änderungen landen zunächst nur im Editor.
6. Erst **Speichern** schreibt das Regelwerk fest. So können Sie alles vorher in Ruhe
   prüfen und korrigieren.

**Gut zu wissen:**

- Existiert für den Objekttyp noch kein Regelwerk, wird es angelegt. Gibt es bereits
  eines, werden nur die fehlenden Felder ergänzt — es entstehen keine Dubletten.
- Bei **mehrwertigen Kategorien** (z. B. Kontaktzuweisung) wird „mindestens ein
  Eintrag" vorgeschlagen. Regeln für einzelne Felder innerhalb solcher Kategorien
  werden zusätzlich angeboten, sind aber nicht vorausgewählt, da die Kategorie-Regel
  den Normalfall bereits abdeckt.
- Bei **Auswahlfeldern** können Sie wählen, ob das Feld nur gefüllt sein muss oder ob
  genau der Wert des Referenzobjekts gefordert wird (z. B. eine bestimmte Rolle).
- Felder, die auf **„Keine Angabe"** stehen, gelten bewusst als *nicht* gepflegt und
  werden nicht vorgeschlagen.
- Ist eine Kategorie dem Objekttyp gar nicht zugewiesen, wird eine darauf bestehende
  Regel entsprechend markiert. Solche Regeln können nie erfüllt werden und lassen sich
  hier direkt entfernen.

## Regelwerk aus dem Bestand vorschlagen

Über **„Aus Bestand vorschlagen“** misst Data Quality je Objekttyp, bei wie vielen
Objekten jedes Feld gefüllt ist, und schlägt daraus Regeln vor. Das passt, wenn niemand
genau weiß, welche Felder in der Umgebung tatsächlich gepflegt werden, zum Beispiel bei
der Ersteinrichtung.

| Weg | Passt, wenn |
|---|---|
| **Aus Objekt lernen** | Sie ein Objekt kennen, das vorbildlich gepflegt ist. |
| **Aus Bestand vorschlagen** | Sie erst sehen möchten, was im Bestand üblich ist. |

Die Messung liest nur. Am Regelwerk ändert sich erst etwas, wenn Sie die Vorschläge
übernehmen und anschließend speichern.

### Schritt 1: Objekttypen wählen

1. Im Regelwerk auf **„Aus Bestand vorschlagen“** klicken.
2. Die Liste zeigt alle Objekttypen mit ihrer Objektzahl, die größten zuerst. Gibt es
   für einen Objekttyp schon Regeln, steht ihre Anzahl daneben.
3. Vorausgewählt sind alle Objekttypen mit mindestens **10 Objekten**. Wählen Sie ab,
   was Sie nicht betrachten möchten. Mit **„Alle abwählen“** und **„Alle auswählen“**
   über der Liste geht das in einem Schritt.
4. **„Vorschläge ermitteln“** klicken. Die Objekttypen werden nacheinander gemessen, der
   Fortschritt steht unten links.

Objekttypen mit weniger als 10 Objekten tragen den Hinweis **„zu wenig Daten“** und
lassen sich nicht auswählen: Bei so wenigen Objekten sagt ein Füllgrad nichts aus.
Nutzen Sie dort [„Aus Objekt lernen“](#regelwerk-aus-einem-objekt-lernen).
Beziehungsobjekte erscheinen nicht in der Liste.

### Schritt 2: Vorschläge prüfen

Je Objekttyp sehen Sie die Felder nach Füllgrad gegliedert. Hinter jedem Feld stehen
der Füllgrad in Prozent und die Zahl der Objekte, zum Beispiel „66,7 % (56 / 84)“.

| Abschnitt | Füllgrad | Vorausgewählt |
|---|---|---|
| **Meist gepflegt** | 80 % bis unter 100 % | ja, höchstens 10 je Objekttyp |
| **Immer gefüllt** | 100 % | nein, Abschnitt ist eingeklappt |
| **Teilweise gepflegt** | 30 % bis unter 80 % | nein |
| **Von Vorlagen empfohlen, aber kaum gepflegt** | unter 30 % | nein |
| **Selten gepflegt** | unter 30 % | nein, Abschnitt ist eingeklappt |

Eingeklappte Abschnitte öffnen Sie mit **„anzeigen“**. Der Name des Objekttyps bleibt
beim Scrollen oben stehen, zusammen mit der Zahl der gewählten Regeln und den Verweisen
**„Alle auswählen“** und **„Alle abwählen“** für diesen Objekttyp. „Alle auswählen“ wählt
nur, was gerade sichtbar ist, also keine eingeklappten Abschnitte.

Felder, die bei keinem Objekt gefüllt sind, werden nicht vorgeschlagen. Ihre Anzahl
steht unter der Liste. Welche Kategorien ganz ungenutzt sind, zeigt die
[Kategorie-Nutzung](./analysen.md).

Das Häkchen bedeutet: Für dieses Feld soll eine Regel entstehen. Hinweise an einer
Zeile:

- **„bereits im Regelwerk“**: Die Regel gibt es schon. Die Zeile ist fest angehakt und
  wird nicht doppelt angelegt.
- **„Genauso gepflegt: …“**: Diese Felder sind bei genau denselben Objekten gefüllt wie
  das vorgeschlagene, etwa der Garantiezeitraum und seine Einheit. Vorgeschlagen wird
  nur eines davon, damit dieselbe Lücke nicht mehrfach zählt.
- **„Vorlage: …“**: Eine mitgelieferte Vorlage verlangt dieses Feld für den
  Objekttyp. Die Vorlagen finden Sie im Regelwerk unter „Template importieren“.

**Warum „Immer gefüllt“ eingeklappt ist:** Eine Regel auf einem Feld, das bei allen
Objekten gefüllt ist, schlägt heute nie an. Sie hebt nur den Erfüllungsgrad. Sinnvoll
ist sie, wenn Sie künftige Lücken bemerken möchten.

**Warum es den Abschnitt zu den Vorlagen gibt:** Ein niedriger Füllgrad heißt nicht,
dass ein Feld unwichtig ist. Felder, die eine Vorlage verlangt, stehen deshalb in einem
eigenen Abschnitt, auch wenn sie kaum oder gar nicht gepflegt sind.

### Einen bestimmten Wert verlangen

Bei Auswahlfeldern genügt „ausgefüllt“ oft nicht. Für die Kontaktzuweisung wollen Sie
zum Beispiel nicht irgendeine Rolle, sondern einen Kontakt mit der Rolle
**Administrator**. Solche Felder tragen die Zeile **„Bestimmten Wert verlangen:“** mit
dem Feldnamen als Verweis.

Ein Klick darauf zeigt die Werte, die im Bestand vorkommen, mit der Zahl der Objekte,
die sie tragen, die häufigsten zuerst. Jeder angehakte Wert ergibt eine eigene Regel:

- In **mehrwertigen Kategorien** entsteht „Mindestens ein Eintrag mit Wert“. Sie
  können mehrere Werte wählen, etwa Administrator und Benutzer. Das ergibt zwei Regeln.
- In **einwertigen Kategorien** entsteht „Bestimmter Wert“. Hier ist nur ein Wert
  wählbar. Er ersetzt die Regel „ausgefüllt“ für dieses Feld.

Angeboten werden höchstens die zwölf häufigsten Werte. Regeln für seltenere Werte legen
Sie wie gewohnt im Editor an.

### Wirkung der Auswahl

Über den Vorschlägen eines Objekttyps steht, was Ihre Auswahl bewirkt, zum Beispiel:
„Auswahl: 4 neue Regeln mit zusammen 37 Lücken. Erfüllungsgrad dieses Objekttyps: heute
82,5 %, mit der Auswahl voraussichtlich 79,1 %.“ Die Zeile rechnet bei jedem Häkchen
neu.

Der Wert von heute stammt aus der letzten Auswertung. Der voraussichtliche Wert ist
eine Näherung. Den genauen Erfüllungsgrad sehen Sie nach dem Speichern und einer neuen
Auswertung.

### Wo fehlt es?

Bei Feldern, die nur bei einem Teil der Objekte gefüllt sind, öffnet **„Wo fehlt es?“**
eine Aufteilung des Füllgrads:

- **Nach CMDB-Status**
- **Nach Standort**: die acht größten Standorte einzeln, der Rest als „weitere
  Standorte“
- **Nach Alter des Objekts**: jünger als 1 Jahr, 1 bis 3 Jahre, älter als 3 Jahre,
  gerechnet ab dem Erstellungsdatum

Eine Aufteilung erscheint nur, wenn es darin mindestens zwei Gruppen gibt.

Fehlt ein Feld fast nur bei einzelnen CMDB-Status, etwa bei Geräten im Lager, schlägt
Data Quality vor, diese Status von der Auswertung auszunehmen. Der Hinweis nennt die
Status und den Füllgrad, der ohne diese Objekte bliebe. Mit **„Diese Status von der
Auswertung ausnehmen“** wird der Auswertungs-Filter des Objekttyps im Editor angepasst.

:::note Der Filter gilt für den ganzen Objekttyp
Der Auswertungs-Filter wirkt auf **alle** Regeln des Objekttyps, nicht nur auf das
eine Feld. Objekte mit den ausgenommenen Status werden nach dem Speichern gar nicht
mehr ausgewertet.
:::

Für Standort und Alter gibt es keinen Filtervorschlag. Die beiden Aufteilungen dienen
nur der Einschätzung.

### Schritt 3: Übernehmen und speichern

1. **„In den Editor übernehmen“** klicken. Die gewählten Regeln stehen jetzt im Editor,
   die betroffenen Objekttypen sind aufgeklappt.
2. Regeln prüfen und bei Bedarf anpassen.
3. **Speichern**. Erst jetzt gelten die neuen Regeln und ein angepasster
   Auswertungs-Filter.

Mit **„Zurück“** gelangen Sie zur Auswahl der Objekttypen, mit **„Abbrechen“**
schließen Sie den Dialog ohne Änderung.

**Gut zu wissen:**

- **Füllgrad ist nicht Wichtigkeit.** Importe füllen Felder oft flächendeckend, ohne
  dass jemand sie pflegt. Prüfen Sie vor allem den Abschnitt „Meist gepflegt“, bevor
  Sie übernehmen.
- Gemessen werden dieselben Objekte wie bei der Auswertung. Ein bestehender
  Auswertungs-Filter und Ausnahmen gelten also auch hier.
- Bei **mehrwertigen Kategorien** wird „mindestens ein Eintrag“ vorgeschlagen, für
  einzelne Felder darin „mindestens ein Eintrag gefüllt“.
- Felder, die i-doit selbst füllt, werden nicht vorgeschlagen, zum Beispiel das
  Änderungsdatum.
- **Ja/Nein-Felder** werden nicht vorgeschlagen, zum Beispiel „Primär“ in der
  Kontaktzuweisung oder „Aktiv“ in der Hostadresse. Sie haben immer einen Wert.
  „Ausgefüllt“ hieße dort in Wahrheit „steht auf Ja“. Wer das prüfen möchte, legt die
  Regel bewusst im Editor an.
- Kategorien, die dem Objekttyp nicht zugewiesen sind, bleiben außen vor.
- Bestehende Regeln bleiben unverändert. Der Dialog fügt nur hinzu und entfernt nichts.

## Prüfungen nach Kategorie zuordnen

Der Regel-Editor ist nach Objekttypen gegliedert. Wenn Sie ein Feld für viele
Objekttypen prüfen möchten, etwa die Rolle in der Kontaktzuweisung, geht das über die
Kategoriesicht schneller.

1. Öffnen Sie **Data Quality → Regelwerk** und klicken Sie auf
   **„Nach Kategorie zuordnen“**.
2. Wählen Sie links die **Kategorie**. Die Suche filtert die Liste. Unter jedem Namen
   steht, wie vielen Objekttypen die Kategorie zugeordnet ist und wie viele davon schon
   Regeln für sie tragen.
3. Wählen Sie rechts das **Feld**. Bei mehrwertigen Kategorien ist
   **„Mindestens ein Eintrag vorhanden“** vorbelegt.
4. Die Liste zeigt alle Objekttypen, denen die Kategorie zugeordnet ist, mit der Zahl
   ihrer Objekte. Ein Häkchen bedeutet: Für diesen Objekttyp wird das Feld geprüft.
   Vorhandene Regeln sind bereits angehakt.
5. Setzen oder entfernen Sie Häkchen. **„Alle auswählen“** und **„Alle abwählen“**
   wirken auf die gerade sichtbaren Objekttypen, also auch auf das Ergebnis der Suche.
6. **„In den Editor übernehmen“** trägt die Änderungen in den Editor ein. Der Dialog
   bleibt offen, sodass Sie gleich das nächste Feld oder die nächste Kategorie
   bearbeiten können.
7. Schließen Sie den Dialog und **speichern** Sie das Regelwerk.

Welche Regel entsteht, hängt von der Kategorie ab:

| Auswahl | Regel |
|---|---|
| Feld in einer einwertigen Kategorie | muss ausgefüllt sein |
| Feld in einer mehrwertigen Kategorie | mindestens ein Eintrag ausgefüllt |
| „Mindestens ein Eintrag vorhanden“ | mindestens 1 Eintrag |

Ein entferntes Häkchen nimmt **alle** Regeln heraus, die für diesen Objekttyp auf dem
Feld liegen, auch solche mit bestimmtem Wert. Trägt ein Objekttyp auf dem Feld eine
andere Regelart, steht das in der Zeile. Andere Regelarten legen Sie weiterhin im Editor
an.

## Analyse (Drill-Down)

Aus jeder Liste lässt sich per Klick auf einen Objekttyp die **Detail-Analyse** öffnen.
Sie zeigt:

- Alle Objekte des Typs mit individuellem Score
- Pro Objekt: welche Regeln verletzt sind
- **Inline-Schnellkorrektur**: fehlende Werte direkt in der Tabelle eintragen.
- Aktionen: einzelne Regel für ein Objekt ausnehmen oder das Objekt komplett ausnehmen.
- **Bulk-Aktionen**: Über die Mehrfachauswahl (Checkboxen pro Zeile) lassen sich mehrere
  Objekte gleichzeitig bearbeiten — z. B. als Sammel-Ausnahme markieren. Details siehe
  [Komfortfunktionen](./komfortfunktionen.md).
