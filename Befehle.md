<table>
  <tr>
    <th>Befehl</th><th>Beschreibung</th>
  </tr>
  <tr>
    <td>/brew Info</td><td>Informationen über die eigene Trunkenheit</td>
  </tr>
  <tr>
    <td>/brew Info [Spieler]</td><td>Informationen über Trunkenheit von [Spieler]</td>
  </tr>
  <tr>
    <td>/brew [Spieler] [Trunkenheit] [Qualität]</td><td>Setzen der Spielerwerte. Trunkenheit in %, Qualität von 1-10.</td>
  </tr>
  <tr>
    <td>/brew UnLabel</td><td>Versteckt die genauen Zahlen in der Beschriftung des Trankes in der Hand unwiederbringlich</td>
  </tr>
  <tr>
    <td>/brew Copy [Anzahl]</td><td>Kopiert den Trank in der Hand und alle zugehörigen Daten<br> Optional kann die Anzahl angegeben werden</td>
  </tr>
  <tr>
    <td>/brew Delete</td><td>Entfernt den Trank in der Hand und löscht zugehörige Daten</td>
  </tr>
  <tr>
    <td>/brew Create [Name] [Qualität]</td><td>Erstellt einen Trank, optional mit der gewählten Qualität<br>Diese erstellten Tränke standardmäßig unveränderlich (Static)</td>
  </tr>
  <tr>
    <td>/brew Static</td><td>Macht den Trank in der Hand unveränderlich, dieser kann nicht weiter gereift oder destilliert werden. Befehl erneut macht ihn wieder Rückgängig</td>
  </tr>
  <tr>
    <td>/brew Persist</td><td>Macht die Trankdaten des Trankes in der Hand persistent -> Wie normale Items kopierbar und benutzbar, auch mit anderen Plugins. Befehl erneut macht ihn wieder Rückgängig<br>Bessere Beschreibung ganz unten auf dieser Seite!</td>
  </tr>
  <tr>
    <td>/brew Wakeup Add</td><td>Setzen eines neuen Aufwachpunktes an die eigene Position</td>
  </tr>
  <tr>
    <td>/brew Wakeup List [Seite]</td><td>Auflisten aller Aufwachpunkte auf [Seite]</td>
  </tr>
  <tr>
    <td>/brew Wakeup List [Seite] [Welt]</td><td>Auflisten aller Aufwachpunkte auf [Seite] einer bestimmten [Welt]</td>
  </tr>
  <tr>
    <td>/brew Wakeup Check</td><td>Teleportiert nacheinander zu allen Aufwachpunkten, um sie zu überprüfen</td>
  </tr>
  <tr>
    <td>/brew Wakeup Check [id]</td><td>Teleportiert zum Aufwachpunkt mit der [id], um ihn zu überprüfen</td>
  </tr>
  <tr>
    <td>/brew Wakeup Remove [id]</td><td>Entfernt den Aufwachpunkt mit der [id]</td>
  </tr>
  <tr>
    <td>/brew Configname</td><td>Halte ein Item in der Hand um dessen Material herauszufinden. Dieses Material kann dann für ein Rezept benutzt werden</td>
  </tr>
  <tr>
    <td>/brew Reload</td><td>Neuladen der Config mitsamt Rezepten</td>
  </tr>
</table>

**Wenn WoldEdit installiert ist und es einen Konflikt mit dem /br Befehl gibt, kann auch /brew oder /brewery genutzt werden!**

### Persistente Trankdaten:

Ein Trank mit persistenten Trankdaten (/brew persist) kann wie jedes normale Items kopiert, in Shops verkauft, gelöscht und mit anderen Plugins benutzt werden, seine Trankdaten werden aber nie gelöscht.

**Erklärung:**
Jeder Trank hat eine eigene ID. Das Plugin hat zu jeder ID einen Datenbankeintrag in der alle wichtigen Herstellungsdaten wie Qualität, Zutaten, Reifedauer, usw. gespeichert sind.  
Trinkt oder Zerstört man einen Trank werden natürlich auch die Daten für diese ID wieder gelöscht.  
Kopiert man aber einen Trank oder dupliziert ihn mit einen Shop Plugin, etc, so haben alle diese Kopien die **selbe ID** (Außer Kopien mit /brew copy, diese bekommen eine eigene).  
Wird nun _eine_ von diesen Kopien getrunken oder zerstört, so werden die Daten mit der ID gelöscht und **alle Kopien** mit der selben ID dadurch nutzlos, da dem Plugin beim Trinken nun weder Qualität oder Alkoholgehalt bekannt sind.

Durch den Befehl /brew persist wird die ID des Trankes nun als permanent markiert und die Daten werden nie gelöscht. So können auch mehrere Tränke mit der selben ID getrunken oder zerstört werden, ohne die Daten zu löschen.

Persistente Tränke können (wie unveränderliche/static Tränke) nicht weiter gereift oder destilliert werden.

/brew copy - Kopien bekommen eine _eigene_ ID, die _nicht_ persistent ist: Die Entstehenden Kopien sind also standardmäßig nicht Persistent, auch wenn der kopierte Trank es war.