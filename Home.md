Welcome to the AlleshateinEndenurdieWursthat2 wiki!

Das Endergebnis soll ein Singleplayer Spiel sein, in dem es darum geht, den laufenden und springenden Helden über das vertikale Labyrinth an den Hindernissen und Fallmöglichkeiten zur Wurst zu führen. Ist diese erreicht, verwandelt der vegane Aktivistenheld sie wieder zurück in ein Schwein und ein Leben ist gerettet. 

[1. Schritt 1](#1)

[2. Schritt 2](#2)

[3. Schritt 3](#3)

[4. Schritt 4](#4)

<img width="793" alt="Bildschirmfoto 2019-04-10 um 15 45 02" src="https://user-images.githubusercontent.com/43174249/55899181-78ce1480-5bc4-11e9-9b10-e67703e0d19f.png">

Dabei startet der Held unten links auf einem Brick, einem Stein. Nun muss er mit den Pfeiltasten rechts und links über den Parcours von Bricks geführt werden. Über Lücken muss der Held mit der Leertaste springen, denn die Gravitationskraft würde den Helden sonst zu Fall bringen. In diesem Fall ist das Spiel zu Ende und der Held muss von Neuem starten. Schafft der Held den Parcours, rettet er das Schwein, ist das Spiel gewonnen und somit vorbei.
Bei diesem Spiel handelt es sich um die Fortsetzung von unserem erstes Spiel, dem Multiplayerspiel „Star Wurst“. Hier ging es darum, möglichst schnell die Wurst im Weltall von der Pfanne auf den Teller zu bekommen. In der Fortsetzung ist die Wurst mittlerweile auf die Erde gefallen und die Rettung naht. Der vegane Aktivistenheld wird die Wurst, wenn er sie erreicht, wieder in ein Schwein verwandeln. Damit wird auch ein gesellschaftlich wichtiges Thema angesprochen, denn im ersten Spiel hat der Spieler ganz vergessen, dass hinter der Wurst mit der spielerisch umgegangen wurde, einmal ein Lebewesen mit Gefühlen und einem Bewusstsein stand. Deshalb wird der Spieler im zweiten Spiel überrascht, wenn er nun die Verwandlung zurück zum Schwein sieht, und wird eventuell zum Nachdenken angeregt. 

### <a name="1"></a>Schritt 1: 

Zunächst wird ein Spielhintergrund erstellt, auf dem die Spielkomponenten agieren können. Es handelt sich hierbei um ein trostloses graues Feld, was erst einmal einen Kontrast zum fröhlichen Weltraum im ersten Spiel bildet, der Spieler weiß nicht, was auf ihn zukommt. Um dieses Bild zu erstellen, wird in der Klasse von MyWorld das Bild des trostlosen Feldes von Google als Hintergrund ausgewählt.  
Anschließend wird die Größe des Spielfeldes festgelegt. Das sich der Actor sowohl vertikal als auch horizontal bewegt, muss es Rechteck in einer Größe von ____ sein, diese wird im Constructur von MyWorld festgelegt. 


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


### <a name="3"></a>Schritt 3:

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
(x,x) 4x
Plate 
(x,x)

### <a name="4"></a>Schritt 4: 
Nun werden die Actorklassen programmiert. Um erstmal ein Spielfeld zu erstellen, wird zuerst der Actor Brick programmiert. Die Bricks wurden in der MyWorld bereits am richtigen Ort positioniert, nun wird die richtige Größe festgelegt.
Hier sieht man die dafür genutzte Programmierung. Greenfoot wird aufgefordert das Bild "Bimage", also das Bild für die Bricks in einer Größe von 150 Längeeinheiten und 25 Höheeinheiten in die Welt zu setzen. 

<img width="205" alt="Bildschirmfoto 2019-04-10 um 11 50 26" src="https://user-images.githubusercontent.com/43174249/55869610-23bfdd80-5b87-11e9-8c02-b43ab4ddf481.png">

Das gleiche geschieht nun auch für den Teller in der passenden Größe (scale 250,50).

<img width="202" alt="Bildschirmfoto 2019-04-10 um 11 58 16" src="https://user-images.githubusercontent.com/43174249/55870019-fde70880-5b87-11e9-999b-88e980d3a34a.png">

Anschließend wird auch die Größe der Wurst in der Sausage Klasse auf 100,90 eingestellt. Außerdem wird das Objekt mit dem Befehl turn(199) um 199 Grad gedreht, damit die Wurst auf dem Teller liegt. 

<img width="214" alt="Bildschirmfoto 2019-04-10 um 12 01 04" src="https://user-images.githubusercontent.com/43174249/55870217-60400900-5b88-11e9-94d1-a6616660b9b9.png">

Als nächstes wird das erste sich bewegende Objekt in die Welt gesetzt: die Hackbällchen. Hierfür wurden bereits 4 Stück in MyWorld vorbereitet. Nun sollen diese sich während des Spielens durchgehend von oben nach unten bewegen. Erst einmal muss das Bild mit auf dem Computer zurechtgeschnitten werden. Dann wird wieder mit der scale Methode in der Hack Klasse eine Größe von 250,175 eingestellt. 

<img width="211" alt="Bildschirmfoto 2019-04-10 um 13 21 26" src="https://user-images.githubusercontent.com/43174249/55874835-d5fda200-5b93-11e9-9029-96657e1d6565.png">

Nun wird die gleichförmige Bewegung der Hackbälle programmiert. Dafür erstellt man eine public void methode mit vier if- Fällen und fügt im Constructor der Hack Klasse "boolean top = false" hinzu, es wird hier also nach etwas gefragt. 

<img width="234" alt="Bildschirmfoto 2019-04-10 um 13 43 37" src="https://user-images.githubusercontent.com/43174249/55875954-b1ef9000-5b96-11e9-8302-71f66e985c62.png">

Berührt das Hack die Y-Koordinate 150, ist top = false, er ist nicht oben, daraus folgt eine setLocation Methode für die jeweiligen Koordinaten, auf der sich der Actor befindet, plus 3 nach Oben auf der Y-Koordinate, der Actor bewegt sich also nach oben. 
Berührt das Hack die Y-Koordinate 450, it top = true, der Actor ist oben angekommen. Darauf folgt wieder die gleiche setLocation Methode, nur mit zusätzlich -3 auf der Y-Koordinate, der Actor bewegt sich nach unten. Somit entsteht ein konstanter Bewegungszyklus. 

Als nächstes wird der zu steuernde Held programmiert. Dessen Größe wird auf 150, 150 eingestellt. 

<img width="209" alt="Bildschirmfoto 2019-04-10 um 14 39 37" src="https://user-images.githubusercontent.com/43174249/55879263-7d7fd200-5b9e-11e9-8896-67d2aa8acd38.png">

Obwohl der Held der Protagonist des Spiels ist, liegt die hauptsächliche Programmierung in einem Pixel an seinem Fuss, der als Fuss eine eigene Klasse erhalten hat. Dieser bestimmte Held(Fuss fuss) ist an diesen bestimmten Fuss gekoppelt, dies wird auch im Constructor als private Fuss myfuss festgehalten.

<img width="143" alt="Bildschirmfoto 2019-04-10 um 14 41 09" src="https://user-images.githubusercontent.com/43174249/55879351-b5871500-5b9e-11e9-8b05-6a56199532a1.png">

Nun wird eine public void act Methode angelegt, die zum einen zur Methode rechtsundlinks(), die als nächstes erklärt wird, und die Information beinhaltet in welchem Verhältnis Held und Fuss zueinander stehen. Durch den setLocation wird die genaue Position des an den Held gekoppelten Fußes bestimmt.

<img width="301" alt="Bildschirmfoto 2019-04-10 um 14 47 25" src="https://user-images.githubusercontent.com/43174249/55879719-9341c700-5b9f-11e9-9832-128bae5ab243.png">

Anschließend wird unter der Methode rechstundlinks() die Erscheinung des Heldes zu den zwei Zuständen festgelegt. Dafür wird in einer If Methode festgelegt, dass wenn die rechte Pfeiltaste gedrückt wird (sprich eine Bewegung nach rechts erfolgen soll (die Bewegung an sich wird im Fuss erst festgelegt!)) mit setImage das Bild "Male Hero..." erstellt werden soll. 

Wenn sich der Held nach links bewegt, also wenn die linke Pfeiltaste gedrückt ist, so soll ein anderes Bild erscheinen, nämlich die gespiegelte Version "malehero2". Dieser ist nach links gewendet, wodurch die Bewegung natürlicher scheint. 

<img width="556" alt="Bildschirmfoto 2019-04-12 um 12 18 27" src="https://user-images.githubusercontent.com/43174249/56030431-1dfc0080-5d1d-11e9-8aca-a2df7fe020a7.png">

Nun folgt die Klasse für den Fuss. Als erstes wird auch hier die richtige Größe eingestellt. Da der Fuss als sichtbares Objekt keine Bedeutung hat, wird hier eine Größe von einem Pixel also 1,1 eingegeben. 

<img width="210" alt="Bildschirmfoto 2019-04-10 um 15 20 25" src="https://user-images.githubusercontent.com/43174249/55882083-31379080-5ba4-11e9-893a-17846f9be030.png">

Anschließend wird eine public void act Methode angelegt, die zu weiteren Methoden führt. Diese heissen rechtsundlinks(), jump(), fall(), aufBrick(), aufHack() und aufPlate(). 
In der public void linksundrechts() wird nun die Bewegung des Fusses und somit auch des verankerten Heldens bestimmt. 

<img width="247" alt="Bildschirmfoto 2019-04-10 um 15 32 54" src="https://user-images.githubusercontent.com/43174249/55883092-f6cef300-5ba5-11e9-8336-91576449adf1.png">

Diese wird durch einen int Befehl erzeugt der nach der jeweiligen Koordinate fragt, auf der sich der Fuss gerade befindet. Je nach Rechts- oder Linksbewegung werden mit der setLocation Methode der X-Kordinate 4 abgezogen oder hinzugefügt, wodurch sich der Held vertikal bewegt. Der Fuss soll sich stets mit den Helden mitbewegen. 
Nun folgt der Sprung in der Methode jump(). Hier wird, sobald die Leertaste gedrückt wird der Y-Koordinate einen Beschleunigungswert von -10 hinzugefügt. 

<img width="237" alt="Bildschirmfoto 2019-04-10 um 15 39 48" src="https://user-images.githubusercontent.com/43174249/55883875-5c6faf00-5ba7-11e9-87c6-8a37b12561f9.png">

In der nächsten Methode, der public void fall() Methode wird eine Gravitationskraft erstellt. 
In den drei If Methoden für Brick, Hack und Plate, also auf Objekten, auf denen der Held stehen soll, wird dem Actor nun gesagt, dass wenn er diese jeweils nicht berührt, boden = false ist, also er nicht den Boden berührt und fällt. Ist boden = fall, so setzt in der nächsten Methode die Gravitationskraft ein. Es wird der Y-Koordninate der jeweiligen Koordinaten des Actors eine zusätzliche Beschleunigung zugefügt, die aus YSpeed und Gravity besteht, die beide jeweils auch noch im Constructor verankert sind, zusammen mit der Frage nach dem boden mit boolean. 

<img width="357" alt="Bildschirmfoto 2019-04-12 um 11 27 10" src="https://user-images.githubusercontent.com/43174249/56027348-2d2b8000-5d16-11e9-99b4-7c57a82fb85b.png">

<img width="321" alt="Bildschirmfoto 2019-04-10 um 19 02 35" src="https://user-images.githubusercontent.com/43174249/55898615-48d24180-5bc3-11e9-9361-b6d91b2ad387.png">

<img width="748" alt="Bildschirmfoto 2019-04-10 um 19 04 33" src="https://user-images.githubusercontent.com/43174249/55898730-8040ee00-5bc3-11e9-992c-80ced00d3138.png">

In den folgenen drei Methode wird dann festgehalten, dass wenn der Actor den Brick, die Plate oder das Hack berührt also auf ihm steht, boden = true ist, und somit keine Gravitationskraft wirkt. 

<img width="454" alt="Bildschirmfoto 2019-04-10 um 19 07 02" src="https://user-images.githubusercontent.com/43174249/55898899-d7df5980-5bc3-11e9-9a8f-049d198645a2.png">

Berührt der Held den Boden, muss er von seiner Startposition erneuert beginnen. Dies wird mit einer If Schleife programmiert. Außerdem wird public boolean onGround() in den Constructor geschrieben, weil hier gefragt wird, ob der Actor den Grund des Spiels berührt. 

<img width="434" alt="Bildschirmfoto 2019-04-12 um 11 42 42" src="https://user-images.githubusercontent.com/43174249/56028287-1c7c0980-5d18-11e9-88c8-053f085af066.png">

Um schlussendlich das Ende des Spiels zu programmieren, muss durch die Berührung von Fuss und Sausage das Schwein erzeugt werden. Dies wird durch eine If Methode in der Fuss Klasse zusammen mit einer setImage Methode realisiert. In der Pig Klasse wird außerdem wieder die Größe des Schweins mit der scale Methode auf 150,150 festgelegt.
 
<img width="571" alt="Bildschirmfoto 2019-04-12 um 12 53 17" src="https://user-images.githubusercontent.com/43174249/56032269-04a98300-5d22-11e9-888d-eee377c85206.png">

<img width="438" alt="Bildschirmfoto 2019-04-11 um 19 32 20" src="https://user-images.githubusercontent.com/43174249/55978670-9963a080-5c90-11e9-98d0-309ab2ce18f7.png">