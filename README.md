<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Meine Tabellenkalkulation</title>
  
  <!-- Suchmaschinen-Tags -->
  <meta name="description" content="kompakte Tabellenkalkulation mit Textintegration">
  <meta name="keywords" content="VB6, autonom, encrypt, Projekt">
  <meta name="author" content="Joachim Frank">
  
</head>
<body>
  <!-- Dein Seiteninhalt -->
</body>
</html>  


# alternativeTabellenkalkulation
*Diese weicht ab von üblicher Excel Funktionalität/Oberfläche weil einfach,kompakt,schnell*  
*ohne überfrachtete Funktionen!*  

# Hilfe Tabellenbearbeitung

## Inhaltsverzeichnis  


- [Allgemeine Hinweise](#allgemeine-hinweise)
- [Summe bilden (Strg+A)](#summe-bilden-strga)
- [Rechenformel (für Spalte)](#rechenformel-für-spalte)
- [Rechnen in einer Zelle](#rechnen-in-einer-zelle)
- [Textwindow öffnen](#textwindow-öffnen-menü-1)
- [Zeilenhöhe angleichen (Strg+H)](#zeilenhöhe-angleichen-strgh-menü-2)
- [Spalte verschieben (Strg+V)](#spalte-verschieben-strgv-menü-1)
- [Variante anlegen](#variante-anlegen)
- [File hinzuladen](#file-hinzuladen)
- [Beispiele/Screens](#screenshots)
---
## Hilfe aufrufen   
**`? on Click`:** Einmalig eingeschaltet Klick im Menü zeigt Hilfe des Menüeintrags.

## Allgemeine Hinweise

- **Rechter Mausklick in Fix-Zeile â†’ Menü `1`:** Menü-1-Einträge bearbeiten die gesamte Tabelle.
- **Rechter Mausklick im variablen Zeilenbereich â†’ Menü `2`:** Menü-2-Einträge bearbeiten den markierten Bereich.
- **Text aufrufen:** In Menü `1`.

## Summe bilden (`Strg+A`)

### 1. Summe eines ausgewählten Zeilen-/Spaltenbereichs
- **Menüwahl:** Menü `2` â†’ Summe/Mittel
- Die Summe wird unten in Statuszeile angezeigt.
- Zusätzlich erscheint sie ggf. in der Summenzeile (siehe unten).

### 2. Summenzeile mit Menüwahl Durchrechnen (Menü `1`)
**Voraussetzungen:**
- Formelzeile (`F` in Spalte `0`)
- `S` als letztes Zeichen in einer Spaltenformel der Formelzeile
- `S` in Spalte `0` der gewünschten Summenzeile
- Beim Start wird automatisch durchgerechnet.

## Rechenformel (für Spalte)

Die Rechenformel wird in einer Zelle in der Formelzeile eingetragen und wirkt für den darunterliegenden Spaltenbereich bis zur nächsten Formelzeile.  
Eine **Formelzeile** ist eine Zeile, die in Spalte `0` ein `F` enthält.  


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
- Mehrstellige Konstanten können ohne `K` eingetragen werden: z. B. `3.4`, `4.56`, `347.1`

### Interne Register-Operationen
| Operation | Beschreibung |
| :--- | :--- |
| `=Z` | Der aktuelle Rechenwert wird dem internen Register zugewiesen |
| `+Z` | Der Registerinhalt wird zum aktuellen Rechenwert addiert |
| `-Z` | Der Registerinhalt wird vom aktuellen Rechenwert subtrahiert |
| `<Z` | Der aktuelle Rechenwert entspricht dem Registerinhalt |

### Besonderheiten
- **`02+03=03`:** Das Ergebnis steht in der nächsten Zeile der Spalte `03`.
- **`02-02`:** Differenz zwischen laufender Zeile und vorheriger Zeile der Spalte `02`.

## Rechnen in einer Zelle

- Voraussetzung : Zelle enthält eine Formel
- Mehrere Zahlen sind möglich, z. B. `zahl1+zahl2...` oder `zahl1+(zahl2*(zahl3-zahl4))`.
- Das Ergebnis geht ggf. in die Rechenformel oder Summenbildung ein (siehe oben), wenn die Zelle ein `+` enthält.
- **`F9`:** Rechnet die enthaltene Formel und stellt das Ergebnis in die Zelle ein.

## Textwindow öffnen (Menü `1`)

Zu jeder Tabellenvariante kann ein Text verwaltet werden (z. B. für Hinweise, Erläuterungen usw.).

- **Klick rechte Maustaste im Text:** Öffnet das Menü für Textmanipulation sowie *Exit*.
- **Textmanipulation:** Bold, Kursiv/Italic, Highlight, Farbe.
- **Spezielle Textnummern (`#1`, `#2`, ...):** Texte hinter Textnummern können in der Tabellenzelle analog zu einem Tooltiptext angezeigt werden.

## Zeilenhöhe angleichen (`Strg+H`) (Menü `2`)

Alle Zeilen des ausgewählten Bereichs werden an die Höhe der ersten Zeile des ausgewählten Bereichs angepasst.

## Spalte verschieben (`Strg+V`) (Menü `1`)

1. Zuerst die zu verschiebende Spalte markieren (in der Fix-Zeile oben).
2. Dann im Menü *Spalte â†’ verschieben* klicken.
3. Als Letztes auf die Spalte in der Fix-Zeile klicken, vor oder hinter der die Spalte bewegt werden soll (abhängig von der Verschieberichtung nach links oder nach rechts).

> **Achtung:** Gegebenenfalls Formeln (siehe Formelzeile) anpassen!

## Variante anlegen

Es wird ein Duplikat der aktuellen Variante angelegt. Danach müssen Spalten, Titel usw. für die neue Variante geändert werden.

## File hinzuladen

Wird als Variante(n) an die bestehenden Varianten angefügt. Die Varianten können über *Options â†’ weitere â†’ Sortierung* umsortiert werden.

## ScreenShots

### Beispiel fuer Verwalten An- und Verkaeufe einer Aktie  

![Beispiel fuer Verwalten An und Verkaeufe einer Aktie](Beispiel Aktien.jpg)  
### Beispiel fuer Verwalten Strom,Wasser  

![Beispiel fuer Verwalten Strom,Wasser](Beispiel Strom Wasser.jpg)  


  
### Beispiel Wohnflächen verwalten
![Beispiel fuer Verwalten Wohnfläche](Wohnraum.jpg)

### zeigt ein Teil des Optionenfensters
![Ansicht Optionen](OptionenFenster.jpg)
![Ansicht Optionen](OptionenFenster4.jpg)

---
autor: Joachim Frank  
### tags:
  - VB6
  - autonom
  - encrypt
  - "Excel-Lite"
  - 
maintainer:

  name: Joachim Frank  
  kontakt: joachim.jf.hb@gmail.com  
  
---
