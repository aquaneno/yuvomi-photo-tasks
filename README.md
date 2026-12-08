# Foto-Aufgaben für Yuvomi

Foto-Aufgaben ist ein eigenständiges Yuvomi-Modul zum schnellen Erfassen und Zuweisen von Aufgaben aus Handyfotos, etwa für Hausaufgaben, Notizzettel oder Checklisten.

- **Foto und eigener Text ohne OCR:** Foto aufnehmen, Aufgabentext eingeben, Person auswählen und die Aufgabe direkt erstellen. Das Originalfoto wird automatisch als Anhang gespeichert.
- **Texterkennung (OCR):** Gedruckten deutschen und englischen Text lokal im Browser erkennen, korrigieren und als einzelne Aufgabe oder als Liste mit einer Aufgabe je Zeile übernehmen.
- **Aufgaben bearbeiten:** Titel, Beschreibung, Fälligkeit, Zuständigkeit und Sichtbarkeit vor dem Speichern der OCR-Vorschläge anpassen. Originalfotos lassen sich pro Aufgabe optional anhängen.

Die Verarbeitung der Bilder für die Texterkennung erfolgt direkt auf dem Endgerät. Ein zusätzlicher OCR-Container oder externer Dienst ist nicht erforderlich.

## Installation und Update

Foto-Aufgaben **1.3.1** wurde mit **Yuvomi 2.99.0** geprüft.

1. Als Admin in Yuvomi **Einstellungen → Module → Eigenes Modul hinzufügen** öffnen.
2. Das Installations-ZIP auswählen oder den [Modulordner auf GitHub](https://github.com/aquaneno/yuvomi-photo-tasks/tree/main/foto-aufgaben) angeben. Bei einem Update die Ersetzung von **Foto-Aufgaben** bestätigen.
3. Unter **Aktive Module** das Modul **Foto-Aufgaben** einschalten. Für Mitglieder in den Haushaltsberechtigungen Schreibrechte für **Foto-Aufgaben** und **Aufgaben** vergeben.

Die Installation über die Oberfläche braucht `MODULES_ALLOW_WEB_INSTALL=true` und einen schreibbaren, persistenten Modulordner. Bei einer manuellen Installation den Ordner `foto-aufgaben/` in das Host-Verzeichnis kopieren, das in Yuvomi als `/app/modules` eingebunden ist.

Ab Version **1.1.0** kannst du nach erfolgreichem Update den alten OCR-Container stoppen und die frühere Proxy-Regel für `/api/extensions/foto-aufgaben/` entfernen. Die neue Version benötigt nur Yuvomi und einen aktuellen Browser mit Web Workers und `DecompressionStream`.

## Bedienung

Für eine Aufgabe ohne Texterkennung wähle **Foto und eigener Text (ohne OCR)** im Dropdown **Erstellungsart**. Fotografiere oder wähle ein Bild, gib den Aufgabentext ein, wähle die zuständige Person und tippe auf **Aufgabe direkt erstellen**. Das Originalfoto wird automatisch angehängt.

Für Aufgaben mit Texterkennung:

1. **Foto-Aufgaben** öffnen und **Foto aufnehmen** oder **Bild auswählen** wählen.
2. **Text erkennen** antippen. Der Browser lädt das OCR-Modul und die Sprachmodelle vom eigenen Yuvomi-Server. Das erstmalige Laden kann bei einer langsamen Verbindung etwas dauern.
3. Den Text korrigieren, eine Aufteilung wählen und **Vorschläge erstellen** antippen.
4. Die Aufgaben prüfen. Bei Bedarf pro Aufgabe **Originalfoto anhängen** aktivieren und **Aufgaben speichern** wählen.

Wenn du im Direktmodus eine Aufgabe erstellst oder bei einem OCR-Vorschlag den Anhang auswählst, speichert Yuvomi die unveränderte Originaldatei zusätzlich als verknüpftes Dokument im Systemordner **Aufgaben**. Dafür brauchst du Schreibrechte für **Dokumente**. Die Freigabe des Dokuments entspricht beim Speichern der Sichtbarkeit und Zuweisung der Aufgabe. Spätere Änderungen der Aufgabe ändern die Dokumentfreigabe nicht. Unterstützte Bildformate für Anhänge sind JPEG, PNG und WebP innerhalb des Dateilimits deiner Yuvomi-Instanz. Falls ein Reverse Proxy den Upload ablehnt, prüfe auch dessen Upload-Limit. Die Erkennungsqualität hängt von Schärfe, Beleuchtung und Schrift ab. Bei Handschrift kannst du auf dem iPhone alternativ den Text mit **Live Text** kopieren und in das Modul einfügen.

## OCR-Assets reproduzieren

Die Laufzeit und Sprachmodelle liegen als installierbare Modul-Assets unter `foto-aufgaben/vendor/`. Für einen Neubau werden Node.js und die unten aufgeführten Build-Abhängigkeiten benötigt.

```sh
npm install --no-save --package-lock=false binaryen@132.0.0 esbuild@0.28.2 tesseract.js-core@7.0.0
node scripts/build-ocr.mjs
```
