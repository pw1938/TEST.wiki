# Projektübergreifende Kommunikation 
Die projektübergreifende Kommunikation  
**Entwicklung <--> Integration <--> Deployment**  
erfolgt in unserem Projekt über das [TEST-Wiki](https://github.com/pw1938/TEST/wiki).  
**(Das TEST-Wiki wird moderiert)**

Leider bietet das GitHub-Wiki nicht den von anderen Wikis gewohnten Komfort. Ein zentraler Dokumenten-Server ist nicht verfügbar.  
Vor allem bietet es nur ein **rudimentäres** Markdown.  
[GITHUB  F L A V O R E D   MARKDOWN](https://enterprise.github.com/downloads/en/markdown-cheatsheet.pdf)

Wie in der Page **"Face-Devil-Grin"** gezeigt wird, kann man in den Texten MD- und HTML-Formatierungselemente mischen. Allerdings werden aktive HTML-Elemente (z.B. Input-Boxen) ignoriert.
Scripte werden ebenfalls ignoriert.

Standard-Text-Mitteilungen können direkt angegeben werden. 
Bei Bedarf können sie mit einfacher ASCII-Grafik aufgehübscht werden.
Beispiel:

      +---------+              +---------+
      |         |              |         |
      |  Text-1 |              |  Text-2 |
      +_________+              +_________+
      
      +---------+      +---------+
      |         |  /-->|         |
      |  Text-3 |_/    |  Text-4 |
      +_________+      +_________+
      
      +---------+      +---------+
      |         |<....>|         |
      |  Text-5 |.....>|  Text-6 |
      +_________+      +_________+
      
      +---------+      +---------+
      |         |<---->|         |
      |  Text-7 |----->|  Text-8 |
      +_________+      +_________+

Bilder und formatierte Mitteilungen erfordern besondere Maßnahmen.

Soll ein **Bild** (Formate: PNG, JPG, JPEG, GIF) in eine Standard-Text-Mitteilung eingebettet werden, so wird nur der entsprechende Link zu unserem zentralen Dokumenten-Server angegeben.
Beispiel:

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/70/Face-devil-grin.svg/200px-Face-devil-grin.svg.png"/>
<li><b>upload.wikimedia.org/wikipedia/commons</b>
https://upload.wikimedia.org/wikipedia/commons/thumb/7/70/Face-devil-grin.svg/200px-Face-devil-grin.svg.png
</li>

Der Browser zeigt das Bild dann direkt an.

Soll ein **formatiertes Dokument** (Format: RTF, PDF ...) bereitgestellt werden, dann wird ebenfalls nur der Link des Dokuments auf unserem Dokumenten-Server angegeben, z.B.

[Wikipedia: PDF-Download-Screen](https://de.wikipedia.org/w/index.php?title=Spezial:ElectronPdf&page=Portable+Document+Format&action=show-download-screen)

<p><p><li><b>From Wikipedia.org Portable_Document_Format</b>
https://de.wikipedia.org/w/index.php?title=Spezial:ElectronPdf&page=Portable+Document+Format&action=show-download-screen</li>

Der Browser kann das Dokument in der Regel nicht direkt anzeigen; er bietet es dann zum Download an.

***
**(Fehlerkorrekturen und Ergänzungen zu diesen Ausführungen sind jederzeit willkommen)**
***
