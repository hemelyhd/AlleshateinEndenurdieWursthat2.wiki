Welcome to the AlleshateinEndenurdieWursthat2 wiki!

Das Endergebnis soll ein Singleplayer Spiel sein, in dem es darum geht, den laufenden und springenden Helden über das vertikale Labyrinth an den Hindernissen und Fallmöglichkeiten zur Wurst zu führen. Ist diese erreicht, verwandelt der vegane Aktivistenheld sie wieder zurück in ein Schwein und ein Leben ist gerettet. 

[1. Schritt 1](#1)

[2. Schritt 2](#2)

[3. Schritt 3](#3)

[4. Schritt 4](#4)

——— Bild von Bildschirm—— 

Dabei startet der Held unten links auf einem Brick, einem Stein. Nun muss er mit den Pfeiltasten rechts und links über den Parcours von Bricks geführt werden. Über Lücken muss der Held mit der Leertaste springen, denn die Gravitationskraft würde den Helden sonst zu Fall bringen. In diesem Fall ist das Spiel zu Ende und der Held muss von Neuem starten. Schafft der Held den Parcours, rettet er das Schwein, ist das Spiel gewonnen und somit vorbei. ———— Ende Kollision————
Bei diesem Spiel handelt es sich um die Fortsetzung von unserem erstes Spiel, dem Multiplayerspiel „Star Wurst“. Hier ging es darum, möglichst schnell die Wurst im Weltall von der Pfanne auf den Teller zu bekommen. In der Fortsetzung ist die Wurst mittlerweile auf die Erde gefallen und die Rettung naht. Der vegane Aktivistenheld wird die Wurst, wenn er sie erreicht, wieder in ein Schwein verwandeln. Damit wird auch ein gesellschaftlich wichtiges Thema angesprochen, denn im ersten Spiel hat der Spieler ganz vergessen, dass hinter der Wurst mit der spielerisch umgegangen wurde, einmal ein Lebewesen mit Gefühlen und einem Bewusstsein stand. Deshalb wird der Spieler im zweiten Spiel überrascht, wenn er nun die Verwandlung zurück zum Schwein sieht, und wird eventuell zum Nachdenken angeregt. 

### <a name="1"></a>Schritt 1: 

Zunächst wird ein Spielhintergrund erstellt, auf dem die Spielkomponenten agieren können. Es handelt sich hierbei um ein trostloses graues Feld, was erst einmal einen Kontrast zum fröhlichen Weltraum im ersten Spiel bildet, der Spieler weiß nicht, was auf ihn zukommt. Um dieses Bild zu erstellen, wird in der Klasse von MyWorld das Bild des trostlosen Feldes von Google als Hintergrund ausgewählt.  
Anschließend wird die Größe des Spielfeldes festgelegt. Das sich der Actor sowohl vertikal als auch horizontal bewegt, muss es Rechteck in einer Größe von ____ sein, diese wird im Constructur von MyWorld festgelegt. 


———— bildschirmfoto—

Desweiteren wird unter der Methode prepare() in MyWorld diese dadarauf vorbereitet alle Objekte bei Erstellung der Welt an den richtigen Ort zu setzen. Mehr dazu in Schritt 2

### <a name="2"></a>Schritt 2: 

Im nächsten Schritt werden die Objekt Klassen erstellt, die später im Spielverlauf eine Rolle spielen werden.
Dies sind die Quellen der Bilder der Klassen:
* vegane Aktivistenheld (Held) < https://www.mountainfamily.org/de/mountain-family-celebrating-national-health- center-week-august-13th-16th/male-hero-png/
* Pixel am Fuss des Helden (Fuss) < (Beispielbild von Greenfoot)
* Wurst (Sausage) < https://pixabay.com/de/essen-lebensmittel-fleisch-wurst-1295234/
* Steinplatte (Brick) < https://www.muralswallpaper.com/de/shop-murals/grey-brick-wallpaper-mural/
* Schwein (Pig) < http://www.stickpng.com/img/animals/pigs/pig
* fliegender Fleischball (Hack) < https://www.kisspng.com/png-hamburger-patty-ground-beef-luther-burger-meat-ham-5569274/
* Teller (Plate) < http://www.pngmart.com/files/8/White-Plate-PNG-HD.png


### <a name="3“></a>Schritt 3:

Nun werden die Objekte unter der prepare() Methode von MyWorld in der Welt festgesetzt, damit sie beim starten des Spiels direkt auf der gewünschten Position stehen. 
Mit dem Befehl addObject wird nun die Welt beim Neustart aufgefordert dieses Objekt in die Welt einzubauen. 
Brick
Die 14 Bricks, die Steinplatten werden wie Baustein nebeneinander und übereinander positioniert. 
(x,x) 14x
Held
(x,x)
Fuss
Dieses eine pixelgroße Objekt ist an den Fuss des Helden gekoppelt.
(x,x)
Sausage
(x,x)
Pig
(x,x)
Hack
(x,x)
Plate 
(x,x)

### <a name="4"></a>Schritt 4: 
Nun werden die Actorklassen programmiert. Um erstmal ein Spielfeld zu erstellen, wird zuerst der Actor Brick programmiert. Die Bricks wurden in der MyWorld bereits am richtigen Ort positioniert, nun wird die richtige Größe festgelegt
 