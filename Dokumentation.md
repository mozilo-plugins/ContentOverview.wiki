# ContentOverview
Eine Inhaltsübersicht für moziloCMS

## Funktionalität
Das ContentOverview Plugin generiert eine Inhaltsübersicht der aktuellen Kategorie. Dabei werden versteckte Seiten und Entwürfe ausgeblendet.

#### Hinweis:
Dieses Plugin war eine spezielle Entwicklung für devmount.de und arbeitet mit dem Frontend Framework [Foundation](http://foundation.zurb.com/). Eventuell sind weitere Anpassungen notwendig, damit es fehlerfrei funktioniert.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das ContentOverview Plugin notwendig:
- moziloCMS ab Version 2.0
- Foundation Framework

## Download
[ContentOverview-master.zip](https://github.com/devmount-mozilo/ContentOverview/archive/master.zip) [~32 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte ContentOverview Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner ContentOverview in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte ContentOverview Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {ContentOverview|<mode>}

Gibt den ContentOverview zurück.

1. Parameter `<mode>`:
Folgende Modi sind möglich:
    - `tiles`: Die Links zu Inhaltsseiten werden in Kachelform angezeigt und enthalten nur den Titel der jeweiligen Inhaltsseite. Versteckte Seiten werden hier berücksichtigt!
    - `list`: Die Links zu Inhaltsseiten werden in Kachelform angezeigt und enthalten Titel und Untertitel der jeweiligen Inhaltsseite. Untertitel können in den Administratoreinstellungen gesetzt werden.
    - `links`: Die Inhaltsseiten werden als Links einfach nur untereinander gelistet. Dabei ist die aktuelle Inhaltsseite inaktiv.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich:
#### Button Label
- _Anzahl an Kacheln in einer Reihe:_:
Hier kann für alle `{ContentOverview|tiles}` die Anzahl an Kacheln in einer Reihe festgelegt werden.
- _Kategorie/Inhaltsseite Beschreibung_:
Hier werden on the fly alle aktiven Kategorien und Inhaltsseiten aufgelistet, für welche dann eine Beschreibung / Untertitel gesetzt werden kann.  
**Achtung**: Sobald eine Seite umbenannt oder entfernt wird, ist auch die Beschreibung gelöscht, sobald die Administratoreinstellungen nach dem Umbenennen gespeichert werden.

## Beispiel: Tiles

    {ContentOverview|tiles}

Ausgabe:

![contentoverview1](https://cloud.githubusercontent.com/assets/5441654/24404832/04eda5bc-13c3-11e7-8f14-c628728d85b5.gif)

## Beispiel: List

    {ContentOverview|list}

Ausgabe:

![contentoverview2](https://cloud.githubusercontent.com/assets/5441654/24404833/04ee4774-13c3-11e7-87d7-aa67269cd56e.gif)

## Beispiel: Links

    {ContentOverview|links}

Ausgabe:

![contentoverview3](https://cloud.githubusercontent.com/assets/5441654/24404834/0507ae62-13c3-11e7-976c-a9238e84def2.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
Das Plugin arbeitet mit dem Frontend Framework Foundation. 
http://foundation.zurb.com

#### Sprachen
Frontend: Deutsch
Backend: Deutsch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>