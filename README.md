# Einbetten der Web Component auf einer Webseite

<br>

## Inhaltsverzeichnis
0. WordPress-Plugin installieren (empfohlen für WordPress-Webseiten)
1. Dateien auf Website/Webserver hochladen (JavaScript- und CSS-Dateien)
2. Web Components auf der Webseite aktivieren
3. Benötigte IDs finden
4. Verfügbare Web Components auf Seiten einbetten
    - A. Ligaspiele anzeigen
    - B. Teamspiele nach Verein
    - C. Spiele eines einzelnen Teams anzeigen
    - D. Vereinsspiele anzeigen
    - E. Rangliste anzeigen
    - F. Mobiliar Topscorer anzeigen
<br>
<br>
<br>


## **0. WordPress-Plugin installieren (empfohlen für WordPress-Webseiten)**

Für WordPress-Webseiten steht neu das Plugin **Swissunihockey Web Components** zur Verfügung. Die JavaScript- und CSS-Dateien sind bereits im Plugin enthalten und müssen nicht mehr manuell hochgeladen oder eingebunden werden.

**Installation in WordPress**
1. Melden Sie sich im WordPress-Backend an.
2. Öffnen Sie Plugins → Neues Plugin hinzufügen.
3. Suchen Sie nach **Swissunihockey Web Components**.
4. Klicken Sie auf «Jetzt installieren» und anschliessend auf «Aktivieren».

**Plugin-Einstellungen (Standardsaison und Theme-Kompatibilität)**
1. Öffnen Sie im WordPress-Backend Einstellungen → Swissunihockey.
2. Tragen Sie unter **Standardsaison** das Startjahr der gewünschten Saison ein (z. B. 2026 für die Saison 2026/2027). Lassen Sie das Feld leer, wird die Saison automatisch bestimmt und jeweils im Juli gewechselt.
3. Aktivieren Sie unter **Theme-Kompatibilität** das Häkchen «Swissunihockey- und Shortcode-Block zusätzlich erlauben». Dadurch werden die Blöcke auch bei vielen Themes mit eingeschränkter Blockauswahl verfügbar.
4. Klicken Sie auf «Änderungen speichern».

Die Standardsaison wird automatisch verwendet, wenn im jeweiligen Block keine Saison angegeben ist. Eine abweichende Saison kann weiterhin direkt im Block eingetragen werden.

**Web Components auf einer Seite einbetten**
1. Öffnen Sie die gewünschte Seite im WordPress-Block-Editor.
2. Fügen Sie über das Plus-Zeichen (+) einen neuen Block hinzu.
3. Suchen Sie nach **Swissunihockey Web Components** und wählen Sie diesen Block aus.
4. Wählen Sie die gewünschte Web Component aus (z. B. Rangliste, Teamspiele oder Mobiliar Topscorer).
5. Tragen Sie die benötigten IDs ein (siehe Punkt 3). Das Feld Saison kann leer bleiben, wenn die Standardsaison verwendet werden soll.
6. Speichern oder veröffentlichen Sie die Seite.

Für jede weitere Web Component kann ein zusätzlicher Block eingefügt werden. Falls der Block-Editor nicht zur Verfügung steht, können die Web Components auch per Shortcode eingebunden werden.

Weitere Informationen zum Plugin und zu den Shortcodes finden Sie hier:
https://github.com/swissunihockey/SwissunihockeyWordpressPlugin

Bei Verwendung des Plugins können Sie die Punkte 1 und 2 überspringen. Für Webseiten ohne WordPress oder eine manuelle Einbindung gelten weiterhin die folgenden Schritte.

<br>
<br>

## **1.	Dateien auf Website/Webserver hochladen (JavaScript und CSS files)**

Sie haben zwei Dateien erhalten:
-	eine **CSS-Datei** (für das Design)
-	eine **JavaScript-Datei (JS)** (für die Funktionalität)

Diese beiden Dateien müssen auf Ihre Webseite hochgeladen werden. Sie finden die Dateien in diesem Projekt mit den Namen "swissunihockey-webcomponents.css" und "swissunihockey-webcomponents.js".

**Beispiel WordPress (nur bei manueller Einbindung ohne Plugin)**
1.	Melden Sie sich im WordPress-Backend an.
2.	Öffnen Sie Medien → Mediathek.
      ![img.png](img.png)
3. Ziehen Sie die beiden Dateien per Drag & Drop in die Mediathek.
4.	Öffnen Sie jede hochgeladene Datei.
5.	Kopieren Sie die jeweilige Datei-URL und speichern Sie diese ab. Sie benötigen die URLs später.
      ![img_1.png](img_1.png)

<br>
<br>

## **2.	Web Components auf der Webseite aktivieren**

Bevor Sie Spielpläne, Ranglisten oder andere Inhalte anzeigen können, müssen Sie folgenden Code einmal auf der gewünschten Seite einfügen:
```js
<link
  rel="stylesheet"
  href="URL_ZUR_CSS_DATEI">
<script
  type="module"
  src="URL_ZUR_JS_DATEI">
</script>
```
Ersetzen Sie:
- URL_ZUR_CSS_DATEI durch die kopierte URL der CSS-Datei
- URL_ZUR_JS_DATEI durch die kopierte URL der JavaScript-Datei

