Die Config.yml enthält:

* Einstellungen
* Eigene Items
* Kessel
* Rezepte
* Wörter

# Wichtig  
**Im Ordner configs/de/ gibt es eine deutsche config. Beim ersten benutzen sollte die generierte config mit der deutschen ersetzt werden damit alle Funktionen für die Sprache richtig funktionieren.**

***


Die config kann frei editiert werden und nach Belieben angepasst werden. Die Änderungen werden nach ausführen des Commands Reload oder nach einem Serverrestart übernommen

Alle Teile der Config sind kommentiert. Die Kommentare enthalten Erklärungen und Beispiele.

Die Bereits vorhandenen Rezepte, Wörter und Einstellungen sind gleichzeitig Beispiele, um z.B. eigene Rezepte zu erstellen.
#
**Eigene Items**  
In diesem Bereich können eigene Items definiert werden um sie weiter unten zu benutzen.
Dabei können items anhand Ihres Materials, Name oder Lore erkannt werden.
Wenn matchAny: true, muss nur eins davon auf ein Item zutreffen, ansonsten müssen alle Angaben gleichzeitig zutrefffen.
#
**Kessel**  
In dem Kessel Bereich kann man Kessel-Rezepte definieren. Diese werden direkt nach dem entnehmen von Sud aus dem Kessel mit einer Flasche benutzt. Sie sind sozusagen die Grund-Tränke, noch keine fertigen Tränke.
Letztendlich kann man hier Name und Farbe je nach Zutaten angeben.
#
**Rezepte**  
Hier werden die Rezepte für die verschiedenen Tränke eingetragen. Es können bestehende Rezepte verändert, oder neue hinzugefügt werden.

Die Rezepte bestimmen alle Eigenschaften der entstehenden Tränke und des Brauvorgangs. Ob und wie lange sie reifen müssen, ihre Farbe, Effekte die beim Trinken wirken, den Alkoholgehalt, Destillier-Zeit und -Vorgänge usw. Optionen die weggelassen werden, werden nicht verwendet, oder verwenden die Standardwerte. Wenn z.B. die Anzahl der Destilliervorgänge weggelassen wird, muss der Trank nicht destilliert werden.

Werden im Nachhinein Rezepte umbenannt, bekommen vorhandene Tränke des Rezeptes den neuen Namen erst nach erneutem Reifen/Brauen.
#
**Wörter**  
Die Wörter sind eine Auflistung von Worten, Sätzen und Buchstaben, die je nach Alkoholisierung des Spielers seinen Chat beeinflussen und dort Wörter verändern. So kann z.B. jedes "a" in ein "b" geändert werden.

Auch hier können anhand der Erklärungen und Beispiele bestehende "Wörter" verändert oder hinzugefügt werden.

### Texturen der Tränke ändern
Hier ist ein Beispiel Resource Pack, dass alle Tränke mit der Custom Model Data 557 in ein Bierglas ändert  
[Resourcepack Download](https://zebradrive.de/index.php/s/hLuDo3sdFUmo6Od)