Hier werden derzeitig verfügbare Funktionen des Programms aufgelistet.

### `refreshPlayerList()`
**Quelle**: Quiz.py

**Nutzen**: Aktualisiert die Liste SL mit aktuellen Werten aus der Datei playerList.txt.


### `players()`
**Quelle**: playerListProcessors.py

**Nutzen**: Fragt die Anzahl der Spieler sowie deren Namen für Spielvariante 1 ab und speichert diese mit der Funktion `savePlayerList(liste)`. Des Weiteren wird die Anzahl der Spieler zurückgegeben.


### `give_player_key()`
**Quelle**: playerListProcessors.py

**Nutzen**: Selbe Funktion wie in `players()`, jedoch für Spielvariante 2 und daher mit gewünschter Taste des Spielers und es wird kein Wert zurückgegeben.


### `savePlayerList(liste)`
**Quelle**: playerListProcessors.py, AnswerProcessors.py

**Nutzen**: Der zugewiesene Wert für `liste` wird in das JSON-Format umgewandelt und in der Datei playerList.txt gespeichert.


### `emptyPlayerList()`
**Quelle**: playerListProcessors.py

**Nutzen**: Der Text "Hier gibt es derzeit nichts. Starte den Quiz, dann schon!" wird in das JSON-Format umgewandelt und dann in der Datei playerList.txt gespeichert.


### `importPlayerList()`
**Quelle**: AnswerProcessors.py

**Nutzen**: Der Inhalt der Datei playerList.txt wird ausgelesen und dann zurückgegeben.


### `result_answers(r,L,SL)`
**Quelle**: AnswerProcessors.py

**Nutzen**: (in Arbeit)





***
### Weitere sind in Arbeit...