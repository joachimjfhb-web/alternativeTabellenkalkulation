# alternativeTabellenkalkulation
*Diese weicht ab von üblicher excel Funktionalität*
##Hilfe aufrufen##  

? on Click : einmalig eingeschaltet  --> click im Menu zeigt Hilfe des Menueintrags

# Hilfe

## Inhaltsverzeichnis

- [Allgemeine Hinweise](#allgemeine-hinweise)
- [Summe bilden (Strg+A)](#summe-bilden-strga)
- [Rechenformel (fÃ¼r Spalte)](#rechenformel-fÃ¼r-spalte)
- [Rechnen in einer Zelle](#rechnen-in-einer-zelle)
- [Textwindow Ã¶ffnen](#textwindow-Ã¶ffnen)
- [ZeilenhÃ¶he angleichen (Strg+H)](#zeilenhÃ¶he-angleichen-strgh)
- [Spalte verschieben (Strg+V)](#spalte-verschieben-strgv)
- [Variante anlegen](#variante-anlegen)
- [File â†’ hinzuladen](#file--hinzuladen)

---

**`? on Click`:** Einmalig eingeschaltet â†’ Klick im MenÃ¼ zeigt Hilfe des MenÃ¼eintrags.

## Allgemeine Hinweise

- **Rechter Mausklick in Fix-Zeile â†’ MenÃ¼ `1`:** MenÃ¼-1-EintrÃ¤ge bearbeiten die gesamte Tabelle.
- **Rechter Mausklick im variablen Zeilenbereich â†’ MenÃ¼ `2`:** MenÃ¼-2-EintrÃ¤ge bearbeiten den markierten Bereich.
- **Text aufrufen:** In MenÃ¼ `1`.

## Summe bilden (`Strg+A`)

### 1. Summe eines ausgewÃ¤hlten Zeilen-/Spaltenbereichs
- **MenÃ¼wahl:** MenÃ¼ `2` â†’ *â€žSumme/Mittelâ€œ*
- Die Summe wird im Fenster-FuÃŸbereich angezeigt.
- ZusÃ¤tzlich erscheint sie in der Summenzeile (siehe unten).

### 2. Summenzeile mit MenÃ¼wahl â€žDurchrechnenâ€œ (MenÃ¼ `1`)
**Voraussetzungen:**
- Formelzeile (`F` in Spalte `0`)
- `S` als letztes Zeichen in einer Spaltenformel der Formelzeile
- `S` in Spalte `0` der gewÃ¼nschten Summenzeile
- Beim Start wird automatisch durchgerechnet.

## Rechenformel (fÃ¼r Spalte)

Die Rechenformel wird in einer Spalte in der Formelzeile eingetragen und wirkt fÃ¼r den darunterliegenden Spaltenbereich bis zur nÃ¤chsten Formelzeile. Eine **Formelzeile** ist eine Zeile, die in Spalte `0` ein `F` enthÃ¤lt.

### Bestandteile einer Formel
Die Formel muss beginnen mit:
- einer Spaltennummer `nn`, **oder**
- einer Zellkoordinate (`A1`, `A2`..`A9`, `B1`..`B9`, `C1`.., `D1`..), **oder**
- `V` + Spaltennummer `nn`.

*(Andernfalls wird der Zellinhalt als Kommentar gewertet.)*

- **`nn`:** Bezug auf eine Spalte (`01`, `02`, `03`...) in gleicher Zeile
- **`Vnn`:** Bezug auf eine Spalte in der vorherigen Zeile

### Operatoren
| Operator / Symbol | Bedeutung |
| :--- | :--- |
| `+` , `-` , `*` , `/` , `=` | Grundrechenarten und Zuweisung |
| `D` | Datumsdifferenz |

### Konstanten
- Ein- und zweistelligen Konstanten muss ein `K` vorangestellt werden: `Kn`, `Knn`
- Mehrstellige Konstanten kÃ¶nnen ohne `K` eingetragen werden: z. B. `3.4`, `4.56`, `347.1`

### Interne Register-Operationen
| Operation | Beschreibung |
| :--- | :--- |
| `=Z` | Der aktuelle Rechenwert wird dem internen Register zugewiesen |
| `+Z` | Der Registerinhalt wird zum aktuellen Rechenwert addiert |
| `-Z` | Der Registerinhalt wird vom aktuellen Rechenwert subtrahiert |
| `<Z` | Der aktuelle Rechenwert entspricht dem Registerinhalt |

### Besonderheiten
- **`02+03=03`:** Das Ergebnis steht in der nÃ¤chsten Zeile der Spalte `03`.
- **`02-02`:** Differenz zwischen laufender Zeile und vorheriger Zeile der Spalte `02`.

## Rechnen in einer Zelle

- Mehrere Zahlen sind mÃ¶glich, z. B. `zahl1+zahl2...` oder `zahl1+(zahl2*(zahl3-zahl4))`.
- Das Ergebnis geht in die Rechenformel oder Summenbildung ein (siehe oben), wenn die Zelle ein `+` enthÃ¤lt.
- **`F9`:** Rechnet und stellt das Ergebnis in die Zelle ein.

## Textwindow Ã¶ffnen (MenÃ¼ `1`)

Zu jeder Tabellenvariante kann ein Text verwaltet werden (z. B. fÃ¼r Hinweise, ErlÃ¤uterungen usw.).

- **Klick rechte Maustaste im Text:** Ã–ffnet das MenÃ¼ fÃ¼r Textmanipulation sowie *Exit*.
- **Textmanipulation:** Bold, Kursiv/Italic, Highlight, Farbe.
- **Spezielle Textnummern (`#1`, `#2`, ...):** Texte hinter Textnummern kÃ¶nnen in der Tabellenzelle analog zu einem Tooltiptext angezeigt werden.

## ZeilenhÃ¶he angleichen (`Strg+H`) (MenÃ¼ `2`)

Alle Zeilen des ausgewÃ¤hlten Bereichs werden an die HÃ¶he der ersten Zeile des ausgewÃ¤hlten Bereichs angepasst.

## Spalte verschieben (`Strg+V`) (MenÃ¼ `1`)

1. Zuerst die zu verschiebende Spalte markieren (in der Fix-Zeile oben).
2. Dann im MenÃ¼ *Spalte â†’ verschieben* klicken.
3. Als Letztes auf die Spalte in der Fix-Zeile klicken, vor oder hinter der die Spalte bewegt werden soll (abhÃ¤ngig von der Verschieberichtung nach links oder nach rechts).

> **Achtung:** Gegebenenfalls Formeln (siehe Formelzeile) anpassen!

## Variante anlegen (`#V`)

Es wird ein Duplikat der aktuellen Variante angelegt. Danach mÃ¼ssen Spalten, Titel usw. fÃ¼r die neue Variante geÃ¤ndert werden.

## File â†’ hinzuladen (`#VA`)

Wird als Variante(n) an die bestehenden Varianten angefÃ¼gt. Die Varianten kÃ¶nnen Ã¼ber *Options â†’ weitere â†’ Sortierung* umsortiert werden.

###Beispiel fuer Verwalten An- und Verkaeufe einer Aktie###  

![Beispiel fuer Verwalten An und Verkaeufe einer Aktie](Beispiel Aktien.jpg)  
###Beispiel fuer Verwalten Strom,Wasser###  

![Beispiel fuer Verwalten Strom,Wasser](Beispiel Strom Wasser.jpg.jpg)
