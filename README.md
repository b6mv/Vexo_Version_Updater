# VEXO App – Updates

Dieses Repository verteilt die Versionen der **VEXO App** (Windows). Es enthält keinen
Quellcode, nur die Releases.

## Installieren

Unter [Releases](https://github.com/b6mv/Vexo_Version_Updater/releases/latest) die Datei
`VEXO-App-Setup-<version>.exe` herunterladen und ausführen. Danach aktualisiert sich die App
selbst: Sie meldet „Update verfügbar“ und installiert neue Versionen auf Knopfdruck.

## Wie Updates funktionieren

Jedes Release enthält zwei Dateien:

| Datei | Inhalt |
| --- | --- |
| `VEXO-App-Setup-<version>.exe` | Installer |
| `update.json` | Version, Änderungen, SHA-256 des Installers und eine ECDSA-P-256-Signatur |

Die App fragt nur `releases/latest/download/update.json` ab und sendet dabei keine Daten über
den PC. Ein Update wird nur installiert, wenn

1. die Signatur zum Schlüssel passt, der in der App eingebaut ist,
2. die SHA-256-Prüfsumme des heruntergeladenen Installers stimmt und
3. die Version neuer ist als die installierte.

Ein ausgetauschter Installer oder eine geänderte `update.json` wird deshalb abgelehnt.

## Hinweis

Die Dateien sind nicht mit einem Code-Signatur-Zertifikat signiert. Windows SmartScreen warnt
beim ersten Start („Weitere Informationen“ → „Trotzdem ausführen“).
