# alternativeTabellenkalkulation
*Diese weicht ab von üblicher excel Funktionalität*
##Hilfe aufrufen##  

? on Click : einmalig eingeschaltet  --> click im Menu zeigt Hilfe des Menueintrags

<u>allg. Hinweise </u>
###rechter Mausklick in Fix-Zeile --> Menu     1###  
Menu 1 Einträge bearbeiten die die gesamte Tabelle betreffen
rechter Mausklick im variablen Zeilenbereich --> Menu   2  
Menu 2 Einträge bearbeiten die den markierten Bereich betreffen
Text aufrufen : in    1 
Summe bilden (Strg+A)
1. Summe eines ausgewählten Zeilen/Spaltenbereichs
Menuwahl  2  "Summe/Mittel"
Summe wird im Fenster-Fußbereich angezeigt
zusätzlich in Summenzeile (s.u.)

2. Summenzeile mit Menuwahl "Durchrechnen"    1  
Voraussetzungen :
⦁	Formelzeile  ( **"F"** in Spalte 0 )
⦁	"S" als letztes Zeichen in einer Spaltenformel der Formelzeile
⦁	"S" in Spalte 0 der gewünschten Summenzeile
beim Start wird automatisch durchgerechnet

<big>Rechenformel (für Spalte)</big>  

die Rechenformel wird in einer Spalte in der Formelzeile eingetragen und wirkt für den 
darunterliegenden Spaltenbereich bis zur nächsten Formelzeile
Formelzeile ist eine Zeile , die in Spalte 0 ein "F" enthält
Bestandteile einer Formel:
die Formel muß mit einer Spaltennummer nn beginnen!
oder Zellkoordinate A1,A2..A9,B1..B9,C1..,D1..
oder V+Spaltennummer nn
ansonsten wird Zellinhalt als Kommentar gewertet
nn = Bezug auf eine Spalte 01,02,03... und gleicher Zeile
Vnn = Bezug auf eine Spalte und vorheriger Zeile
+ , - , * , / , = 	Operatoren
D	Datumsdifferenz
Konstante : 
ein-und zweistelligen Konstanten muss ein "K" vorangestellt werden :
Kn , Knn
mehrstellige Konstanten können ohne "K" eingetragen werden :
3.4 , 4.56 , 347.1 etc.
interne Register Operationen : =Z , +Z , -Z , *Z
=Z	der aktuelle Rechenwert wird dem internen Register zugewiesen
+Z	der Registerinhalt wird zum aktuellen Rechenwert addiert
-Z	der Registerinhalt wird zum aktuellen Rechenwert subtrahiert
<Z	der aktuelle Rechenwert = Registerinhalt
Besonderheiten:
02+03=03 das Ergebnis steht in der nächsten Zeile der Spalte 3
02-02	Differenz lfd.Zeile und vorherige Zeile der Spalte 02

###Rechnen in einer Zelle###  

mehrere Zahlen sind möglich z.B. zahl1+zahl2...  

das Ergebnis geht in Rechenformel oder Summenbildung ein (s.o.) wenn Zell ein + enthält
F9 --> rechnet und stellt Ergebnis in Zelle ein

Textwindow öffnen     1  
zu jeder Tabellenvariante kann ein Text verwaltet werden
z.B. für Hinweise,Erläuterungen etc.
Klick rechte Maustaste im Text --> öffnet Menu für Textmanipulation sowie exit
Textmanipulation : bold,kursiv,italic,hightlight , Farbe
spezielle Textnummer #1 #2 ...
Texte hinter Textnummern können in der Tabellenzelle angezeigt werden analog Tooltiptext

Zeilenhöhe angleichen (Strg+H)	    2  

alle Zeilen des ausgewählten Bereichs werden an die Höhe der 1. Zeile des ausgewählten Bereichs angepasst

###Spalte verschieben (Strg+V)		    1###  
zuerst die zu verschiebende Spalte markieren (in fix-Zeile oben)
dann im Menu Spalte --> verschieben clicken
als letztes Spalte in fix-Zele clicken vor der oder hinter der die Spalte bewegt wird
abhängig Verschieberichtung nach links oder nach rechts
Achtung : ggf. Formeln (s.Formelzeile) anpassen!

###Variante anlegen###		(#V)  

Es wird ein Duplikat der akt.Variante angelegt.
Danach müssen Spalten,Titel usw. für die neue Variante geändert werden

###File --> hinzuladen###		(#VA)  

wird als Variante(n) an die bestehenden Varianten angefügt  

Die Varianten können ( Options --> weitere --> Sortierung ) umsortiert werden  

###Beispiel fuer Verwalten An- und Verkaeufe einer Aktie###  

![Beispiel fuer Verwalten An und Verkaeufe einer Aktie](Beispiel Aktien.jpg)  
###Beispiel fuer Verwalten Strom,Wasser###  

![Beispiel fuer Verwalten Strom,Wasser](Beispiel Strom Wasser.jpg.jpg)
