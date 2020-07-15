# Grundlegendes
Dieses Projekt ist eine Studienarbeit im Fach "Praxis Projekt" an der Hochschule Ansbach. Die Dokumentation ist so geschrieben, dass nach dem durchlesen ein möglichst einfacher Wiedereinstieg möglich ist.

Projekt-Teilnehmer: Johannes Munker (@[jomunker](https://github.com/jomunker)), Lisa Okezie (@[lisaokezie](https://github.com/lisaokezie)), Markus Schranz  (@[maadc](https://github.com/maadc))  
Verwendete Techniken: [Angular](https://angular.io/)(frontend), [Angular Material](https://material.angular.io/) (frontend Design), [node.js](https://nodejs.org/en/) (server), [socket.io](https://socket.io/) (realtime collaboration framework), [NeDB](https://github.com/louischatriot/nedb/) (datenbank)

## Fragestellungen
**Wie sieht die konkrete Aufgabenstellung aus?**   
Ein unendlich großes Whiteboard. Zentral verfügbar und von allen Mitgliedern gleichzeitig editierbar. Individuelle Gestaltung durch Module. Alle Module sind verschiebbar.

**Ziele, Zielsetzung. Wem soll das Projekt wofür dienen?**   
Ein Projektorganisations-Tool für Studenten (für Gruppenarbeiten)

**Maßgeschneiderte Lösung oder eher Plattform für verschiedene Anwendungen?**   
Keine maßgeschneiderte Lösung. Das Whiteboard wird durch unterschiedliche Module maximal anpassbar.

**Hosting? Individuell? oder SaaS (Software as a Service)?**   
Als Ergebnis soll ein Datei-Paket entstehen, welches einfach auf den privaten Server hochgeladen werden kann. Dann kann es schon losgehen!

**Mit wem könnte man das Produkt erproben/testen?**   
Studenten, bzw. jeder der aktuell ein Projekt hat.

**Kriterien für einen erfolgreichen Abschluss des Projekts?**   
Ein Tool mit dem wir diese Studienarbeit hätten durchplanen können.

## Aufbau
Das Projekt hat zwei zentrale Komponenten. Das Front-End im Ordner _/angular_ und der node.js-Server im Ordner _/server_. Im folgenden wird auf diese beiden nacheinander genauer eingegangen.

Generell ist die Art und Weise Darstellung in [/components](#components) manifestiert. Die Logik und Funktionsweise ist in einzelnen [/services](#services) ausgelagert.

## Begriffe
**Komponente / Component:** Beschreibt das [ng-component](https://angular.io/guide/displaying-data) von Angular selbst.   
**Modul:** Ein einzelnes Element das auf dem Whiteboard dargestellt wird. Arten: Text, Bild, Checkliste

## Socket.io
Eine kurze grundlegende Erklärung über die Funktionsweise von socket.io.

Es gibt zwei Arten von Nachrichten, die zwischen Client und Server ausgetauscht werden. `socket.emit()` heißt Nachricht senden und `socket.on()` wird ausgeführt, wenn eine Nachricht eintrift. Dabei ist es entweder ein Client an den Server oder der Server an alle Clients. Es gibt auch die Möglichkeit an alle außer den initiierenden Client zu senden - Stichwort: Broadcast.   
Mit jeder Nachricht lassen sich Objekte, Strings usw. mitschicken. 

Durch diesen konstanten Austausch wird der Eindruck von Änderungen in Echtzeit vermittelt. Doch eigentlich werden ständig Daten von dem ändernden Client an alle anderen verteilt.

**Beispiel:** Wenn ein Client eine Chatnachricht sendet wird diese nicht lokal gespeichert, sondern es wird im Hintergrund ein `socket.emit()` ausgeführt. Die Nachricht wird an den Server geschickt und mit `socket.on()` empfangen. Die empfangende Nachricht wird dann sofort wieder an alle mit `socket.emit()` geschickt. Auch der sendende Client bekommt die Nachricht. Die Nachricht wird dann in die Array `chatRecord` eingefügt und von Angular automatisch im Frontend angezeigt.

## Angular Material
Dieses Framework bringt nicht nur hübsche Design-Elemente und Styles mit. Wir bereichern uns an den zusätzlichen Funktionen: [Modul-Verschiebung mit Drag-Drop](https://material.angular.io/cdk/drag-drop/overview) und der [Seitennavigation](https://material.angular.io/components/sidenav/overview) in der unser Chat verborgen liegt.

# /angular/app/src

## /components
Alle offensichtlichen Abschnitte in unserem Front-End sind auf einzelne Components aufgeteilt. Vorteil ist die Übersichtlichkeit und wir können gleichzeitig an unterschiedlichen Components arbeiten ohne uns in die Quere zu kommen.

### /root
Das ist die Wurzel-Komponente hier ist der Einstieg in die Anwendung und alle anderen Components werden eingebunden. Die Grundlegende HTML-Struktur wird in dieser Komponente definiert. CSS-Styles und HTML-Tags bestimmen den Ort und das Design der spezialisierten Komponenten.

Die Komponente beinhaltet keine Funktionen. Die `root.component.html` bildet das HTML-Gerüst.

### /canvas
Diese Komponente bildet das eigentliche Whiteboard, die eigentliche "weiße Fläche" ab. Alle Module werden in einer Array  im [_canvasmodule.service.ts_](#canvasmodule) gespeichert. Dieses Array wird mit der *ngFor-Schleife ausgegeben und im frontend angezeigt.   
Die Modul-Objekte haben einen Parameter _type_. Anhand diesen kann die HTML-Struktur für jedes Modul angepasst werden. Dadurch kann jede Art von Modul in einer Array gespeichert werden.

Zusätzliche Aufgabe diese Komponente ist die Kommunikation mit dem [_canvasmodule.service.ts_](#canvasmodule). Die Funktionen des Services werden von hier aus aufgerufen. Zum Beispiel auf Knopfdruck, oder falls ein Objekt erstellt und bewegt wird.

**socket.on():** Falls von Socket ein Impuls kommt, also eine Nachricht, die an alle Clients verteilt wird, werden diese in _canvas.component.ts_ verarbeitet. Falls einer der drei Fälle (neues Modul, Modul editiert, Modul gelöscht) eintritt, wird das jeweilige Modul an den [_canvasmodule.service.ts_](#canvasmodule) zur weiteren Verarbeitung übergeben.

### /chat
In diesem Ordner befindet sich die Logik für den Chat, der sich hinter der Seitenleiste versteckt. Ähnlich wie die [canvas](#canvas)-Komponente kommuniziert diese mit dem zugehörigen Service [_chat.service.ts_](#chat-1). Falls eine Nachricht abgeschickt, oder gelöscht wird, finden Funktionsaufrufe statt. Die Nachricht wird an den [_chat.service.ts_](#chat-1) übergeben, der sich um die weitere Verarbeitung kümmert.

Die Ausgabe-Logik befindet sich aber in _chat.component.html_. Mit einer *ngFor-Schleife werde die einzelnen Nachrichten angezeigt. Neue Nachrichten werden immer unten angezeigt. Falls der Platz für die Nachrichten nicht reicht, verlängert sich die Anzeige. Per Maus-Scoll können so alle Nachrichten überblickt werden.

### /header
Dieser Komponente verarbeitet alle Inhalte der Kopfzeile. Aktuell befindet sich nur der Projektname und ein Knopf, um den Chat zu öffnen darin. Bei Knopfdruck wird die Seitenleiste ausgefahren und alle Chat-Nachrichten aus der Datenbank geladen. Der POST-Request dazu befindet sich in _/services/chat/chat.service.ts_

### /toolbar
Die Toolbar befindet sich am linken Rand. Auf Knopfdruck können dort neue Module in das Whiteboard eingefügt werden. Ein Knopfdruck führt die zugehörige Funktion in _/services/canvasmodule/chat.canvasmodule.ts_ aus.

## /interfaces
[Interfaces in TypeScript](https://www.typescriptlang.org/docs/handbook/interfaces.html) definieren selbst-erstellte Typen. Mit diesen Typen können wir sichergehen, dass Module und Chatnachrichten den richtigen Objekt-Aufbau haben und somit korrekt verarbeitet werden können.

### CanvasModule
```
export interface CanvasModule {
  _id: string,
  idHTML: number, //count
  type: string, //category
  position: {
    x: number,
    y: number,
    width: number,
    height: number
  },
  content: string
}
```

### ChatMsg
```
export interface ChatMsg {
  _id: string,
  message: string
}
```

## /services
Services in Angular ist ausgelagerte Code. Aus gleichen Gründen, die auch für Komponenten sprechen, haben wir essenzielle Funktionen in Services gebündelt.

### /array-checks
Die Idee alle Module in Arrays zu speichern, um sie dann ausgeben zu können, ist fundamental. Die Idee hinter diesem Service ist eine Funktion die Überprüft, ob ein bestimmtes Modul in der Array enthalten ist. Schließlich gibt die Funktion `true or false` zurück. Bei `true` zusätzlich die Position des Objektes in der Array. 

Dieser Service kommt aber nicht mehr zum Einsatz. Wir verwenden bei unseren Modulen eine klare ID. Diese lässt sich dann sehr einfach individuell mit der Array abgleichen. 

### /canvasmodule
In der Variable `moduleArray` werden alle Module abgelegt. Diese werden dann wegen dem [Angular data-binding](https://angular.io/guide/displaying-data) sofort ausgegeben.

Es sind drei Arten von Funktionen in diesem Service verbaut:

**POST-Request:** Sobald die Applikation aufgerufen, bzw. die Webseite geladen wird, werden alle Objekte aus der Datenbank geladen und in `moduleArray` gespeichert. Mit der selbstentwickelten API-Schnittstelle werden Daten aus der Datenbank zwischen Client und Server ausgetauscht.

**socket.on():** Der eigentliche Empfang von Modul-Änderungen findet in [/components/canvas](#canvas) statt. Dort wird eine Funktion aufgerufen, die wiederum eine Funktion in diesem Service aktiviert. Je nach Art der Änderung werden Module erstellt (`moduleArrayPush`), Module aktualisiert (`moduleArrayEdit`) oder Module gelöscht (`moduleArrayDelete`).   
Bei diesen drei Funktionen wird das veränderte Modul schon als JavaScript-Objekt mitgegeben und dann mit der `moduleArray` verarbeitet.

**socket.emit():** Falls Objekte in [/toolbar](#toolbar) erstellt, in [/component/canvas](/canvas) verschoben oder verändert werden passiert in den jeweiligen Komponenten ein Funktionsaufruf. Dieser führt das jeweilige `socket.emit()` in diesem Service aus.

### /chat
In der Variable `chatRecord` werden alle Chatnachrichten als Objekte des Types `ChatMsg` abgelegt. Diese werden dann wegen dem [Angular data-binding](https://angular.io/guide/displaying-data) sofort ausgegeben.

Es sind drei Arten von Funktionen in diesem Service verbaut:

**POST-Request:** Sobald die Seitenleiste geöffnet wird, wird der Chatverlauf aus der Datenbank geladen und in `chatRecord` gespeichert. Mit der selbstentwickelten API-Schnittstelle werden Daten aus der Datenbank zwischen Client und Server ausgetauscht.

**socket.on():** Der eigentliche Empfang von Chatnachrichten findet in [/components/chat](#chat) statt. Dort wird eine Funktion aufgerufen, die wiederum eine Funktion in diesem Service aktiviert. Je nach Art der Änderung werden Nachrichten-Objekte hinzugefügt (`chatRecordPush`) oder gelöscht (`chatRecordSplice`).   

**socket.emit():** Falls Nachrichten in der Seitenleiste abgeschickt oder gelöscht werdenpassiert in [/components/chat](#chat) ein Funktionsaufruf. Dieser führt das jeweilige `socket.emit()` in diesem Service aus. Die neue Nachricht wird verteilt, oder aus der Datenbank gelöscht.

# /dist
Die Angular-Anwendung wird nach dem build-Prozess in diesem Ordner gespeichert. Die ganze frontend-Anwendung wird dann vom node.js-Server an alle Clients ausgespielt.

# /server
In diesem Ordner befinden sich alle serverbasierten Datein. Dieser Ordner ist der node.js-Server.   
socket.io benutzt [Express](https://expressjs.com/) als Framework, um schnell und einfach einen node.js-Server aufzusetzen.

Interessant an einem node-Server ist, dass JavaScript sowohl im Front- als auch im Backend verwendet wird. Deshalb bleibt die Art und Weise der Programmierung gleich. Wir können ein `console.log()` verwenden, alle socket-funktionen gleich aufbauen und auch ein POST-Request ähnlich coden.

## /index.js
### Serverstart
```
//Starte den Server und verteile eine statische Webseite, die sich im Ordner [/dist](#dist) befindet.
  app.use(express.static('../dist/'));
 
//Stehe im localhost unter dem Port 3000 zur Verfügung.
  http.listen(3000, () => {
      console.log('listening on *:3000');
  });
```

### Datenbank
Zu Beginn haben wir drei verschiedene Datenbank-Arten ausprobiert:
* [NeDB](https://github.com/louischatriot/nedb/)
* [MongoDB](https://www.mongodb.com/)
* [ShareDB](https://github.com/share/sharedb#features)   
Wir haben uns für NeDB entscheiden. Diese Datenbank ist vom Funktionsumfang und der Einfachheit ideal für uns. Auch in Hinblick auf das Hosting. NeDB erstellt für jede Datenbank eine .db-Datei die im Server-Ordner liegt.
```
//Erstelle zwei Datenbanken. Falls die Datei nicht vorhanden ist, erstelle eine.
  const db = new Database({filename: 'database.db', timestampData: true} );
  const chatdb = new Database({filename: 'chat.db', timestampData: true} );

//Mache beide Datenbanken betriebsbereit.
  db.loadDatabase();
  chatdb.loadDatabase();
```

### Serverseitiges Socket
Die serverseitigen Funktionen von Socket sind gleich aufgebaut, wie auch im Frontend.   
`io.on('connection', (socket) => { socket.on() }`

Erst wird socket initialisiert. Innerhalb der Callback-Funktion werden die Empfangskanäle konfiguriert. Für jedes clientseitige `socket.emit()` muss es ein serverseitiges `socket.on()` geben. Alle Datenbank-Manipulationen für Module und Chatnachrichten werden in diesem Code-Abschnitt bearbeitet.

Wir benutzen die `_id` der Datenbank-Objekte um jedes Modul identifizieren zu können. Die Datenbank-Funktionen (insert, delete, update) bieten einen Callback, um das verarbeitete Objekt aus der Datenbank gleich weiter verarbeiten zu können. Nach der Datenbank-Verarbeitung nutzen schicken wir die Objekte an alle Clients. Beispiel:   
```
//Ein Client hat eine Nachricht abgeschickt.
socket.on('new chat message', (obj) => {
        chatdb.insert({
            //Lege die Objekt-Struktur hier fest.            
            _id: obj._id,
            message: obj.message
        }, (err, newDoc) => {
            //callback mit dem neuen Objekt
            //Logge das neue Objekt und sende es dann mit io.emit() an alle Clients.
            console.log('new object: ' + JSON.stringify(newDoc));
            io.emit('new chat message', newDoc);
        });
    });
```

## /*.db
Aktuell haben wir zwei Datenbanken.   
`chat.db`, welche alle Chatnachrichten mit dem Typen [ChatMsg](#chatmsg) beinhaltet.
`database.db`, welche alle Module mit dem Typen [CanvasModule](#canvasmodule) beinhaltet.

## /uploads
In diesem Ordner werden alle Bild-Dateien abgelegt, die in das Whiteboard hochgeladen wurden.