<br>
<br>

## **3.	Benötigte IDs finden**

Für viele Komponenten benötigen Sie Vereins-, Team- oder Liga-IDs.

Diese finden Sie hier:
https://www.swissunihockey.ch/de/administration/services/vereins-ids-finder-fuer-web-component/

Dort erhalten Sie unter anderem:
- Club-ID
- Team-ID
- League-ID
- GameClass-ID
- Gruppenname

<br>
<br>

## **4.	Verfügbare Web Components auf Seiten einbetten**

Nun kann man auf einzelnen Seiten die Web-Component-Blöcke hinzufügen. Für jedes Web Component benötigst du die IDs aus Punkt 3.

<br>
<br>

### **A. Ligaspiele anzeigen**


Zeigt die Spiele einer bestimmten Liga und Gruppe an.

**<u>Vorlage</u>**
```js
<uniho-league-games 
    team-id="TEAM_ID"
    season="Jahr in dem die Saison beginnt">
<uniho-league-games>
```
**<u>Beispiel</u>**
```js
<uniho-league-games
    team-id="429494"
    season="2025">
</uniho-league-games>
```

Oder

**<u>Vorlage</u>**
```js
<uniho-league-games 
    game-class="CLASS_ID" 
    league="LEAGUE_ID"
    season="Jahr in dem die Saison beginnt"
    group="Group_Name">
<uniho-league-games>
```
**<u>Beispiel</u>**
```js
<uniho-league-games
    game-class="21"
    league="3"
    season="2025" 
    group="Gruppe 1">
</uniho-league-games>
```
**Wichtig:** Bei der Saison immer das Jahr angeben, in dem die Saison beginnt.
![img_2.png](img_2.png)

<br>
<br>

### **B. Teamspiele nach Verein**

Zeigt sämtliche Teams eines Vereins in einer gemeinsamen Übersicht an.

**<u>Vorlage</u>**

```js
<uniho-club-team-games
    club-id="CLUB_ID"
    season="Jahr in dem die Saison beginnt"
    page-size="Anzahl Spiele pro Seite">
</uniho-club-team-games>
```
**<u>Beispiel:</u>**
```js
<uniho-club-team-games
    club-id="372"
    season="2025"
    page-size="6">
</uniho-club-team-games>
```
**Erklärung**
- **club-id** = Vereins-ID
- **season** = Startjahr der Saison
- **page-size** = Anzahl Spiele pro Seite

![img_3.png](img_3.png)

<br>
<br>

### **C. Spiele eines einzelnen Teams anzeigen**

**<u>Vorlage</u>**

```js
<uniho-team-games
    season="Jahr in dem die Saison beginnt"
    team-id="TEAM_ID"
    page-size="Anzahl Spiele pro Seite">
</uniho-team-games>
```
**<u>Beispiel</u>**
```js
<uniho-team-games
    season="2025"
    team-id="429626"
    page-size="5">
</uniho-team-games>
```
**Erklärung**
- **team-id** = Team-ID
- **page-size** = Anzahl Spiele pro Seite

![img_4.png](img_4.png)

<br>
<br>

### **D. Vereinsspiele anzeigen**

Zeigt die Spiele eines Vereins wochenweise an.

**<u>Vorlage</u>**
```js
<uniho-club-games
    season="Jahr in dem die Saison beginnt"
    club-id="CLUB_ID">
</uniho-club-games>
```
**<u>Beispiel</u>**
```js
<uniho-club-games
    season="2025"
    club-id="467">
</uniho-club-games>
```
![img_5.png](img_5.png)

<br>
<br>

### **E. Rangliste anzeigen**

Zeigt die aktuelle Rangliste einer Liga oder Gruppe an.

**<u>Vorlage</u>**
```js
<uniho-ranking
    team-id="TEAM_ID"
    season="Jahr in dem die Saison beginnt">
<uniho-league-games>
```
**<u>Beispiel</u>**
```js
<uniho-ranking
    team-id="429494"
    season="2025">
</uniho-ranking>
```

Oder

**<u>Vorlage</u>**
```js
<uniho-ranking
    season="Jahr in dem die Saison beginnt"
    league="LEAGUE_ID"
    game-class="CLASS_ID"
    group="Group_Name">
</uniho-ranking>
```
**<u>Beispiel</u>**
```js
<uniho-ranking
    season="2025"
    league="3"
    game-class="21"
    group="Gruppe 1">
</uniho-ranking>
```
![img_6.png](img_6.png)

<br>
<br>

### **F. Mobiliar Topscorer anzeigen**

Für Vereine, die ihre Mobiliar Topscorer auf der Webseite präsentieren möchten.

**<u>Vorlage</u>**
```js
<uniho-mobiliar-topscorer
    season="Jahr in dem die Saison beginnt"
    club-id="CLUB_ID">
</uniho-mobiliar-topscorer>
```
**<u>Beispiel</u>**
```js
<uniho-mobiliar-topscorer
    season="2025"
    club-id="463845">
</uniho-mobiliar-topscorer>
```
![img_7.png](img_7.png)
