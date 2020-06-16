# Grundlegendes
Dieses Projekt ist eine Studienarbeit im Fach "Praxis Projekt" an der Hochschule Ansbach. Darum muss dieses Projekt ausführlich dokumentiert werden. Diese Dokumentation weicht deshalb von "üblichen" ab.

Projekt-Teilnehmer: Johannes Munker (@[jomunker](https://github.com/jomunker)), Lisa Okezie (@[lisaokezie](https://github.com/lisaokezie)), Markus Schranz  (@[maadc](https://github.com/maadc))  
Verwendete Techniken: [Angular](https://angular.io/)(frontend), [node.js](https://nodejs.org/en/) (server), [socket.io](https://socket.io/) (realtime collaboration framework), [NeDB](https://github.com/louischatriot/nedb/) (datenbank)

## Aufbau
Das Projekt hat zwei zentrale Komponenten. Das Front-End im Ordner _/angular_ und der node.js-Server im Ordner _/server_. Im folgenden wird auf diese beiden nacheinander genauer eingegangen.

Generell ist die Art und Weise Darstellung in [/components](#components) manifestiert. Die Logik und Funktionsweise ist in einzelnen [/services](#services) ausgelagert.

## Begriffe
**Komponente / Component:** Beschreibt das [ng-component](https://angular.io/guide/displaying-data) von Angular selbst.   
**Modul:** Ein einzelnes Element das auf dem Whiteboard dargestellt wird. Arten: Text, Bild, Checkliste

# /angular/app/src
## /components
Alle offensichtlichen Abschnitte in unserem Front-End sind auf einzelne Components aufgeteilt. Vorteil ist die Übersichtlichkeit und wir können gleichzeitig an unterschiedlichen Components arbeiten ohne uns in die Quere zu kommen.
### /root
Das ist die Wurzel-Komponente hier ist der Einstieg in die Anwendung und alle anderen Components werden eingebunden. Die Grundlegende HTML-Struktur wird in dieser Komponente definiert. CSS-Styles und HTML-Tags bestimmen den Ort und das Design der spezialisierten Komponenten.
### /canvas
Diese Komponente bildet das eigentliche Whiteboard, die eigentliche "weiße Fläche" ab. Alle Module werden in einer Array  im [_canvasmodule.service.ts_](#canvasmodule) gespeichert. Dieses Array wird mit der *ngFor-Schleife ausgegeben und im frontend angezeigt.   
Die Modul-Objekte haben einen Parameter _type_. Anhand diesen kann die HTML-Struktur für jedes Modul angepasst werden. Dadurch kann jede Art von Modul in einer Array gespeichert werden.

Zusätzliche Aufgabe diese Komponente ist die Kommunikation mit dem [_canvasmodule.service.ts_](#canvasmodule). Die Funktionen des Services werden von hier aus aufgerufen. Zum Beispiel auf Knopfdruck, oder falls ein Objekt erstellt und bewegt wird.

### /chat
In diesem Ordner befindet sich die Logik für den Chat, der sich hinter der Seitenleiste versteckt. Ähnlich wie die [canvas](#canvas)-Komponente kommuniziert diese mit dem zugehörigen Service [_chat.service.ts_](#chat-1). Falls eine Nachricht abgeschickt, oder gelöscht wird, finden Funktionsaufrufe statt. 

Der Chatverlauf wird im zugehörigen Service in einer Array gespeichert. Die Ausgabe-Logik befindet sich aber in _chat.component.html_. Mit einer *ngFor-Schleife werde die einzelnen Nachrichten angezeigt. Neue Nachrichten werden immer unten angezeigt. Falls der Platz für die Nachrichten nicht reicht, verlängert sich die Anzeige. Per Maus-Scoll können so alle Nachrichten überblickt werden.

### /header
Dieser Komponente verarbeitet alle Inhalte der Kopfzeile. Aktuell befindet sich nur der Projektname und ein Knopf, um den Chat zu öffnen darin. Bei Knopfdruck wird die Seitenleiste ausgefahren und alle Chat-Nachrichten aus der Datenbank geladen. Der POST-Request dazu befindet sich in _/services/chat/chat.service.ts_

### /toolbar
Die Toolbar befindet sich am linken Rand. Auf Knopfdruck können dort neue Module in das Whiteboard eingefügt werden. Ein Knopfdruck führt die zugehörige Funktion in _/services/canvasmodule/chat.canvasmodule.ts_ aus.

## /interfaces
[Interfaces in TypeScript](https://www.typescriptlang.org/docs/handbook/interfaces.html) definieren selbst-erstellte Typen. Mit diesen Typen können wir sichergehen, dass Module und Chatnachrichten den richtigen Objekt-Aufbau haben und somit korrekt verarbeitet werden können.

## /services
Services in Angular ist ausgelagerte Code. Aus gleichen Gründen, die auch für Komponenten sprechen, haben wir essenzielle Funktionen in Services gebündelt.
### /array-checks
Die Idee alle Module in Arrays zu speichern, um sie dann ausgeben zu können, ist fundamental. Die Idee hinter diesem Service ist eine Funktion die Überprüft, ob ein bestimmtes Modul in der Array enthalten ist. Schließlich gibt die Funktion `true or false` zurück. Bei `true` zusätzlich die Position des Objektes in der Array. 

Dieser Service kommt aber nicht mehr zum Einsatz. Wir verwenden bei unseren Modulen eine klare ID. Diese lässt sich dann sehr einfach individuell mit der Array abgleichen. 
### /canvasmodule
### /chat

# /server
## /index.js
## /*.db
## /uploads