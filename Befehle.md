Argumente in **[]** sind optional

<table>
  <tr>
    <th>Befehl</th><th>Beschreibung</th>
  </tr>
  <tr>
    <td>/brew ...</td><td></td>
  </tr>
  <tr>
    <td>Reload</td><td>Neuladen der Config mitsamt Rezepten</td>
  </tr>
  <tr>
    <td>ItemName</td><td>Halte ein Item in der Hand um dessen Material herauszufinden. Dieses Material kann dann für ein Rezept benutzt werden</td>
  </tr>
  <tr>
    <td>Info</td><td>Informationen über die eigene Trunkenheit</td>
  </tr>
  <tr>
    <td>Info [Spieler]</td><td>Informationen über Trunkenheit von [Spieler]</td>
  </tr>
  <tr>
    <td>/brew (Spieler) (Trunkenheit) [Qualität]</td><td>Setzen der Spielerwerte. Trunkenheit in %, Qualität von 1-10.</td>
  </tr>
  <tr>
    <td>Create (Rezept) [Qualität] [Spieler]</td><td>Erstellt einen Trank, optional mit [Qualität] von 1-10<br>Diese erstellten Tränke standardmäßig unveränderlich (Static)<br>Wird ein Spieler angegeben, bekommt dieser den erstellten Trank</td>
  </tr>
  <tr>
    <td>Give (Rezept) [Qualität] [Spieler]</td><td>Gleich wie der Befehl Create</td>
  </tr>
  <tr>
    <td>Drink (Rezept) [Qualität] [Spieler]</td><td>Simuliert das trinken eines Trankes, wobei Trunkenheit und Effekte angewendet werden, optional mit [Qualität] von 1-10<br>Wird ein Spieler angegeben, wird dieser den Trank trinken</td>
  </tr>
  <tr>
    <td>Seal</td><td>Öffnet den Trankversiegler ohne ihn zu craften. Tränke für den Verkauf mit Shop-Plugins versiegeln</td>
  </tr>
  <tr>
    <td>UnLabel</td><td>Versteckt die genauen Zahlen in der Beschriftung des Trankes in der Hand unwiederbringlich</td>
  </tr>
  <tr>
    <td>Static</td><td>Macht den Trank in der Hand unveränderlich, dieser kann nicht weiter gereift oder destilliert werden.<br>Befehl erneut macht ihn wieder Rückgängig</td>
  </tr>
  <tr>
    <td>Wakeup Add</td><td>Setzen eines neuen Aufwachpunktes an die eigene Position</td>
  </tr>
  <tr>
    <td>Wakeup List [Seite]</td><td>Auflisten aller Aufwachpunkte auf [Seite]</td>
  </tr>
  <tr>
    <td>Wakeup List [Seite] [Welt]</td><td>Auflisten aller Aufwachpunkte auf [Seite] einer bestimmten [Welt]</td>
  </tr>
  <tr>
    <td>Wakeup Check</td><td>Teleportiert nacheinander zu allen Aufwachpunkten, um sie zu überprüfen</td>
  </tr>
  <tr>
    <td>Wakeup Check [id]</td><td>Teleportiert zum Aufwachpunkt mit der [id], um ihn zu überprüfen</td>
  </tr>
  <tr>
    <td>Wakeup Remove [id]</td><td>Entfernt den Aufwachpunkt mit der [id]</td>
  </tr>
  <tr>
    <td>Copy [Anzahl]</td><td>Kopiert den Trank in der Hand und alle zugehörigen Daten</td>
  </tr>
  <tr>
    <td>Delete</td><td>Entfernt den Trank in der Hand und löscht zugehörige Daten</td>
  </tr>
</table>

Wenn WoldEdit installiert ist und es einen Konflikt mit dem /br Befehl gibt, kann auch /brew oder /brewery genutzt werden