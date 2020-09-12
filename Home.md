---
bibliography:
- 'literaturliste.bib'
...

**Department of Physics and Astronomy\
University of Heidelberg**

Bachelor Thesis in Physics\
submitted by\

**Jan Baumgärnter**\

born in Heidelberg (Germany)\

**2019**

**Stützung der Relativgeschwindigkeit einer SUAV zum Untegrund**

This Bachelor Thesis has been carried out by Jan Baumgärtner at the\
ZITI Institute in Heidelberg\
under the supervision of\
Prof. Essameddin Badreddin

Abstract {#abstract .unnumbered}
========

The aim of the following bachelor thesis is to generate a velocity
measurement of a SUAV (Small Unamed Aerial Vehicle) optically. An
algorithm is proposed and its error evaluated. This resulted in a coarse
numeric approximation as well as a model of the error dynamic, both of
which were tested in a simulation. Although no measurements were
conducted due to time constraints, a thorough investigation of the
required hardware was conducted and the measurement error quantified.
The work here presented is not only of interest to computer engineering
students, but also physicists and anybody who has an interest for non
linear error propagation and analysis or image information extraction.

Abstrakt {#abstrakt .unnumbered}
========

Ziel der vorliegenden Bachelorarbeit war die optische Messung der
Geschwindigkeit eines SUAV (Small Unmanned Aerial Vehicle). Hierzu wird
ein Algorithmus vorgestellt und eine ausführliche Fehleruntersuchung
durchgeführt. Das Ergebnis ist eine grobe numerische Abschätzung, sowie
eine Quantifizierung der systematischen Fehlerdynamik. Beides wird durch
eine Simulation überprüft. Obwohl keine Messungen durchgeführt werden
konnten, werden auf die notwendigen Hardwarekomponenten eingegangen und
die Messfehler der Sensorik bestimmt. Interessant ist diese
Bachelorarbeit für alle Studenten der Technischen Informatik sowie für
Physiker oder andere, die sich für nichtlineare Fehlerbetrachtungen oder
der Informationsextraktion aus Bildern interessieren.

Einleitung
==========

In vielen urbanen Gebieten, wie beispielsweise Hochhäuserschluchten,
oder Häusern, kommt es bei GPS-Signalen zu *Multipathing* oder
Verschattung.

![Multipathing](multipath.gif)

In Abwesenheit eines GPS-Signals kann die Geschwindigkeit einer SUAV
(Small Unmanned Aerial Vehicle) nur über die numerische Integration
ihrer Beschleunigungen berechnet werden. Dies führt allerdings zu einem
im Laufe der Zeit immer größer werdenden Fehler, welcher sich einerseits
aus dem statistischen Rauschen der Sensoren, andererseits auch aus einem
systematischen Anteil, zusammensetzt. Dabei ist der systematische Teil
durch die fehlerbehaftete Korrektur der Erdbeschleunigung $g$ zu
erklären. Ziel dieser Arbeit ist es nun, diesen Drift periodisch durch
optische sowie höhen Messungen zu korrigieren. Die bisher erprobten
Ansätze, so-wie ihre Stärken und Schwächen, sind im folgenden Kapitel
dargelegt. Anschließend folgt im Kapitel **Theoretische Grundlagen**
eine Herleitung des hier verwendeten Ansatzes-, welcher einer
stochastischen und numerischen Fehleranalyse unterzogen wird. Das
Kapitel **Implementierung** setzt sich mit der verwendeten Harwdware
auseinander, dabei wird die Messungenauigkeit der Sensoren quantifiziert
und das Zeitverhalten des Algorithmus bewertet. Im Kapitel
**Ergebnisse** folgt schließlich eine Simulation des Ansatzes, welcher
im Kapitel **Diskussion** weiter betrachtet wird. Zuletzt wird noch ein
Fazit gezogen und Vorschläge zur Verbesserungen oder alternativen
Ansätzen dargelegt.

Problemstellung {#kap_problemstellung}
---------------

Ohne eine direkte Messung durch andere Sensoren, als die in der Regel
vorhandene IMU (Inertial Measurment Unit), kann für die Bestimmung der
Geschwindigkeit $v_k$ einer SUAV zum Zeitpunkt $k$ nur ein numerisches
Integrationsverfahren verwendet werden. Unter vorläufiger Missachtung
der Rotation gilt: $$v_k=\sum_{i=0}^{k-1}a_it_i.$$ Woraus nach gaußscher
Fehlerfortpflanzung folgt:

$$\Delta v_k=\sqrt{\sum_{i=0}^{k-1}\Delta a_i^2t_i^2}.$$

Dabei sind $a_i$ und $t_i$ die Beschleunigungen und Zeitunterschiede zum
Messzeitpunkt i. Unter der Annahme, dass der statistische Fehler und der
Zeitunterschied konstant bleiben, gilt:
$$\Delta v_k= \sqrt{\sum_{i=0}^{k-1}\Delta a^2t^2}= \sqrt{k-1}\Delta at$$
Wie man sieht, wird der Fehler im Laufe der Zeit größer, sein Wert kann
mathematisch durch eine eindimensionale Irrfahrt @irrfahrt beschrieben
werden. In Abbildung \[fig:random\] ist eine solche Irrfahrt gemessen
worden. Während der Messung befand sich die SUAV ruhend auf einer
geraden Oberfläche.

![Drift Messung einer ruhenden SUAV<span
data-label="fig:random"></span>](velocity_drift.png){width="80.00000%"}

Zu bemerken ist, dass der unten rechts aufgelistete Zeitoffset eine
Folge der internen Zeitmessung des im Kapitel \[Hardware\] beschrieben
*Flightcontrollers* ist, welcher stets nach oben zählt. Die Abweichung
scheint hier zunächst klein. Da die tatsächliche Geschwindigkeit null
ist, handelt es sich allerdings um eine untere Abschätzung des Fehlers.
Um diesen falschen Wert zu korrigieren, ist eine äußere Stützung
gesucht, welche die Geschwindigkeit der SUAV anhand optischer Daten
bestimmt.

Stand der Technik {#stand_der_technik}
=================

Das im vorangegangenen Kapitel \[kap\_problemstellung\] skizzierte
Problem kann über die Extraktion von 3D Informationen aus einem 2D Bild
gelöst werden. Hierzu wurden im Laufe der Jahre verschiedene Ansätze
vorgeschlagen. Im Folgenden soll getrennt auf die Informationsextraktion
aus den optischen Daten und die Generierung der optischen Daten
eingegangen werden. Optischen Daten bezeichnen dabei aus Bildern
extrahierte Informationen.

Generierung der optischen Daten
-------------------------------

Es gab seit den 90er Jahren zahlreiche Versuche fehlende GPS
Informationen durch optische Daten zu kompensieren @7828885. Eine
einfache Implementierung ist die Verwendung bekannter Marker aus denen
Informationen über Winkel und Abstand extrahiert werden können
@1657332.\
\
Diese Implementierung ist aber in ihrer Einsatzmöglichkeit stark
limitiert, da künstliche Marker im Navigationsraum angebracht werden
müssen. Aus diesem Grund werden in dieser wie auch anderen Arbeiten
natürliche Features aus der Landschaft extrahiert @4840550
@on_board_vel.\
\
Hier wird vor allem die sogenannte *Corner Detection* verwendet, da die
genaue Position der dort verwendeten *Features* unter geringen
Rechenaufwand exakt bestimmt werden kann. Als Teil dieser Arbeit wird
Shi-Tomasi Corner Detection @good_feat verwendet, da diese auch schon
auf anderen SUAV mit großem Erfolg eingesetzt wurde @on_board_vel
@robust_of @7828885. Populär sind auch die sogenannten *SIFT Features*
(Scale-Invariant Feature Transform), welche rotations- und
skaleninvariant sind. Diese zusätzlich Eigenschaften der SIFT
Deskriptoren wird für das Tracken von Features nicht benötigt und
erhöhen den Rechenaufwand@7828885. Sogenannte FAST Features, sind
wiederum weniger aufwändig zu generieren, jedoch deutlich anfälliger
gegenüber Störungen @7828885.\
\
Um die Position des *Features* zu tracken, existieren einige
Algorithmen, welche traditionell auch dazu verwendet werden, um
sogenannten *sparse optical flow* @Chao2014 zu bestimmen. In dieser
Arbeit wird der Lucas Kanade Algorithmus verwendet, da dieser auf
einzelne Features angewandt werden kann und robust gegenüber Störungen
ist @Chao2014 @lucas_kanade (genaueres in Kapitel \[sec:luk\]).

Bestimmung der Geschwindigkeit
------------------------------

Eine weitverbreitete Methode zur Geschwindigkeitsbestimmung ist die
zeitliche Differenzierung des Lochkameramodells @Chao2014. Die
Bildkoordinaten $(x,y)$ erhält man dabei aus dem Weltpunkt $(X,Y,Z)$
mithilfe der folgenden Gleichungen sowie der Brennweite $f$:
$$\begin{aligned} x &=f \frac{X}{Z} \\ y &=f \frac{Y}{Z} \end{aligned}$$
Differenzieren nach der Zeit liefert:
$$\left[ \begin{array}{c} \dot{x} \\ \dot{y}\end{array}\right]=f \left[ \begin{array}{ccc}\frac{1}{Z} & 0 & -\frac{X}{Z^{2}} \\{0 & \frac{1}{Z} & -\frac{Y}{\Z^{2}}\end{array}\right] \left[ \begin{array}{c}\dot{X} \\ \dot{Y} \\ \dot{Z}\end{array}\right]$$
Dabei wird davon ausgegangen, dass die Änderung der Position eines
Weltpunktes nur durch Eigenbewegung der Kamera erzeugt wird. Da diese
Matrix des LGS (Lineares GleichungsSystem) jedoch nicht invertierbar
ist, wird in @Chao2014 die sogenannte Nahfeldnäherung verwendet. Der
Näherung nach befinden sich alle Bildpunkte nahe am Zentrum
($\mu=\nu=0$), wodurch die Gleichung folgendermaßen vereinfacht wird:
$$\left[ \begin{array}{c}{\dot{x}} \\ {\dot{y}}\end{array}\right]=\left[ \begin{array}{c}{f \frac{v_x}{Z}} \\ {f \frac{v_y}{Z}}\end{array}\right]+\left[ \begin{array}{c}{f \omega_y} \\ {-f \omega_x}\end{array}\right].$$

Insgesamt hat dieser Ansatz mehrere Nachteile:\
Erstens ist es nötig jedem Punkt eine Tiefe zuzuordnen und selbst wenn
ein Höhensensor zur Verfügung stünde, wäre $\eta_z$ für jeden Punkt
verschieden sobald die Drohne in Schräglage geraten würde.

Zusätzlich sorgt die oben getroffene Annahme dafür, dass die
Z-Komponente der Geschwindigkeit nicht mehr bestimmbar ist.\
\
In @4840550 wurde in einer weiteren Arbeit die Differenz der
Featurepositionen $\delta x$ verwendet, um die translative
Geschwindigkeit $v$ zu berechnen: $$\label{robust}
    \delta x = \frac{v}{d}\textnormal{sin}\beta-\omega$$

![ Variablen Definition für (\[robust\]) aus
@4840550](real-time_stab_using_of_img.jpg){width="40.00000%"}

Die Annahme hierbei ist, dass Drehungen nur um die Z-Achse erfolgen, was
für den Richtungswechsel eines Multicopters nicht erfüllt ist.
Entsprechend wird auch diese Arbeit für ungeeignet empfunden.\
\
In @584105 wird sich sogenannte *Epipolargeometrie* zunutze gemacht.
Hier wird der sogenannte Epipol zwischen 2 Bildern gesucht. Über die
Transformationsvektoren einzelner Bildpunkte in Relation zum Epipol kann
die Bewegung einer Kamera rekonstruiert werden. Unter Anwesenheit
eigenbewegter Punkte schlägt dieses Verfahren jedoch schnell fehl und
ist deswegen ungeeignet\
\
In @robust_of verwenden die Autoren sogenannte Homographien (siehe
Kapitel \[Geschwindigkeitsbestimmung\]). Es wird dabei die Annahme
getroffen, dass sich alle Punkte in einer Ebene befinden und die
Winkelgeschwindigkeit messbar ist, da ihre Bewegung um die
Winkelgeschwindigkeit bereinigt wird. Die Entfernung zur Ebene wird über
ihren Abstand und den Normalenvektor ausgedrückt. Von diesem wird
angenommen, dass er parallel zum Normalenvektor der Ebene ist. In
@on_board_vel gehen die Autoren noch einen Schritt weiter und
beschreiben eine Möglichkeit Punkte auszusortieren, welche nicht zur
korrekten Ebene gehören. Besagte Sortierung funktioniert dabei nur, wenn
die auszusortierenden Punkte stark in der Unterzahl sind. Beide
Veröffentlichungen stellen zusammen die Grundlage dieser Arbeit dar.

Theoretische Grundlagen
=======================

Shi-Tomasi Corner Detection
---------------------------

Um möglichst viele Informationen aus der Bildbewegung zu ziehen, ist es
von größter Wichtigkeit, Regionen des Bildes zu finden, die sich unter
einer Positionsänderung besonders stark verändern.

![Flächen, Ecken und Kanten<span
data-label="fig:sky_corner_dec"></span>](skyscraper_corner_detect)

Abbildung \[fig:sky\_corner\_dec\] veranschaulicht dies. Es ist nur
schwer möglich, die Verschiebung von auf Flächen befindlichen Punkten
(Punkt A) zu detektieren. Bei Kanten (Punkt B) ist es immerhin möglich
eine Bewegung orthogonal zur Achse zu detektieren. Bei einer Ecke (unkt
C) jedoch ist es möglich die volle Translation zu bestimmen. Man spricht
bei solchen Regionen deswegen oft auch von Ecken-Erkennung oder *Corner
Detection*.\
\
Mathematisch wird der Intensitätsunterschied zweier Regionen eines
schwarz weißen Bildes $I(x,y)$ häufig durch die quadratische Abweichung
$E(u,V)$ der Pixel beschrieben. Von dieser wird gefordert, dass sie
zwischen dem um $u$,$v$ bewegten Bild und dem ursprünglichen möglichst
groß ist.

$$\label{eq:quad_dist}
E(u,v)=\sum_{x,y}w(x,y)[I(x+u,y+v)-I(x,y)]^2.$$

Dabei beschreibt $w(x,y)$ das betrachtete Fenster über eine
Stufenfunktion die innerhalb des Fensters 1 und außerhalb 0 ist. Nach
@harris lässt sich $E$ nun auch wie folgt beschreiben:
$$E(u,v) \approx \left[u \ v\right] M \begin{bmatrix}u \\ v\end{bmatrix}$$
mit den partiellen Ableitungen $I_x$ und $I_y$ in jeweils x- und
y-Richtung :
$$M= \sum_{x,y}w(x,y)\begin{bmatrix} I_x^2 & I_xI_y\\ I_xI_y & I_y^2\end{bmatrix}.$$
Shi-Tomasi Corner Detection @good_feat wählt nun jene Features aus, für
die $$\label{eq_r}
   R=\textnormal{min}(\lambda_1,\lambda_2)$$ groß genug ist, wobei
$\lambda_1,\lambda_2$ die Eigenwerte der Matrix M sind.

Lukas Kanade Algorithmus {#sec:luk}
------------------------

Nachdem Punkte gefunden wurden, deren Translation gut detektiert werden
kann, müssen diese Änderungen auch gemessen werden. Anders ausgedrückt,
wird ein Algorithmus benötigt, welcher die Translation $d=(d_x,d_y)$ des
Punktes bestimmen kann. Die Annahme in @lucas_kanade ist, dass sich das
Bild nur mittels einer affinen Matrix $A$ transformiert:
$$A=\begin{bmatrix} 1+ d_{xx} & d_{xy} \\ d_{yx} & 1+d_{yy}\end{bmatrix}.$$
Eine affine Transformation ist dabei eine Transformation, die folgende
Eigenschaften erfüllt:

1.  Geraden werden wieder auf Geraden abgebildet

2.  Parallele Geraden werden auf parallele Geraden abgebildet

3.  Die Längenverhältnisse zwischen je 3 Punkten auf einer Gerade
    bleiben unverändert

Für die hier betrachtete Anwendung folgt aus diesen Annahmen, dass es
sich bei der Umwelt um starre Körper handeln muss und die
Lichtverhältnisse näherungsweise konstant bleiben müssen. Ist $J(x,y)$
das neue Bild, dann ist eine Abbildungsmatrix $A$ sowie ein
Verschiebungsvektor $d$ gesucht, welche die quadratische Abweichung
zwischen einer Region ($\omega_x,\omega_y$) um einen Punkt $\mathbf{u}$
im alten und neuen Bild minimiert @lucas_kanade.
$$\epsilon(\mathbf{d}, \mathbf{A})=\epsilon\left(d_{x}, d_{y}, d_{x x}, d_{x y}, d_{y x}, d_{y y}\right):=\sum_{x=-\omega_{x}}^{\omega_{x}} \sum_{y=-\omega_{y}}^{\omega_{y}}(I(\mathbf{x}+\mathbf{u})-J(\mathbf{A} \mathbf{x}+\mathbf{d}+\mathbf{u}))^{2}$$
Das Minimum ist dadurch charakterisiert, dass alle partiellen
Ableitungen dort null sind. Gesucht ist also die Nullstelle aller
partiellen Ableitungen von $\epsilon$. Diese lässt sich nach
@lucas_kanade als Lösung des LGS $$Gd=b$$ bestimmen mit:
$$G=\sum_{x=-\omega_{x}}^{\omega_{x}} \sum_{y=-\omega_{y}}^{\omega_{y}} \begin{bmatrix} I_{x}^{2} & I_{x} I_{y} &   x I_{x}^{2} & y I_{x}^{2} & xI_{x} I_{y} & y I_{x} I_{y} \\ I_{x} I_{y} & I_{y}^{2} & x I_{x} I_{y} & y I_{x} I_{y} & x I_{y}^{2} & y I_{y}^{2}\\ x I_{x}^{2} & x I_{x} I_{y} & x^{2} I_{x}^{2} & x y I_{x}^{2} & x^{2} I_{x} I_{y} & x y I_{x} I_{y} \\y I_{x}^{2} & y I_{x} I_{y} & x y I_{x}^{2} & y^{2} I_{x}^{2} & x y I_{x} I_{y} & y^{2} I_{x} I_{y} \\x I_{x} I_{y} & x I_{y}^{2} & x^{2} I_{x} I_{y} & x y I_{x} I_{y} & x^{2} I_{y}^{2} & x y I_{y}^{2} \\y I_{x} I_{y} & y I_{y}^{2} & x y I_{x} I_{y} & y^{2} I_{x} I_{y} & x y I_{y}^{2} & y^{2} I_{y}^{2} \end{bmatrix}$$
$$b=\sum_{x=-\omega_{x}}^{\omega_{x}} \sum_{y=-\omega_{y}}^{\omega_{y}} \left[ \begin{array}{c}{I_{x} \delta I} \\ {I_{y} \delta I} \\ {x I_{x} \delta I} \\ {y I_{x} \delta I} \\ {x I_{y} \delta I} \\ {y I_{y} \delta I}\end{array}\right].$$
Bei $I_x,I_y$ handelt es sich um die partiellen Ableitungen des
ursprünglichen Bildes I. $\delta I$ ist eine Hilfsfunktion, welche durch
$\delta I := I(x)-J(x)$ definiert ist. Dementsprechend gilt $d=G^{-1}b$.
$d$ ist, wie oben beschrieben, die Verschiebung eines Features. Es
sollte erwähnt werden, dass in den meisten Implementierungen mehrere
Iterationen des Algorithmus durchgeführt werden. Außerdem werden zwei
zusätzliche Faktoren $\lambda$ und $\delta$ eingeführt, welche Kontrast-
und Helligkeitsänderungen codieren und den Algorithmus so robuster
gegenüber Belichtungsänderungen machen.

#### Pyramidischer Lucas Kanade Ansatz

Es stellt sich nun die Frage, wie die oben beschriebene Fenstergröße zu
dimensionieren ist. Kleine Fenster sind von Vorteil, um die Details des
Bildes zu erhalten (die quadratische Addition kann als eine Art Glättung
verstanden werden). Um größere Bewegungen zu registrieren, sind wiederum
größere Fenster nötig. Die Schwierigkeit besteht folglich darinn, einen
Kompromiss zwischen Genauigkeit und Robustheit zu finden. Eine mögliche
Lösung dieses Problems bietet die **pyramidische Implementierung** des
Lucas Kanade Algorithmus. Die exakten Formeln sind in @lucas_kanade
nachzulesen, hier soll nur die generelle Idee umrissen werden:\
\
Es wird zunächst eine grobe, herunter skalierte Version des Bildes
betrachtet, auf welcher nun mit hoher Fenstergröße der Vektor $d$
bestimmt wird. Bei jeder neuen Iteration, hier Ebene genannt, wird die
Auflösung vergrößert, während die Fenstergröße verringert wird. Dabei
wird die vorherige Lösung bereits auf das Bild angewendet, womit immer
kleinere Residuen abgefangen werden können.

\[H\] ![Pyramidische Lucas Kanade Implementierung<span
data-label="fig:luc-ka"></span>](pyramid.jpeg "fig:")

Geschwindigkeitsbestimmung {#Geschwindigkeitsbestimmung}
--------------------------

![Kameramodell<span
data-label="fig:kamera"></span>](opencv_camera_model)

Für die Bestimmung der Geschwindigkeit wird der in @robust_of
vorgestellte Ansatz verwendet. Die kamerainduzierte Änderung der
Position eines statischen Punktes $i$ im 3-Dimensionalen Raum, lässt
sich auf folgende Art beschreiben: $$\dot{X}_i=\hat{\omega}X_i+v
    \label{eq:cammv}$$ Dabei ist hier ab jetzt, wenn nicht anders
beschrieben immer vom Kamerakoinzidenten Bezugssystem die Rede,
$\hat{\omega}$ die schiefsymmetrische Matrix, die mit dem Kreuzprodukt
des Drehgeschwindigkeitsvektors assoziiert ist
($\hat{\omega}x=\omega\times x ~ \forall x \in \mathbf{R}^3$). Dem
System ist jedoch nur die Koordinate $x_i$ in der Bildebene bekannt.
Entsprechend Abbildung \[fig:kamera\] gilt dabei mit der z Komponente
$X_{i_z}$ des Punktes $X_i$:
$$X_i=X_{i_z}x_i \textnormal{ und } \dot{X}_i=\dot{X}_{i_z}x_i+X_{i_z}\dot{x}_i.$$
In (\[eq:cammv\]) eingesetzt erhält man: $$\label{eq:cammvbild}
    \dot{X}_{i_z}x_i+X_{i_z}\dot{x}_i=\hat{\omega}X_{i_z}x_i+v$$ Um
$\dot{X}_{i_z}$ zu eliminieren, multipliziert man (\[eq:cammvbild\]) mit
der Schiefsymmetrischen Matrix $\hat{x}_i$ und folglich gilt
$\hat{x}_ix_i=x_i\times x_i = 0$
$$X_{i_z}\hat{x}_i\dot{x}_i=\hat{x}_i(\hat{\omega}X_{i_z}x_i+v)$$ Der
Annahme nach befinden sich alle Punkte in einer Ebene. Dementsprechend
gilt: $$1=\frac{n^TX_{i_z}x_i}{d},$$ wobei $n$ der Normalenvektor der
Ebene ist und $d$ die dazugehörige Distanz. Zusammenfassend erhält man:

$$X_{i_z}\hat{x}_i\dot{x}_i=X_{i_z}\hat{x}_i(\hat{\omega}+\frac{v}{d}n^T)x_i$$
$$\hat{x}_i\dot{x}_i=\hat{x}_i(\hat{\omega}+\frac{v}{d}n^T)x_i$$

Man nennt die Matrix $\hat{\omega}+\frac{v}{d}n^T=: H$ auch Homographie.
In ihr ist die gesamte Bewegungsinformation der Kamera enthalten. In
@robust_of haben die Autoren eine direkte Messung von $\omega$
verwendet, um $\dot{x}_i$ auf die Rotation zu bereinigen. Dabei ist
ihnen nicht nur ein Fehler unterlaufen (siehe Anhang \[an:rot\] für die
korrekte Lösung), sondern es ist aufgrund der Linearität von Matrizen
auch mehr als umständlich. Werden alle messbaren Größen nämlich auf die
rechte Seite verschoben, so gilt schlicht: $$\label{eq:lgs1}
    \hat{x}_iv= \hat{x}_i\frac{d}{n^Tx_i}(\dot{x}_i-\hat{\omega}x_i).$$
Da $\textnormal{det}(\hat{x_i})= 0$ gilt, ist $\hat{x}_i$ nicht
invertierbar und das LGS unterbestimmt. Um dieses Problem zu lösen, wird
ein LGS aus allen Punkten $i$ aufgebaut, sodass gilt: $$\label{eq:15}
    Av=B$$

mit
$$A=\begin{bmatrix}n^Tx_1\hat{x}_1 \\n^Tx_2 \hat{x}_2 \\... \\n^Tx_l\hat{x}_l\end{bmatrix} \; \;  B=d\begin{bmatrix} \hat{x}_1\dot{x}_1-\hat{\omega}x_1 \\ \hat{x}_2\dot{x}_2-\hat{\omega}x_2 \\ ... \\ \hat{x}_l\dot{x}_l-\hat{\omega}x_l
\end{bmatrix}$$ Dabei wurde $n^Tx$ wieder auf die andere Seite geschoben
um etwaige Polstellen zu vermeiden, welche die *Least-Squares-Lösung*
stark beeinträchtigen würden. Außerdem gilt, im Gegensatz zu @robust_of,
noch zu beachten, dass die so berechnete Geschwindigkeit im koinzidenten
Kamera Frame ausgedrückt ist. Hierbei handelt es sich ein
Koordinatensystem, dass sich zu jedem Zeitpunkt an der Position der
Kamera befindet, aber starr ist, so dass eine Geschwindigkeit definiert
werden kann. Für die Geschwindigkeit im *Flightcontroller* koinzidenten
System muss einerseits die Orientierung der SUAV und andererseits die
transversale Geschwindigkeitskomponente berücksichtigt werden, die eine
Folge der Translation $T$ zwischen Controller und Kamera ist. Für eine
nichtrotierte Kamera gilt:

$$\label{eq:tilde-v}
    \tilde{v}=v-\hat{\omega}T=A^+B-\hat{\omega}T$$

### Fehlerberechnung

Es folgt eine ausführliche Fehleranalyse des Ansatzes, da diese in
@robust_of nicht vorgenommen wurde und wertvolle Informationen über die
Güte liefern kann. Bei der Quantifizierung des Fehlers sollte man sich
zunächst klar machen, welche Arten von Fehlern in einem solchen
Verfahren auftreten können.\
\
Unter Annahme eines normalverteilten Rauschens des Eingangs, ist die
intuitive Annahme, dass das Ausgangsrauschen ebenfalls um den korrekten
Wert rauscht. Dies ist jedoch nur bei linearen Systemen der Fall. Zur
Illustrierung stelle man sich eine normalverteilte Zufallsvariable $P$
vor. Während $E(P)=0$ gilt, ist $E(P^2)\neq 0$ da $P^2$ nur positive
Werte annehmen kann.\
\
Die Fehler des hier vorgestellten Verfahrens verhalten sich linear, mit
Ausnahme des Fehlers in $x_i$. Hier kann es zu systematischen Fehlern
kommen die vorher bestimmt werden sollen, da sie so möglicherweise
herausgerechnet werden können. Eine traditionelle Störungsanalyse eines
LGS, wie sie in der Numerik häufig angewendet wird, ist hier ungeeignet,
da sie nicht zwischen systematischen Fehlern und Rauschen unterscheiden
kann. Aufgrund der interessanten Einsichten, die diese dennoch liefert,
ist sie in Kapitel \[num-fehler\] durchgeführt.\
\
Hier betrachtet man stattdessen ein lediglich in $x_i$ gestörtes System
und die einzelnen Messpunkte als stochastischen Prozess, wobei jede
Messung eine Lösung $v$ berechnet. Es stellt sich die Frage, weshalb
dies eine sinvolle Annahme ist. Modelliert man $x$ sowie $\Delta x$ als
Zufallsvariable, so lässt sich folgende Gleichung aufstellen:
$$v=\hat{x}^+\frac{d}{n^Tx}\hat{x}(\dot{x}-\hat{\omega}x)$$ Wobei es
sich bei $\hat{x}^+$ um das sogenannte Pseudo- oder
Moore-Penrose-inverse handelt.Es gilt
$A^+=(A^TA)^{-1}A^T ~ \forall A \in \mathbb{R}^{n\times n}$ Mit Hilfe
von (\[eq:x-dot\]) lässt sich $\dot{x}$ ebenfalls durch $x$ ausdrücken.
Die gemessenen Punkte und ihren Fluss kann man nun als Stichproben $x_i$
betrachten. Um aus Stichproben Aussagen über statistische Größen zu
erlangen bedient man sich einer sogenannten stochastischen
Schätzfunktion. Ein Beispiel eines solchen Schätzers, ist die sogenannte
*Least-Squares Methode*:
$$v= \min_v\sum_{i=1}^k\Vert v-\hat{x}^+\frac{d}{n^Tx}\hat{x}(\dot{x}-\hat{\omega}x)\|_2^2.$$
Da die Lösung eines überbestimmten LGS über die Pseudoinverse den
quadratischen Fehler minimiert, ist der Erwartungswert des Schätzers
äquivalent zum Lösen des LGS aus (\[eq:15\]). Das bedeutet, dass der
systematische Fehler sich über den stochastischen Prozess bestimmen
lässt. Betrachtet man nun das gestörte System mit gestörtem Ausgang
$v+\Delta v$, so findet man:
$$n^T(x+\Delta x)(\hat{x}+\Delta\hat{x})(v+\Delta v)=d(\hat{x}+\Delta\hat{x})(\dot{x}-\hat{\omega}(x+\Delta x)).$$
Auflösen nach $\Delta v$ führt auf:
$$\Delta v= (\hat{x}+\Delta\hat{x})^+(\frac{d}{n^T(x+\Delta x)}\Delta\hat{x}(\dot{x}-\hat{\omega}(x+\Delta x))-\hat{x}\hat{\omega}\Delta x-\Delta\hat{x}v)$$
Unter Zuhilfenahme von (\[eq:x-dot\]) lässt sich $\dot{x}$ eliminieren
und man erhält: $$\scriptstyle
    \Delta v= (\hat{x}+\Delta\hat{x})^+\biggl(\frac{d}{n^T(x+\Delta x)}\Delta\hat{x}((v-v_zx)\frac{n^Tx}{d}+\hat{\omega}x-(\hat{\omega}x)_zx-\hat{\omega}(x+\Delta x))-\hat{x}\hat{\omega}\Delta x-\Delta\hat{x}v\biggr).$$

Das Pseudoinverse einer mit dem Kreuzprodukt assoziierten Matrix
$\hat{A}$ ist $\hat{A}^+=-\frac{\hat{A}}{\Vert A\|_2^2}$. Damit gilt für
die Fehlerrechnung: $$\scriptstyle
    \Delta v= -\frac{\hat{x}+\Delta\hat{x}}{\Vert \hat{x}+\Delta \hat{x}\|_2^2}\biggl(\frac{d}{n^T(x+\Delta x)}\Delta\hat{x}((v-v_zx)\frac{n^Tx}{d}+\hat{\omega}x-(\hat{\omega}x)_zx-\hat{\omega}(x+\Delta x))-\hat{x}\hat{\omega}\Delta x-\Delta\hat{x}v\biggr).$$
Diese unhandliche Formel lässt sich in zwei Teile spalten: einen von
$\omega$ abhängigen und einen von $v$ abhängigen. Für ersteren gilt:

$$\Delta v_\omega = \frac{d}{n^Tx\Vert x+\Delta x\|_2^2} (\hat{x}+\Delta \hat{x})(\Delta\hat{x}x(\hat{\omega}x)_z+\hat{\omega}\Delta x+\Hat{x}\hat{\omega}\Delta x)$$

Ausmultiplizieren führt auf: $$    \begin{split}
        \Delta v_\omega= \frac{d}{n^Tx\Vert x+\Delta x\|_2^2} (&\hat{x}\Delta\hat{x}x(\hat{\omega}x)_z+\Delta\hat{x}\Delta\hat{x}x(\hat{\omega}x)_z+\hat{x}\hat{\omega}\Delta x+\\
        &\Delta\hat{x}\hat{\omega}\Delta x+\hat{x}\hat{x}\hat{\omega}\Delta x+\Delta\hat{x}\hat{x}\hat{\omega}\Delta x)
    \end{split}$$

Unter Zuhilfenahme der Grassmann Identität und Wegstreichen von
orthogonalen Skalarprodukten lässt sich der Term mit den in Kapitel
\[erwartung\] zusammengefassten Regeln weiter vereinfachen und man
erhält für den gesamten Erwartungswert: $$\begin{split}
        E(\Delta v_\omega)=& d\biggl[E\biggl(\frac{(\hat{\omega}x)_z\Delta x x^Tx}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) -E\biggl(\frac{(\hat{\omega}x)_zx\Delta x^Tx}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) \\
        &+E\biggl(\frac{(\hat{\omega}x)_z\Delta x\Delta x^Tx}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) -E\biggl(\frac{(\hat{\omega}x)_zx\Delta x^T\Delta x}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) \\
        &+E\biggl( \frac{\hat{\omega}x^T\Delta x}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) -E\biggl(\frac{\Delta x x^T\omega}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) \\ 
        &+E\biggl( \frac{\hat{\omega}\Delta x^T\Delta x}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) -E\biggl(\frac{\Delta x \Delta x^T\omega}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) \\
        &+E\biggl(\frac{xx^T\hat{\omega}\Delta x}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) -E\biggl(\frac{\hat{\omega}\Delta xx^Tx}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) \\
        & -E\biggl(\frac{\hat{\omega}\Delta x\Delta x^Tx}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) \biggr]
    \end{split}$$

Die einzelnen Erwartungswerte hängen nun von den spezifischen
Verteilungen ab. Generell führt der Bruch jedoch zu einer Pol- und damit
Unstetigkeitsstelle, wodurch nach dem Fundamentalsatz der Analysis keine
geschlossene Form des Erwartungswert-integrals gefunden werden kann. In
einfachen Fällen ist es zumindest möglich, die Dynamik des System
abzuschätzen. Vereinfachend wird davon ausgegangen, dass der Messfehler
$\Delta x$ normalverteilt ist mit der Standardabweichung $\sigma$ und
dem Erwartungswert $0$. Des Weiteren sei $x$ achsensymmetrisch bezüglich
der Nullstelle verteilt in x und y. Zusätzlich sei der Normalvektor
parallel zur Z-Achse. Es werden zuerst Summanden, die nur ein $x$ im
Zähler enthalten betrachtet (hier beispielhaft
$\frac{x_y\Delta x_x}{n^Tx\Vert x+\Delta x\|_2^2}\omega_x$).

$$E\biggl(\frac{x_{y} \Delta x_{x}}{n^Tx\Vert x+\Delta x\|_2^2}\biggr) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty}    \frac{x_{y} \Delta x_{x}}{\Vert x+\Delta x\|_2^2}\frac{\exp \left( - \frac { x ^ { 2 } } { 2 \sigma } \right) } { \sqrt { 2 \pi \sigma } }  d\Delta x dx$$

Mithilfe der Dreiecksungleichung lässt sich eine Minorante und Majorante
für das Integral finden: $$\begin{split}
        &\int_{-\infty}^{\infty}\int_{-\infty}^{\infty}    \frac{x_{y} \Delta x_{x}}{\Vert x \|^2_2+\Vert\Delta x\|^2_2}\frac{\exp \left( - \frac { x ^ { 2 } } { 2 \sigma } \right) } { \sqrt { 2 \pi \sigma } }   d\Delta x_x dx_y \\
        \leq&  \int_{-\infty}^{\infty}\int_{-\infty}^{\infty}    \frac{x_{y} \Delta x_{x}}{\Vert x+\Delta x\|_2^2} \frac{\exp \left( - \frac { x ^ { 2 } } { 2 \sigma } \right) } { \sqrt { 2 \pi \sigma } }  d\Delta x_y dx_x \\ \leq & \int_{-\infty}^{\infty}\int_{-\infty}^{\infty}    \frac{x_{y} \Delta x_{x}}{\Vert x \|^2_2-\Vert\Delta x\|^2_2}\frac{\exp \left( - \frac { x ^ { 2 } } { 2 \sigma } \right) } { \sqrt { 2 \pi \sigma } }  d\Delta x_y dx_x
    \end{split}$$ Sowohl die Majorante, als auch die Minorante sind nun
in $\Delta x_y$ und $x_x$ um die y Achse symmetrische Funktionen, d.h.
es gilt $f(-x)=-f(x)$. Das Integral über eine derartige symmetrische
Funktion ist gleich null. Da sowohl Minorante als auch Majorante null
sind, ist die Funktion selbst null. Analog lässt sich ableiten, dass
jeder Erwartungswert mit einem einzigen
$x_x,x_y,x_z,\Delta x_x,\Delta x_y,\Delta x_z$ unter den getroffenen
Annahmen gleich null ist. Wird zusätzlich angenommen, dass sich das
Problem symmetrisch in $x_x$ und $x_y$ verhält, erhält man
vereinfachend:
$$E(\Delta v_\omega)=d\biggl[ E\biggl(\frac{x_x^2\Delta x_x^2}{\Vert x+\Delta x\|_2^2}\biggr)-E\biggl(\frac{\Delta x_x^2}{\Vert x+\Delta x\|_2^2}\biggr)\biggr]\begin{pmatrix} \omega_y\\ -\omega_x\\0\end{pmatrix}.$$

Analog lässt sich auch der von $v$ abhängige Teil bestimmen:
$$\Delta v_v=\frac{-(\hat{x}+\Delta\hat{x})}{\Vert x+\Delta x\|_2^2}\biggl(\biggl[\frac{n^Tx}{n^T(x+\Delta x)}-1\biggr]\Delta\hat{x}v -\frac{n^Tx}{n^T(x+\Delta x)}v_zx\biggr).$$
Daraus kann wieder der Erwartungswert berechnet werden und nach
Ausmultiplizieren und Trennen der Summanden folgt:

$$\begin{split}
        E(\Delta v_v)&=E\biggl( \frac{n^T}{n^T(x+\Delta x)}\frac{\Delta xx^Tv}{\Vert x+\Delta x\|_2^2}\biggr)-E\biggl(\frac{\Delta xx^Tv}{\Vert x+\Delta x\|_2^2}\biggr)\\
        &-E\biggl(\frac{n^Tx}{n^T(x+\Delta x)}\frac{vx^T\Delta x}{\Vert x+\Delta x\|_2^2}\biggr)+E\biggl(\frac{vx^T\Delta x}{\Vert x+\Delta x\|_2^2}\biggr)\\
        &+E\biggl(\frac{n^Tx}{n^T(x+\Delta x)}\frac{\Delta x\Delta x^Tv}{\Vert x+\Delta x\|_2^2}\biggr)-E\biggl(\frac{\Delta x\Delta x^T v}{\Vert x+\Delta x\|_2^2}\biggr)\\
        &-E\biggl(\frac{n^Tx}{n^T(x+\Delta x)}\frac{v\Delta x^T\Delta x}{\Vert x+\Delta x\|_2^2}\biggr)+E\biggl(\frac{v\Delta x\Delta x}{\Vert x+\Delta x\|_2^2}\biggr)\\
        &-E\biggr(\frac{n^Tx}{n^T(x+\Delta x)}v_z\hat{x}x\biggr)-E\biggr(\frac{n^Tx}{n^T(x+\Delta x)}v_z\Delta\hat{x}x\biggr)
    \end{split}$$

Unter den oben genannten Annahmen über die Verteilungen gilt hier
vereinfachend:
$$E(\Delta v_v)=E\biggl(\frac{\Delta x_x^2}{\Vert x+\Delta x\|_2^2}\biggr)\begin{pmatrix}0\\0\\-2v_z\end{pmatrix}$$
Und damit insgesamt: $$\label{eq:sys_spez}
    E(\Delta v)=E\biggl(\frac{\Delta x_x^2}{\Vert x+\Delta x\|_2^2}\biggr)\begin{pmatrix} -d\omega_y\\d\omega_x\\-2v_z\end{pmatrix}+E\biggl(\frac{x_x^2\Delta x_x^2}{\Vert x+\Delta x\|_2^2}\biggr) \begin{pmatrix}d\omega_y\\-d\omega_x\\0\end{pmatrix}$$
Dies ist natürlich ein besonders einfacher Spezialfall. Vor allem die
Annahme, dass $E(x_x)$ und $E(x_y)$ verschwindet, ist in der Regel nicht
erfüllt, da je nach Bild keine Rücksicht auf eine optimale
Positionierung der Punkte genommen werden kann.\
\
Dennoch ist es selbst hier nicht möglich, die Erwartungswerte analytisch
zu bestimmen, da die Funktionen aufgrund der Polstellen keine
Stammfunktionen haben. Es folgt, dass der systematische Fehler nicht in
Realzeit korrigiert werden kann, obwohl seine Dynamik beschreibbar ist.
Um den Fehler zumindest nach oben abschätzen zu können, folgt hier noch
eine numerische Störungsanalyse.

### Klassische Numerische Störungsanalyse {#num-fehler}

Beim Quantifizieren des Fehlers dieses Verfahrens, muss beachtet werden,
dass hier nicht nur der Messfehler eine Rolle spielt, sondern auch die
Lösung des LGS einen Fehler hinzufügt, welcher selbst bei perfekten
Messungen auftreten würde. Man betrachte hierzu das gestörte LGS:
$$\label{eq16}
    (A+\Delta A)(v+\Delta v) = B + \Delta B$$ Wobei der jeweilige Fehler
mit $\Delta$ bezeichnet wird. Es gilt dim($\Delta A$)=dim($A$),
dim($\Delta v$)=dim($v$) und dim($\Delta B$)=dim($B$). Ein Umformen nach
$\Delta v$ führt auf: $$\label{eq:del-lgs}
    \Delta v = (A+\Delta A)^+(B+\Delta B -(A+\Delta A)v))$$

Der zweite Beitrag lässt sich dabei als negatives Residuum
$R=B+\Delta B -(A+\Delta A)v) $ des LGS unter Einsetzen der korrekten
Lösung verstehen. Entsprechend folgt die triviale Aussage, dass der
Fehler der Geschwindigkeit verschwindet, wenn das Residuum gegenüber der
korrekten Lösung verschwindet.\
\
Es lässt sich aber noch ein wenig mehr herauslesen, denn $Av-B$ ist das
Residuum des ungestörten LGS. Es folgt, dass dieses Residuum nicht null
sein sollte, sondern in der Größenordnung des Fehlers ist. Insgesamt
fällt es aber schwer, die Form von $R$ zu quantifizieren, da nur die
Beträge von $\Delta A$ und $\Delta B$ abgeschätzt werden können.\
\
Dementsprechend wird hier die Norm des Fehlers betrachtet. Unter
Verwendung der mit der Euklidischen Norm verträglichen Spektralnorm
(siehe Anhang \[an:singval\]), gilt:
$$\Vert \Delta v\|_2=\Vert(A+\Delta A)^+\|_2\Vert B+\Delta B-(A+\Delta A)v\|_2.$$

$\Vert(A+\Delta A)^+\|_2$ entspricht dabei gerade
$[\sigma_\textnormal{min}(A+\Delta A)]^{-1}$, wobei
$\sigma_\textnormal{min}$ der kleinste Singulärwert der Matrix ist (für
eine Herleitung siehe Anhang \[an:singval\] ). Entsprechend erhält man:
$$\Vert\Delta v\|_2 \leq \frac{\Vert B+\Delta B-(A+\Delta A)v\|_2}{\sigma_\textnormal{min}(A+\Delta A)}$$
Dabei sind $B+\Delta B$ sowie $A+\Delta A$ direkt messbar. Diese
Abschätzung erleichtert zwar die Betrachtung des Fehlers massiv, man
sollte jedoch vorsichtig sein, denn durch die obige Abschätzung
vergrößert sich der numerische Fehler mit der Anzahl der betrachteten
Features, während er sich im Falle einer normalen *Least-Squares Lösung*
verkleinern sollte. Wie problematisch dieses Phänomen ist, wird in
Kapitel \[sec:sim\]  simulativ betrachtet.\
\
Interessant sind Aussagen über die Dynamik des Fehlers, also sein
Verhalten unter beliebigen Geschwindigkeiten. Hierzu ist es sinnvoll die
Darstellung so zu ändern, dass der Einfluss von $\omega$ direkt
beobachtet werden kann. Dazu wird hier in einer Abschätzung jedes
Feature einzeln betrachtet. Es gilt dabei: $$\small
    \Delta v_i =\Vert (\hat{x}_i+\Delta\hat{x}_i)[(d+\Delta d)(\dot{x}_i+\Delta\dot{x}_i+(\hat{x}_i+\Delta\hat{x}_i)(\omega+\Delta\omega))-(n+\Delta n)^T(x_i+\Delta x_i)v]\|_2.$$
Es ist außerdem zu erwähnen, dass nur Fehler 1. Ordnung beachtet werden,
da höhere Ordnungen bei einem Grundfehler der Größenordnung $10^{-3}$
tausendmal kleiner sind (siehe Kapitel \[Hardware\]). Außerdem kann nun
$\dot{x}_i$ mit (\[eq:x-dot\]) eliminiert werden, wodurch sich folgender
Fehler ergibt: $$\begin{split}
        &\Vert (\hat{x}_i+\Delta \hat{x}_i)[\Delta d((v-e_z^Tvx_i)\frac{n^Tx_i}{d}-\hat{x}_i\omega+e_z^T\hat{x}_i\omega x_i+\hat{x}_i\omega)\\
        &+d((v-e_z^Tvx_i)\frac{n^Tx_i}{d}-\hat{x}_i\omega+e_z^T\hat{x}_i\omega x_i +\Delta\dot{x}_i+\hat{x}_i\omega+\Delta\hat{x}_i\omega \hat{x}_i\Delta\omega)\\
        &-n^Tx_iv-\Delta n^Tx_iv-n^T\Delta x_iv]\|_2
    \end{split}$$ Da $\hat{a}a=a\times a= 0 \forall a\in R^3$, lassen
sich einige Terme streichen.\
Insgesamt folgt nach dem Kürzen $$\label{eq:err_approx}
    \Vert \hat{x}[(\frac{\Delta d}{d}n^Tx_i-\Delta n^Tx_i-n^T\Delta x_i)v+d(\Delta \dot{x}_i+ \Delta\hat{x}_i\omega+\hat{x}_i\Delta\omega+\Delta x_i)]\|_2.$$
Der Fehler lässt sich nun in drei Teile Aufteilen: einen von $v$
abhängigen, einen von $\omega$ abhängigen und einen dynamikunabhängigen.
Des Weiteren fällt auf, dass der durch die Drehgeschwindigkeit
hervorgerufene Fehler unabhängig von der Orientierung ist. Die
statistische Betrachtung impliziert aber genau das Gegenteil. Sie
impliziert, dass der lineare Geschwindigkeitsanteil unabhängig ist. Es
stellt sich die Frage, wie das zusammen passt? Die Erklärung ist, dass
der Fehler durch den minimalen Singulärwert der Matrix $A+\Delta A$
geteilt wird. Dort findet sich ein $n^Tx_i$, was genau den Unterschied
erklärt.

Vorfilterung valider Punkte {#stat_metrik}
---------------------------

Das oben vorgestellte Verfahren arbeitet unter der Annahme, dass sich
alle Punkte in einer Ebene befinden und ihre Eigenbewegung nur durch die
Bewegung der Drohne induziert wird. Für ein vorgegebenes Feature ist
aber nicht von vorneherein klar, ob es diese Annahmen erfüllt. In der
folgenden Grafik sind einige der Probleme dargestellt.

![Hochhäuserschlucht mit zum Boden parallele Ebenen<span
data-label="fig:sky"></span>](skyscraper_an)

In Dunkelrot sind hier bewegte Strukturen eingezeichnet, deren Bewegung
nicht alleine aus der Bewegung der SUAV resultiert. Die Lila
eingezeichneten Strukturen sind Spiegelungen, deren Bewegung nicht
direkt mit der Bewegung der Drohne korrespondiert. Außerdem sind im Bild
mehrere Ebenen zu sehen, wobei die Höhenmessung nur für eine dieser
Ebenen gilt. Die Betrachtung der anderen Ebenen verfälscht das LGS
folglich. Wie bereits in der numerischen Fehlerrechnung gesehen wrude,
ist die Minimierung des Residuums ein gutes Maß für Fehlerminimierung
und wird daher auch von @robust_of verwendet. Dieses Residuum wird dabei
für jedes Feature einzeln berechnet: $$\label{eq_r}
    R_i=\hat{x}_iv_k-\hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\frac{d}{n^Tx}.$$

Damit diese Aussortierung jedoch funktioniert, muss es eine dominante
Ebene im Bild geben, sodass alle nicht zu dieser Ebene zugehörigen
Punkte identifiziert werden können. Wie in Abbildung \[fig:sky\] zu
sehen ist, muss dies jedoch nicht unbedingt der Realität entsprechen.
Mithilfe der Beschleunigungsmessungen aus einer IMU kann dieses Problem
behoben werden:\
\
Unter der Annahme, dass die optische Stützung häufig genug erfolgt,
sollte es möglich sein, die driftbehaftete Geschwindigkeit zu nutzen, um
zumindest eine Vorahnung $\bar{v}_k$ zu erhalten. Damit lässt sich nun
eine andere Art Residuum bestimmen. $$\label{eq:barr}
    \bar{R}_i=\hat{x}_i(\bar{v}_k-\hat{\omega} T)-\hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\frac{d}{n^Tx}$$
Dieser Vektor wird nur dann Null, wenn:
$$\hat{x}_i(\bar{v}_k-\hat{\omega} T)=\hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\frac{d}{n^Tx}$$
gilt. Für die Kategorisierung der Punkte wird eine Metrik gesucht,
welche eine scharfe Unterscheidung zwischen korrekten und inkorrekten
Werten ermöglicht. Die Wahl einer optimalen Metrik ist allerdings ein
separates Problem, welches in dieser Arbeit nicht behandelt werden soll.
Einige Beispielmetriken sind in @distance aufgeführt.\
Eine Möglichkeit, eine Metrik zu finden, ist über die Verwendung einer
Norm oder eines Skalarproduktes. In @on_board_vel nutzen die Autoren die
euklidische Distanzmetrik um $\Vert R\|_2$ zu berechnen, analog kann
hier $\Vert \bar{R}\|_2$ berechnet werden. Der inhärente Nachteil dieser
Metrik ist jedoch, dass sie nicht zwischen Punkten anderer Ebenen oder
bewegten bzw. gespiegelten Punkten unterscheiden kann.\
\
Dies ist für eine simple Aussortierung zwar nicht nötig, hat aber
praktische Vorteile. Wie einfach einzusehen ist, ist das suchen neuer
Punkte deutlich langsamer, als das verfolgen bekannter Punkte (siehe
\[raspberry\_pi\]). Überfliegt die SUAV eine Ebene und stößt auf eine
andere, muss sie sich im herkömmlichen Fall sofort neue Punkte suchen.\
\
Können parallele Ebenen jedoch separat getrackt werden, so ist es
möglich, einfach mit einer weiteren Untermenge an Punkten
weiterzurechnen. Folglich lässt sich hoher Rechenaufwand bei
Ebenenwechsel gegen leicht erhöhten Rechenaufwand bei einem Flug über
eine Ebene eintauschen.\
\
Daneben ist es sogar möglich, so den Höhenunterschied zwischen mehreren
Ebenen zu bestimmen, um sich dieser zur Geschwindigkeitsbestimmung zu
bedienen, wenn die momentan überflogene Ebene keine geeigneten Features
besitzt.\
\
Zur Aussortierung sich selbst bewegender sowie gespiegelter Features
lässt sich der Winkel zwischen $ \hat{x}_i(\bar{v}_k-\hat{\omega} T)$
und $\hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\frac{d}{n^Tx}$ betrachten.
Beide Vektoren sollten antiparallel sein; eine Bedingung, die für jede
beliebige Ebene gilt, da diese sich nur in $d$ unterscheiden.
Mathematisch lässt sich dies über ein normiertes Skalarprodukt
beschreiben, welches in @distance Kosinusähnlichkeit (*Cosine
Similarity*) genannt wird:
$$\frac{ \hat{x}_i(\bar{v}_k-\hat{\omega} T)\cdot\hat{x}_i(\dot{x}_i-\hat{\omega}x_i)}{\Vert  \hat{x}_i(\bar{v}_k-\hat{\omega} T)\|_2\Vert \hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\|_2} \overset{!}{=} -1$$

Nach der Aussortierung der bewegten Punkte bleibt jetzt noch die
Gruppierung der Features in Ebenen. Dabei gilt es auch zu beachten, dass
sich im Bild auch Einzelfeatures befinden können, welche nicht Teil
einer Ebene sind und ebenfalls aussortiert werden sollten. Bis jetzt
wurde der Winkel betrachtet, nun wird sich dem Längenunterschied
$ |\Vert  \hat{x}_i(\bar{v}_k-\hat{\omega} T)\|_2-\Vert \hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\frac{d}{n^Tx}\|_2|$
zugewandt. Punkte der korrekten Ebene minimieren diesen Abstand, wobei
für $d$ gilt: $$\label{eq:dist}
    d=\frac{\Vert  \hat{x}_i(\bar{v}_k-\hat{\omega} T)\|_2}{\Vert \hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\|_2}n^Tx$$
Um parallele Ebenen zu finden, werden statistische Methoden bemüht. Die
Annahme ist, dass die Distanzen $d$ jeder Ebene normalverteilt sind und
der Höhenunterschied zwischen Ebenen größer als ihre Standardabweichung
ist. So lässt sich das Problem umformulieren in die Suche von
Normalverteilungen in einer verrauschten Statistik.

![Schematische Darstellung einer verrauschten Statistik mit 3
Gaußverteilungen](noisy_stat.png){width="\textwidth"}

Der erste Schritt ist das Aufteilen der Distanzen in potentielle
Intervalle. Hierzu werden die mit (\[eq:dist\]) bestimmten Distanzen
sortiert und die Differenz gegenüber dem Nachbar gebildet. Die Teilung
des Intervalls erfolgt nun zwischen allen Elementen, deren Abstand
größer ist, als die erwartete Standardabweichung einer einzelnen Ebene.
Dies ist eine sehr konservative Schranke, die der potentiell kleinen
Statistik pro Ebene geschuldet ist.\
\
Für jedes Intervall muss nun festgestellt werden, ob es sich um eine
Gaußverteilung handelt, oder nicht. Hierzu werden verschiedene
statistische Momente verwendet:

$$\label{eq:moment}
    \begin{split}
        \textnormal{Mittelwert}&:=  m_1=  \frac{1}{n}\sum_{i=1}^n d_i\\
        \textnormal{Varianz}&:=m_2=  \frac{1}{n}\sum_{i=1}^n (d_i-m_1)^2\\
        \textnormal{Schiefe}&:= m_3=  \frac{1}{n}\sum_{i=1}^n \biggl(\frac{d_i-m_1}{m_2}\biggr)^3\\
        \textnormal{Wölbung} &:=m_4=  \frac{1}{n}\sum_{i=1}^n \biggl(\frac{d_i-m_1}{m_2}\biggr)^4\\
    \end{split}$$

Von einer Gaußverteilung wird dabei erwartet, dass die Varianz der in
der Fehlerrechnung vorhergesagten entspricht und dass sich der
Mittelwert in der Mitte des Intervalls befindet, da die Verteilung
symmetrisch ist. Die Schiefe ist entsprechend 0. Die Wölbung wiederum
ist 3 @kurtosis (und damit ist die sogenannte kurtosis := Wölbung -3
gleich Null). Zusammenfassend wird folgendes erwartet:

$$\label{eq:moment}
    \begin{split}
        m_1&=  \frac{d_\textnormal{max}-d_\textnormal{min}}{2}\\
        m_2&=  \sigma\\
        m_3&=  0\\
         m_4&=  3\\
    \end{split}$$

Die Nützlichkeit dieser Kriterien hängt einerseits vom Messfehler der
Höhe, anderseits von der Stärke der Statistik ab. Zunächst sollte man
sich dabei klar machen, welche Arten an Intervallen auftreten:

1.  Das Intervall enthält nur Rauschen

2.  Das Intervall enthält eine Gaußfunktion (mit Rauschen)

3.  Das Intervall enthält mehrere Gaußfunktionen (mit Rauschen).

Der erste Fall ist zwar genauso symmetrisch wie eine perfekte
Gaußverteilung, er unterscheidet sich allerdings in seiner Varianz und
Wölbung.\
\
Der zweite Fall besitzt zwar dieselbe Schiefe, durch den angehängten
Fortsatz befindet sich der Mittelwert jedoch nicht in der Mitte des
Intervalls. Da auch die Wölbung näherungsweise übereinstimmen sollte,
ist es so möglich den zweiten Fall zu identifizieren.\
\
Der dritte Fall ist insofern besonders, als das er je nach Anzahl der
Gaußfunktionen in mehreren Formen auftritt. Allgemein ist seine Varianz
allerdings zu groß.\
\
Es wird hier nicht weiter versucht ein Intervall mit mehreren
Gaußverteilungen in einzelne aufzuteilen. Wäre eine rechnerische
einfache Methode bekannt, so würde diese hier bereits zur
Identifizierung der Intervalle verwendet werden.\
\
In Abbildung \[fig-mas\] ist im Folgenden das Verhalten der
verschiedenen Maße simuliert. Dabei werden drei Verteilungen betrachtet,
eine Gaußverteilung mit $\sigma=1$ und $\mu=0$, eine doppelte
Gaußverteilung wobei sich der zweiten Peak bei $\mu =2$ befindet, sowie
gleichverteiltes Rauschen auf dem Intervall \[-2,2\]. Diese werden
jeweils bei verschiedener Samplegröße verglichen, die Simulation jeder
Größe wird dabei hundert Mal durchgeführt um einen Mittelwert und eine
Standardabweichung bestimmen zu können.\

<span>0.4</span> ![ Vergleich der statistischen Maße zur Sortierung<span
data-label="fig-mas"></span>](mean.png "fig:"){width="\textwidth"}

<span>0.4</span> ![ Vergleich der statistischen Maße zur Sortierung<span
data-label="fig-mas"></span>](varianz.png "fig:"){width="\textwidth"}

<span>0.4</span> ![ Vergleich der statistischen Maße zur Sortierung<span
data-label="fig-mas"></span>](kurtosis.png "fig:"){width="\textwidth"}

Es bestätigen sich hier die oberen Aussagen über die Einzelverteilungen
und gleichzeitig lässt sich eine Mindestanzahl an Punkten pro Ebene
ablesen, welche für eine Unterscheidung jenseits einer
Standardabweichung nötig sind. In (c) kann man dabei ablesen, dass ab 40
Features zwischen Rauschen und gaußartiger Verteilung unterschieden
werden kann. An (a) wiederum erkennt man, dass bereits ab 20 Features
zwischen Fall zwei und drei unterschieden werden kann.\
\
Diese Größen sind für den endgültigen Algorithmus natürlich nicht
aussagekräftig, da die Unterscheidungsfähigkeit von der
Standardabweichung der Gaußkurven sowie der Breite des Rauschens
abhängt, illustrieren aber, dass eine Unterscheidung anhand dieser
Größen prinzipiell möglich ist.

Implementierung
===============

Hardware {#Hardware}
--------

\[b\]<span>0.49</span>
![SUAV](uav_seite.jpeg "fig:"){width="\textwidth"}

\[b\]<span>0.49</span>
![SUAV](uav_vorne.jpeg "fig:"){width="\textwidth"}

![SUAV](uav_skizze.png){width="80.00000%"}

Ein weiterer Bestandteil dieser Arbeit ist der Aufbau einer geeigneten
*Hardwareplattform*. Hierfür wird ein eigener Hexacopter aufgebaut,
wobei bei der Spezifikation nicht nur auf die Anforderungen dieser
Arbeit, sondern auch zukünftiger Lehrstuhltätigkeiten geachtet wird. Der
genaue Aufbau der SUAV, so wie die zugehörige, eigens geschriebene
Bedienungsanleitung ist im Kapitel \[bauteile\] zu finden.\
\
Relevant und Gegenstand der Arbeit ist vor allem die
Sensorspezifikation, sowie die Recheneigenschaften des flugbegleitenden
Raspberry Pi. In dieser Arbeit wird angenommen, dass Orientierung,
Beschleunigung und Winkelgeschwindigkeit bekannt sind. Diese Größen
werden über das RobotOperatingSystem (ROS) aus dem *Flightcontroller*
ausgelesen. Bei diesem handelt es sich, wie im Anhang \[bauteile\]
beschrieben, um einen Pixhawk 2.1 Cube, welcher aufgrund seiner
Spezifikationen ausgewählt wird @pixhawk. Eine Rolle spielte auch, dass
die zugrundeliegende Software Open Source ist und sich deshalb eine
große Community gebildet hat. Dies macht es möglich, softwareseitige
Probleme schnell und effizient zu lösen.\
\
Für die vom Pixhawk gelieferten Werte ist zu beachten, dass sie mit dem
internen *Extendet Kalman Filter* (EKF) geschätzt werden @ex_kalman. Es
wäre hier nicht korrekt, die Messgenauigkeit des Sensors als Fehler des
Systems anzugeben, sondern die vom Kalmanfilter gelieferte Ungenauigkeit
der Schätzung (auch *believe* genannt).\
\
Die ausgegebenen Fehler scheinen allerdings an einigen Stellen nicht
glaubwürdig und sind entweder viel zu groß oder zu klein. Aus diesem
Grund werden sie experimentell überprüft.

#### Orientierungs- und Winkelgeschwindigkeitsfehler

![Aufbau: Messung des Normalvektor- und
Wineklgeschwindigkeitsfehlers](exp_setup_normal_err.png){width="\textwidth"}

Zu diesem Zweck wird die Drohne zunächst in eine aufrechte Lage gebracht
und Werte im Ruhezustand aufgenommen. Die Winkelgeschwindigkeit $\omega$
sollte dann Null und der Normalvektor $n$ parallel zur z Achse sein.

  Messgröße     Experimenteller Fehler   Theoretischer Fehler   Einheit
  ------------- ------------------------ ---------------------- -----------------
  $\Vert n\|$   0.00065                  1                      –
  $\omega$      0.00071                  1,2187                 $\frac{rad}{s}$

  : Fehlerbestimmung von Normalvektor und $\omega$<span
  data-label="tab:err"></span>

Es sollte erwähnt werden, dass der Fehler der Drehgeschwindigkeit im
dynamischen Flug vermutlich noch größer ist. Die Berechnung des
Normalvektors erfolgt über die vom Pixhawk ausgegebenen Quaternionen
$[q_w,~q_x,~q_y,~q_z]$ @Horn:87. Aus diesen wird die Rotationsmatrix $R$
berechnet
$$R := \begin{bmatrix} 1-2(q_y^2+q_z^2) & 2(q_xq_y-q_wq_z) & 2(q_wq_y+q_xq_z) \\ 2(q_xq_y+q_wq_z) & 1-2(q_x^2+q_z^2) & 2(yz-wx) \\ 2(q_xq_z-q_wq_y) & 2(q_wq_x+q_yq_z) & 1-2(q_x^2+q_y^2) \end{bmatrix},$$
welche dann mit dem Normalenvektor $e_z$ multipliziert wird um n zu
erhalten: $$n=Re_z$$ Die Ausgegebenen Qauternionen sind allerdings nicht
normiert, folglich ist die daraus berechnete Drehmatrix $R$ nicht
unitär. In der weiteren Berechnung muss der Normalvektor deshalb
normiert werden, was in den oben beschriebenen Fehler bereits
einfliest.\
\
Als nächstes sollte auf die optischen Daten eingegangen werden. Zur
Aufnahme wird das Raspberry Pi Camera Module 2 eingesetzt, da sich diese
besonders kompatibel zum Pi ist und keinen Autofokus besitzt, welcher
die Modellbeschreibung verkomplizieren würde. Die Kamera wird dabei
möglichst genau parallel zur der IMU angebracht, um die In Kapitel
\[Geschwindigkeitsbestimmung\] getroffene Annahme einer reinen
Translation zu erfüllen. Besagte Translation wird zunächst mithilfe
eines Messschiebers auf
$((2.0 \pm 0.5)\text{e-}2, 0\pm 5\text{e-}3,(2.05\pm 0.05)\text{e-}1)^Tm$
bestimmt. In Kapitel \[camcal\] ist zusätzlich eine Methode detailliert
welche den Abstand präziser bestimmen sollte.\
\
Die hier verwendete Implementierung des Lucas Kanade Algorithmus aus
Kapitel \[lk\] gibt ebenfalls einen eigenen Fehler aus. Dieser
berücksichtigt die Ungenauigkeiten der Kamera so wie etwaige
Linseneffekte allerdings nicht.

#### Optischer Fehler

![Aufbau: Messung des Optischen
Fehlers](exp_setup_op_err.png){width="\textwidth"}

Um die ungenauigkeit der Kamera, sowie des Algorithmus selbst zu
überprüfen wird ein Schachbrett verwendet, dessen Features (also Ecken)
nun getracked werden Wird dieses nun parallel zur Bildebene verschoben,
so sollte sollten alle Verschiebungen der einzelnen Features gleich groß
sein. Aus der Abweichung der einzelnen Verschiebungen lässt sich so ein
mittlerer Fehler generieren. Die experimentellen Ergebnisse sind in der
folgenden Tabelle zusammengefasst:

  Messgröße          Experimenteller Fehler   Theoretischer Fehler   Einheit
  ------------------ ------------------------ ---------------------- ---------
  Feature Position   0.056                    1.3                    px

  : Fehler in der Feature Position<span data-label="tab:err2"></span>

Dies ist allerdings eine Vereinfachung, da Linsenfehler besipielsweise
am Rand des Bildes stärker sind, als in der Mitte.

#### Umrechnung von Pixeln auf Meter

![Aufbau: Messung der Umrechnung von Pixel auf
Meter](exp_setup_op_kali.png){width="\textwidth"}

Bis jetzt wurde hier immer in Pixeln gesprochen. In der Theorie erfolgt
die Umrechnung aber mit einem in Meter gemessenen Abstand $d$. Damit
diese Umrechnung korrekt ist, muss die Bildebene so skaliert sein, dass
jede Koordinate in der Bildebene , der eines Weltpunkts bei einem Meter
Entfernung entspricht. Dabei fließt hier sowohl die Größe der einzelnen
Pixel, als auch die Fokusslänge der Kamera ein. Ziel ist es also die
Skalierung zu finden.\
\
Hierzu wird die Kamera einem Meter vor einer Ebene angebracht und die
Ecken des Bildbereich vermessen. Es ergibt sich hier eine Breite von
(1,27 $\pm$ 0.01)cm und eine Höhe von (0.93 $\pm$ 0.01)cm. Dadurch lässt
sich der Fehler für jedes Pixel nun mit gaußscher Fehlerfortplanzung
berechnen, unter Verwendung des konservativeren theoretischen Fehlers
gilt: $\Delta \textnormal{feature}$= 0.000003558 m.

#### Fehler der Höhenmessung

Als Höhenmesser wird ein Maxbotix Sonar Sensor verwendet, welcher
speziell für den Indoor Einsatz gedacht ist und eine effektive
Reichweite von 0.2-7.5 Meter besitzt. Dies ist eine sinnvolle
Reichweite, da der Algorithmus bei geringeren Höhen präziser ist. Der
Sonarsensor wird vorallem aus praktikablen Gründen gewählt, da der
vorhandene Lidar Sensor defekt war und am Lehrstuhl bereits mehrere
Sonarsensoren zur Kollisionsvermeidung verwendet werden. Hier gilt zu
beachten, das die erhaltenen Höhe nicht der benötigten Höhe $d$ über dem
Boden entspricht. Im folgenden Modell wird ein idealisierter
Distanzsensor angenommen, der die real auftreten Sonareffekte ignoriert
(um diese verarbeiten müssten Filter verschiedener Art verwendet werden
@alex). Zuerst muss die tatsächliche Höhe $d_\textnormal{dist}$ im
Höhensensorkoordinatensystem aus der gemessenen Höhe
$d_\textnormal{meas}$ berechnet werden. Hierbei gilt es die Schräglage
des Sensors auszugleichen, dabei folgt:

$$d_{dist}=\cos{(\alpha)}d_{meas}= d_\textnormal{meas} e_3^T n .$$

Wobei $n$ der Normalvektor der betrachteten Ebene ist. Die Translation
$T_2$ zwischen Höhensensor und Kamera führt ebenfalls zu einem
Höhenunterschied welcher für die Umrechnung in das Koordinatensystem der
Kamera ausgeglichen werden muss:
$$d = d_{dist}-\Delta d = d_\textnormal{dist} - T_2^T n  = d_\textnormal{meas}(e_3-T_2)^Tn.$$

![Höhenbestimmung](dist_skizze.png){width="80.00000%"}

Der Fehler der Höhe setzt sich aus drei Komponenten zusammen, dem Fehler
der Orientierung, dem Fehler der Translation $T_2$ und dem Fehler der
Distanzmessung selbst. Nach gaußscher Fehlerfortpflanzung gilt:
$$\Delta d=\sqrt{(\Vert T_2\|^2+d_\textnormal{meas}^2)\Delta n^2+\Delta T_2^2 +(\Delta d_\textnormal{meas}n_z)^2}$$
Dem Datenblatt des Sensors kann eine Auflösung von 1 cm entnommen
werden. Hierbei muss beachtet werden, dass diese nicht der Genauigkeit
des Sensors entspricht. Der dominierende Fehler des Sensors,resultiert
aus der Form der Ultraschallkeule. Dies macht den Fehler der Messung
selbst abhängig von der Orientierung und Höhe der Drohne. Dieser
Fehlereinfluss wird hier zunächst ignoriert, da größere Schieflage zu
kleinerem $n_z$ führt und die Vereinfachung so zu keinem großen Verlust
an Genauigkeit führt. Der Maximale Fehler bei einer Höhe von 7.65 m ist
in der Tabelle \[tab:err3\] abzulesen.

  Messgröße   $\Delta d_{meas}$   $\Delta d$   Einheit
  ----------- ------------------- ------------ ---------
  Höhe        0.01                0.2          m

  : Fehler in der Distanzmessung<span data-label="tab:err3"></span>

Kalibrierung der Kamera {#camcal}
-----------------------

Für den hier vorgestellten Ansatz ist eine genaue Kenntnis der
Translation $T$ zwischen Kamera und IMU notwendig. Diese kann nur
näherungsweise gemessen werden, da hier der Abstand der virtuellen
Nullpunkte beider Systeme gemeint ist. Im Folgenden ist ein möglicher
Kalibrierungsalgorithmus vorgestellt, welcher jedoch nicht mehr
implementiert und getestet werden konnte. Wie in Abbildung \[fig:trans\]
zu sehen ist führt die Translation der Kamera der IMU gegenüber zu einer
zusätzlichen $\hat{\omega}$ abhängigen Geschwindigkeitskomponente.

![Translative Geschwindigkeitskomponente<span
data-label="fig:trans"></span>](trans_skizze.png){width="\textwidth"}

Die Bewegung von Punkten im Raum, ergibt sich nach (\[eq:cammv\]):
$$\dot{X}_\textnormal{Cam}=\hat{\omega}_\textnormal{Cam}X_\textnormal{Cam}+v_\textnormal{Cam}.$$
Da hier häufig zwischen Bezugssystemen gewechselt wird, wird das
Kamerakonzidente Bezugssystem mit Cam bezeichnet und das
Flightcontroller oder IMU koinzidente mit IMU. Die Winkelgeschwindigkeit
ist dabei für die Kamera und IMU gleich. Setzt man für
$v_\textnormal{Cam}$ die Geschwindigkeit der IMU ein, so erhält man:
$$\dot{X}_\textnormal{Cam}=\hat{\omega}_\textnormal{IMU}X_\textnormal{Cam}+v_\textnormal{IMU}+\hat{\omega}_\textnormal{IMU}T.$$
Unter Zuhilfenahme des Pseudoinversen lässt sich die Formel nach $T$
umformen::
$$T=\hat{\omega}^+_\textnormal{IMU}\biggl(\dot{X}_\textnormal{Cam}-\hat{\omega}_\textnormal{IMU}X_\textnormal{Cam}-v_\textnormal{IMU}\biggr)$$
$\hat{\omega}_\textnormal{IMU}$ wird dabei direkt von der IMU bestimmt,
$X_\textnormal{Cam}$ und $\dot{X}_\textnormal{Cam}$ erhält man über
Arucomarker @aruco1 @aruco2 aus dem Bild. Ein Arucomarker ist dabei ein
schwarzes Quadrat bekannter Abmessung, welcher über innere weiße
Quadrate eindeutig identifiziert werden kann (Siehe Abbildung
\[fig:aruco\]).\

![Beispiele für Arucomarker<span
data-label="fig:aruco"></span>](markers.jpg){width="50.00000%"}

\
Für die Bestimmung von $v_\textnormal{IMU}$ gibt es nun 2 Möglichkeiten:
Will man sein externes Equipment auf ein Minimum reduzieren, so misst
mann die Beschleunigung und bestimmt daraus die Geschwindigkeit, wobei
hier der IMU Drift zu Problem führen wird und die Genauigkeit
verringert. Besser ist es die Geschwindigkeit der IMU von außen zu
messen, wozu sich beispielsweise das im Lehrstuhl bereits vorhandene
Krypton System anbietet.\
\
Für eine gute Kalibrierung geht man wie folgt vor:

1.  Man rotiere die SUAV möglichst ruhig so über dem Marker, so das
    dieser die ganze Zeit im Bild ist

2.  logge
    $X_\textnormal{Cam}, \dot{X}_\textnormal{Cam},\hat{\omega}_\textnormal{IMU},v_\textnormal{IMU}$

3.  Bilde LGS $AT=B$ mit
    $A = [\hat{\omega}_{\textnormal{IMU}_i}]^T, B= [ \dot{X}_{\textnormal{Cam}_i}-\hat{\omega}_{\textnormal{IMU}_i}X_{\textnormal{Cam}_i}-v_{\textnormal{IMU}_i}]^T$

4.  löse LGS für *least squares* Lösung von T

Feature Detection
-----------------

Zunächst müssen Features generiert werden die anschließend getrackt
werden. Hierzu wird aus den in Kapitel \[stand\_der\_technik\]
dargelegten Gründen *Shi-Tomasi-Corner Detection* verwendet.
Implementiert wird der Algorithmus mithilfe der OpenCv Bibliothek unter
dem Befehl <span>`cv2.goodFeaturesToTrack()`</span>. Der Funktion können
mehrere Parameter übergeben werden.

1.  Die maximale Anzahl der zu finden Ecken.

2.  Die minimale Distanz zwischen den Ecken.

3.  Das minimal geforderte Shi-Tomasi Auswahlkriterium R
    (siehe (\[eq\_r\])).

4.  Eine Maske, welche das zu untersuchende Gebiet einschränkt.

5.  Die Blockgröße, für welche die partiellen Ableitungen berechnet
    werden (entspricht $w$ in (\[eq:quad\_dist\])).

Da, wie im Kapitel \[stat\_metrik\] gezeigt, die Kardinalität der
Statistik eine wichtige Rolle spielt, ist es wichtig eine möglichst
große Anzahl an Features zu betrachten. Die maximale Anzahl wird dabei
durch die Rechenleistung des Raspberry Pi beschränkt. Sie wird hier auf
30 Features gesetzt.\
\
Die minimale Distanz wird natürlich auch von der Featureanzahl
beeinflusst. Ist sie zu klein, kommt es zu starkem Clustering und viele
Ebenen werden nicht wahrgenommen (siehe Abbildung \[fig\_minDist\] (a)).
Ist sie wiederum zu groß, so können nicht genug Features im Bild
platziert werden (siehe Abbildung \[fig\_minDist\] (c)).\
\
Am Anfang der Stabilisierung ist es zunächst wichtig, alle Ebenen zu
identifizieren. Die minimale Distanz sollte folglich so gewählt werden,
dass die 30 Features gleichmäßig verteilt sind, es gilt:
$$dist_\textnormal{max}=\sqrt{\frac{\textnormal{Bildgröße}}{30}}=\sqrt{\frac{600*400}{30}} \approx 90 px.$$
Die Ursprüngliche Distanz sollte sich verkleinern sobald geeignete
Ebenen identifiziert wurden.

<span>0.3</span> ![ Feature Auswahl in Abhängigkeit der minimalen
Distanz<span
data-label="fig_minDist"></span>](skyscraper_corner_mindDist=7.jpg "fig:"){width="\textwidth"}

<span>0.3</span> ![ Feature Auswahl in Abhängigkeit der minimalen
Distanz<span
data-label="fig_minDist"></span>](skyscraper_corner_minDist=20.jpg "fig:"){width="\textwidth"}

<span>0.3</span> ![ Feature Auswahl in Abhängigkeit der minimalen
Distanz<span
data-label="fig_minDist"></span>](skyscraper_corner_minDist=50.jpg "fig:"){width="\textwidth"}

Hierzu könnte man als neuen Suchbereich beispielsweise die konvexe Hülle
der in der Ebene befindlichen Punkte betrachten. Da der Raspberry Pi mit
30 Punkten allerdings nur zwischen maximal zwei Ebenen unterscheiden
kann, wird hier die Minimaldistanz der Einfachheit halber direkt kleiner
auf 10 Pixel angesetzt.\
\
Um zu verhindern, dass das selbe Feature mehrfach gefunden wird, wird
für den Maskenparameter ein Kreis mit Minimaldistanz um die bereits
getrackten Punkte verwendet. Um die Blockgröße, sowie R, endgültig zu
setzen werden allerdings experimentelle Daten benötigt. Das *tunen* des
gesammten Systems könnte Gegenstand einer Folgearbeit sein. Zur
Illustration ist hier nochmal die bereits in Abbildung \[fig:sky\]
dargestellte Hochhäuserschlucht zu sehen. Aufgrund der höheren Auflösung
des Bildes im Vergleich zur Raspberry Pi Kamera wird hier eine
Minimaldistanz von 20 Pixeln als optimum angesetzt. Die Einfärbung der
Einzelnen Punkte entspricht der Färbung in Abbildung \[fig:sky\] und
soll verdeutlichen wie viele Punkte pro Ebene gefunden werden. Wie Man
im vergleich sieht, konnte für die obere gelbe Ebene keine Punkte
gefunden werden, für das Rechte Hochhaus wiederum wurden eine Vielzahl
von Punkten gefunden. Aufgrund der in Urbanen Gebieten häufig
auftretenden Fensterstrukturen ist dies häufig nicht vermeidbar, was
wiederum die Wichtigkeit eines Sortierverfahrens illustriert.

![Hochhäuserschlucht mit Shi-Tomasi Corner
detection](skyscraper_corner_bezeichnet.png)

Feature Tracking {#lk}
----------------

Für das verfolgen der Features wird die OpenCv Implementierung des
Lucas-Kanade Algorithmus <span>`calcOpticalFlowPyrLK()`</span>
verwendet. Dieser hat die folgenden Parameter:

1.  Fenstergröße

2.  Level

Für die Levelanzahl haben sich drei Level als sinnvoll erwiesen. Für die
Fenstergröße sollten weitere Messreihen angestellt werden.

Raspberry Pi Companion Computer {#raspberry_pi}
-------------------------------

Die Berechnungen des im Kapitel 2 vorgestellten Algorithmus werden von
einem Raspberry Pi 3B vorgenommen. Das Problem, welches es hier zu lösen
gibt, ist die Synchronisation der verschiedenen Signale. Die IMU des
Pixhawk liefert Werte mit einer höheren asynchronen Rate im vergleich
zur Kamera. Das *Robot Operating System* (ROS) stellt nun eine Reihe von
Werkzeugen zur Verfügung um dieses Problem zu lösen. Einzelne Teile
eines Programmes sind dabei in sogenannte Nodes verkapselt, welche als
eigene Prozesse arbeiten.\
\
Die Geschwindigkeit des Systems wird fortlaufend von der IMU
aktualisiert, bis das System ein Bildsignal erhält. Daraufhin wird die
momentane Geschwindigkeit zwischengespeichert, sowie Orientierung und
Winkelgeschwindigkeit des System. Gleichzeitig wird die Position der
optischen Features getrackt. Sobald alle Werte vorhanden sind, wird die
Stützgeschwindigkeit berechnet. Da dieser Prozess selbst Zeit kostet,
ergiebt sich die neue Geschwindigkeit aus der Stüzgeschwindigkeit plus
der zwischenzeitlich akkumulierten Geschwindigkeitsänderung.

![Schematisches Zeitverhalten der Berechnung<span
data-label="fig:time"></span>](time_diagramm.png){width="\textwidth"}

In Abbildung \[fig:time\] ist das Zeitverhalten schematisch dargestellt,
die Frequenz der IMU ist dabei natürlich in Wahrheit deutlich schneller,
wird hier aber aus übersichtlichkeitsgründen langsamer dargestellt. Dies
ermöglicht es zu verdeutlichen, dass die von der äußerem Stützung
generierten Geschwindigkeiten, hier Rot dargestellt, asynchron zur IMU
laufen. Der Rot gestrichelte Weg ist dabei die Aufsummierung der
einzelnen Zeitkomponenten. Auch ist zu erkennen, das die Suche neuer
Features parallel zur Geschwindigkeitsberechnung stattfinden kann,
wodurch sich die Maximalfrequenz ein wenig erhöhen lässt.\
Im Code wird das hier beschriebene Zeitverhalten über sogenannte Flags
realisiert. Hierbei handelt es sich um boolsche Werte, die den Zustand
des Systems anzeigen. Sie sind nötig um die asynchronen Werte zur
richtigen Zeit auszulesen, die Node der Kamera liefert nänmlich direkt
einen Bildkoordinaten und Translationenen. Diese kommen erst einige Zeit
nach der Aufnahme des Bildes an, zu welchem Zeitpunkt ja bereits
Winkelgeschwindigkeit und Orientierung zwischengespeichert werden
sollten. Wird also ein Bild aufgenommen, wird die Flag
<span>`got_picture_`</span> auf <span>`False`</span> gesetzt. Nun werden
die nächsten Winkgelgeschwindigkeiten, sowie Normalvektoren
zwischengespeichert. Sind die Positionen und Translationen der Features
gesendet worden, so wird die Flag auf <span>`True`</span> gesetzt. Erst
dann kann mit der Berechnung der Stützgeschwindigkeit begonnen werden,
wodurch die Flag <span>`got_vel_`</span> <span>`False`</span> gesetzt
wird. Sobald die Berechnung abgeschlossen wurde, wird die Flag wieder
auf <span>`True`</span> gesetzt. Sollte die Berechnung länger dauern
Trackt die Kamera die Position der Features weiter mit, aber erst sobald
<span>`got_vel_`</span> <span>`True`</span> ist, kann die
<span>`got_picture_`</span> Flag gesetzt werden, wodurch der Prozess von
neuem beginnt.\
\
Aber wie ist das Zeitliche Verhalten dieses Algorithmus? Was ist die
maximal mögliche Frequenz? Hier sind ernüchternde Ergebnisse zu
verzeichnen. Obwohl die Berechnung des Algorithmus schnell geschieht,
dominiert der Zeitaufwand des Tracken und Finden der Features. Denn das
Tracken bekannter Features dauert etwa $ (1.3\pm 0.4)\text{E-1}s$ und
das Finden neuer Features sogar ungefähr $ (4.4\pm 0.5)\text{E-}1s$!\
\
In Frequenzen ausgedrückt bedeutet dies, dass die Stützfrequenz, selbst
wenn keine neuen Features gefunden werden müssen, rund $ (7\pm2) Hz$
beträgt. Noch schlimmer wird es wenn die SUAV sich so schnell bewegt,
dass die Features jeweils nur zwei Frames im Bild bleiben. In diesem
Fall muss, bei einer Gleichverteilung an Features, in jedem Frame neue
Features gesucht werden. Dadurch fällt die Frequenz auf etwa
$ (2,3 \pm 0,3 ) Hz$.\
\
Aus dieser Grenzfrequenz lässt sich die höchste feststellbare
Geschwindigkeit in Abhängigkeit zur Höhe zu bestimmen. Hierbei handelt
es sich um die Geschwindigkeit, bei der ein Teilchen während einer
Featureaufnahme das gesamte Bild durchquert. Die maximale
Geschwindigkeit ergibt sich also aus der Größe des Bildbereichs in
Metern und der maximalen Frequenz. Setzt man die größere Breite des
Bildes mit $(1,27 \pm 0.01)d$ an, so gilt:
$$v_\textnormal{max}= (2,9\pm 0,43 )\textnormal{Hz}~~d$$ Nimmt man eine
SUAV wie die Phantom 4 Pro als Beispiel, welche
$50 \frac{km}{h} = 13,8889 \frac{m}{s}$ fliegen kann, so wäre diese erst
ab einer Flughöhe von $ (4,8 \pm 0,7) m$ im Stande ihre Geschwindigkeit
zu bestimmen.\
\
Dabei wird nicht berücksichtigt, ob der Lucas Kanade Algorithmus im
Stande wäre die Punkte über eine solch große Distanz zu tracken. Hier
zeigt sich in der Praxis, dass das Tracking fehl schlägt, sobald die
ersten neuen Features gefunden werden müssen. Der Raspberry Pi erweist
sich daher als zu schwach und die Analyse gesammelter Messdaten muss im
Nachhinein geschehen. Generell sollte man aber beachten, dass eine
beliebig hohe Bildfrequenz nicht wünschenswert ist. Es zeigt ich
nämlich, dass der Trackingfehler für sehr kleine Unterschiede sehr groß
wird. Das liegt daran, das es bei Translationen im Sub-Pixelbereich zu
Rundungsfehlern kommt wie schon in @robust_of festgestellt wurde.

Ergebnisse
==========

Zur korrekten Interpretation der Messwerte wird in diesem Kapitel eine
Simulation durchgeführt welche das Verfahren unter idealen Bedingungen
beschreibt. Damit ist es möglich den Fehlereinfluss nicht beachteter
Größen (z.B. die Vibration der SUAV) in einer tatsächlichen Messung zu
isolieren.

Simulation {#sec:sim}
----------

Die in der Simulation betrachteten Features werden zufällig
gleichverteilt in der Bildebene generiert und, zur besseren
Vergleichbarkeit einzelner Messungen, in einer Datei abgespeichert. Der
Simulation wird eine lineare Geschwindigkeit, eine Drehgeschwindigkeit,
eine Orientierung (in Form eines Normalvektors), eine Höhe und eine
Translation zwischen Kamera und IMU vorgegeben. Unter Verwendung von
$$\dot{x}_i = (v-e_z\cdot vx_i)n^T\frac{x_i}{d} +\hat{\omega} x_i - e_z\cdot(\hat{\omega}  x_i)x_i$$
(für herleitung siehe (\[eq:x-dot\]) ) lässt sich $\dot{x}_i$ bestimmen.
Auf diese korrekten Größen werden normalverteilte Fehler addiert, deren
Standardabweichung gerade der Messungenauigkeit entspricht. Aus diesen
fehlerbehafteten Größen wird jeweils eine Lösung des LGS aus
(\[eq:lgs1\]) berechnet. Iterationen dieses Verfahrens ermöglichen es
den Mittlwert der bestimmten Werte zu finden sowie eine statistisch
relevante Standardabweichung zu bestimmen.\
\
Die hohe Anzahl an Parametern führt nun zu einem Problem, denn es ist ja
nicht klar, welche Kombination von Parametern zu wissenschaftlich
interessanten Ergebnissen führen. Nur der Normalenvektor ist nicht
vollkommen willkürlich, da eine zu große Abweichung von der optischen
Achse dazu führt das die Ebenen von der Kamera nicht mehr wahrgenommen
worden wird. Außerdem kann man vereinfachend annehmen, dass sich das
System sowohl in Linear- als auch in Dreh- Geschwindigkeit symmetrisch
bezüglich der x- und y-Achse verhält. Wird also beispielsweise die
Geschwindigkeit in x Richtung erhöht, so kann angenommen werden, dass
die Dynamik nur in x und y vertauscht wäre wenn stattdessen die
Geschwindigkeit in y Richtung erhöht werden würde.

### Bestimmung der Geschwindigkeit

In den folgenden Simulationen wird von einer Bewegung von
$v=[1,1,1]^T ,~ \omega=[1,1,1]^T$ ausgegangen, wobei der Normalenvektor
parallel zur z-Achse steht. So können alle Relevante Effekte diskutiert
werden, während man sich immer noch auf die simulativen Daten des
vorherigen Teils beziehen kann.\
\
Es stellt sich jezt die Frage, wie viele Features notwendig sind. Obwohl
im Folgenden immer mit den selben 200 prägenerierten Features gearbeitet
wird, ist man in der Praxis aufgrund der Hardware beschränkt. In den
Abbildungen \[fig:feat\_numb\] wird die berechnete Geschwindigkeit,
sowie der zugehörige Fehler, gegen die Anzahl der verwendeten Punkte
geplottet.

![Lösung in Abhängigkeit der Featurezahl<span
data-label="fig:feat_numb"></span>](feat_numb_xyz.png){width="\textwidth"}

Wie man sieht, konvergiert der Fehler des Verfahrens schnell gegen
seinen endgültigen Wert und schon 20 Features erzeugen ein
zufriedenstellendes Ergebnis. Die Abweichung des Fehlers in z-Richtung
lässt sich durch die statistische Fehleranalyse erklären, wobei darauf
später genauer eingegangen wird.\
\
Wenn im weiteren davon ausgegangen werden soll, dass die Orientierung
immer $[0,0,1]^T$ ist, muss vorher betrachtet werden, wie sich das
System verhält wenn dem nicht so ist. Dies ist besonders wichtig, da die
maximale Geschwindigkeit der Drohne im normalen Flugbetrieb auch davon
abhängt, wie schräg sie gerade liegt. In Abbildung \[fig:orient\] wird
die Geschwindigkeit unter einem Winkel $\alpha$ zur Senkrechten, von
$0^{\circ}-180^{\circ}$ simuliert, wobei die Drehung in der x,z Ebene
stattfindet.

![Simulation der Winkelabhängigkeit<span
data-label="fig:orient"></span>](err_through_orient.png){width="\textwidth"}

Obwohl die Abweichung um $90^{\circ}$ wie erwartet am größten ist,
überrascht die Abweichung der x- und y-Fehler voneinander. Dies hat
mehrere Gründe, der unterschiedliche Ausschlag um $90^{\circ}$ ist eine
Folge der unterschiedlichen Bildgrößen, sowie der Tatsache das sich in
x-Richtung rotiert wird. Die leicht unterschiedliche Form kann durch die
Translation T zwischen Kamera und IMU erklärt werden, welche nur in x-
und z-Richtung ungleich Null ist. Qualitativ lässt sich aber sagen, dass
eine Schräglage der Drohne von mehr als $50^{\circ}$ zu großen
sytematischen Fehlern führt. Da die Schräglage einer Drohne im Betrieb
durch ihre Geschwindigkeit vorgegeben ist, wäre eine genauere
Untersuchung des Geschwindigkeitswinkelverhalten vital zur Bestimmung
tatsächlicher Betriebsfehler.\
\
Als nächstes wird die Höhe betrachtet, da diese die fundamentalen
Grenzen unseres Systems aufzeigt. Da der hier verwendete Sensor von 0.2
bis 7.65 Meter ausgelegt ist, wird sich auf diesen Bereich fokussiert.
Es wird von der selben Bewegung wie in der vorherigen Simulation
ausgegangen, das Ergebniss der Simulation ist in Abbildung
\[fig:vel\_dep\] zu sehen.

![Simulation der Abhängikeit der Geschwindigkeit von der Höhe<span
data-label="fig:vel_dep"></span>](err_through_height.png){width="\textwidth"}

Sofort fällt hier die systematische Abweichung der Mittelwerte auf. Da
man es hier mit nichtlinearen Fehlern zu tun hat, war dies jedoch zu
erwarten. Es handelt sich hier exakt um den in der Theorie betrachteten
Spezialfall, weshalb sich hier nochmal (\[eq:sys\_spez\]) heranziehen
lässt. Nach besagter Formel erwartet man für den systematischen Fehler
folgende Dynamik:

$$\label{eq:sys_e}
    \scriptstyle
    E(\Delta v)=\biggl[E\biggl(\frac{\Delta x_x^2}{\Vert x+\Delta x\|_2^2}\biggr)-E\biggl(\frac{x_x^2\Delta x_x^2}{\Vert x+\Delta x\|_2^2}\biggr)\biggr] \begin{pmatrix} -d\omega_y\\d\omega_x\\0\end{pmatrix}-E\biggl(\frac{\Delta x_x^2}{\Vert x+\Delta x\|_2^2}\biggr)\begin{pmatrix} 0\\0\\2v_z\end{pmatrix}$$

Dies entspricht einem konstanten systematischen Fehler in z Richtung,
sowie je nach der Größe der Bildebene eine positive/negative Steigung
der x-Achse, genau spiegelverkehrt zur y-Achse. Weitere Untersuchungen
zeigen, dass der systematische Fehler in x-,y-Richtung verschwindet,
wenn $\omega_y,\omega_x$ Null gesetzt wird. Die systematische Abweichung
in z mit $v_z$ wiederum bleibt in diesem Fall bestehen. Da eine
Vergrößerung der Bildebene (und damit $E(x_x^2)$) zu einer Abflachung
des Effekts in x-, y-Richtung führt, scheint es kurzum so, dass die
statistische Herangehensweise die Dynamik des systematischen Fehlers
korrekt vorherzusagen.\
\
Unter diesem Gesichtspunkt lassen sich auch weitere Phänomene
untersuchen. Wie bereits in der Theorie erwähnt wurde, führt eine
ungleiche Verteilung der Bildpunkte zu weiteren systematischen Fehlern.
Abbildung \[fig:offset\] zeigt eine Simulation, bei der alle Bildpunkte
langsam nach oben rechts geschoben werden.

![Simulation der Auswirkung der Mittleren Bildverteilung<span
data-label="fig:offset"></span>](err_through_offset.png){width="\textwidth"}

Hier zeigt sich eine starke negative Verschiebung des systematischen
Fehlers in x-,y-Richtung , während die z-Richtung konstant bleibt. Da
der Erwartungswert von $\Delta x$ nach wie vor Null ist kann diese
Verschiebung nur durch einen Term erklärt werden, welcher in $\Delta x$
quadratisch, aber nur linear in $x$ ist. Diese Terme sind dabei in der
Fehlerrechnung zu finden.\
\
Wichtig ist die Erkenntnis, dass eine ungleiche Verteilung zu einem
großen systematischen Fehler führt. Wie in der statistischen
Fehlerbetrachtung bereits erwähnt wurde, ist dieser nicht
herausrechenbar. Desweiteren ist leicht einzusehen, dass die
Punkteverteilungen bei einem freien Flug außerhalb einer Laborumgebung
nicht symmetrisch um das Zentrum sein werden.\
\
Es folgt eine simulative Sensitivitätsanalyse in welcher der Einfluss
der einzelnen Fehler auf das Gesamtergebnis untersucht wird.

![Auswirkung des Optischen Fehlers<span
data-label="sens:op"></span>](err_through_op_err.png){width="\textwidth"}

In Abbildung \[sens:op\] bestätigt sich zunächst die Erwartung, dass die
Nichtlinearität des Positionsfehlers zu systematischen Abweichungen
führt. Diese dominieren im Falle der z-Komponente sogar den
Gesamtfehler. Der Fehler ist allerdings auch in der x- und y-Komponente
sehr groß mit einer Maximalabweichung von ungefähr $ 0.03 \frac{m}{s}$.

![Auswirkung des Drehgeschwindigkeitsfehlers.<span
data-label="sens:om"></span>](err_through_ang_err.png){width="\textwidth"}

Als besonders fatal für die x,y Richtung erweist sich der in Abbildung
\[sens:om\] dargestellte Fehler der Drehgeschwindigkeit. Dies war
allerdings zu erwarten, da eine Fehler in der Drehgeschwindigkeit jedem
Feature eine falsche Komponente in x-,y-Richtung gibt. Da es sich bei
diesen Komponenten aber in der Regel um Kreisbewegungen handelt, bleibt
die Bewegung in z-Achse weitgehend unbeeinflusst. Denn eine Bewegung in
z-Richtung äußert sich in der Bildebene durch eine Bewegung von, oder
zu, einem zentralen Punkt.

![Auswirkung des höhenfehlers<span
data-label="sens:height"></span>](err_through_hgt_err.png){width="\textwidth"}

Im Gegensatz dazu wirkt sich der Höhenfehler gleich auf alle Komponenten
aus, wie in Abbildung \[sens:height\] zu sehen ist. Der Grund dafür ist,
dass es sich hier um eine Skalierung handelt. Dementsprechend ist der
Einfluss im Verhältnis zur Höhe zu sehen. Je höher die Drohne, desto
geringer der Einfluss des Höhenfehlers. Der Fehler bei 1m Höhe kann hier
als obere Grenze des so induzierten Fehlers gesehen werden. Es kommt
selten vor, dass eine SUAV weit unter einem Meter höhe betrieben wird
und das Verhältniss zwischen Höhenfehler und Höhe ist folglich am
größten.\

![Auswirkung des Translationsfehlers.<span
data-label="sens:translation"></span>](err_through_trans_err.png){width="\textwidth"}

Der Translationsfehler, in Abbildung \[sens:translation\], verhält sich
ähnlich, da er aber nicht nur in z-Achse skaliert, fällt er als Folge
der Zusammenwirkung mit der Winkelgeschwindigkeit stärker ins Gewicht.
Je höher diese ist, desto höher ist auch der Einfluss des
Translationsfehlers. Im Gegensatz zu den bisher betrachteten Fehlern
handelt es sich hier aber nicht um eine statistische Größe, demnach kann
die Translation vorher bestimmt werden und ihr Fehler sollte durch das
Kalibrierungsverfahren klein gehalten werden.

![Auswirkung des Normalvektorenfehlers<span
data-label="sens:normal"></span>](err_through_normal_err.png){width="\textwidth"}

Am überraschendsten verhält sich hier die in Abbildung \[sens:normal\]
dargestellte Auswirkung des Normalvektorfehlers. Der Einfluss des
Fehlers wird vermutlich durch die Gleichverteilung der Punkte gering
gehalten. Denn darauf folgt $\textnormal{mean}( \Delta n^T x_i = 0)$
unabhängig von der Korrektheit des Normalvektors. Da das zu lösende LGS
nur in jedem Feature skalierte, könnte das Least Squares Verfahren auch
einfach besonders robust gegen zufällige Längenänderungen sein.
Insgesamt ist hier aber abzusehen, dass die Verbesserung der optischen
Messung, sowie der Drehgeschwindigkeit höchste Priorität haben sollten.
Dies ist in der folgenden Tabelle noch einmal zusammengefasst. Std
bezeichnet dabei die Standardabweichung und je mehr Plusse ein Punkt
hat, desdo größer ist der Einfluss des Fehlers.

  Fehlerbehaftete Größe   Auswirkung                                 Priorität
  ----------------------- ------------------------------------------ -----------
  Translation             steigende Std                              ++
  Optische Messung        starker system. Fehler, steigende Std      ++++
  Orientierung            keinerlei erkennbare Auswirkung            +
  Distanz                 schwacher systema. Fehler, steigende Std   ++
  Drehgeschwindigkeit     Stark steigender system Fehler             +++

  : Zusammenfassung der einzelnen Fehler mit Priorität

Zuletzt muss überprüft werden, ob die numerische Fehlerformel den Fehler
zufriedenstellend bestimmen kann. Hierzu wird ein weiteres Mal die
Abhängigkeit der Geschwindikgeit von der Anzahl der verwendeten Features
simuliert, nur das der Plot um den numerischen Fehler erweitert wird.
Das Ergebnis ist in Abbildung \[fig:num\] dargestellt.

![Numerischer Fehler<span
data-label="fig:num"></span>](num_err.png){width="\textwidth"}

Wie man sehen kann, überschätzt der systematische Fehler die simulative
Standardabweichung massiv. Die ursprüngliche Vermutung, dass der Fehler
mit großer Featurezahl beliebig groß wird, hat sich wiederum nicht
bestätigt. Ein Grund dafür könnte sein, dass die Norm durch größere
Singulärwerte kompensiert wird.

### Aussortieren schlechter Features

Die andere zu überprüfende Fähigkeit ist Features korrekter Höhe, deren
Bewegung aus der Eigenbwegung der Drohne resultiert zu isolieren.\
Die Performance der verschiedenen Evaluationsverfahren sind in Abbildung
\[fig:for-back\] dargestellt. Es werden dabei zunächst die
Klassifikation von Ebenen betrachtet. Bei diesen handelt es sich um drei
jeweils 1,2 und 3 Meter entfernte mit gleich vielen Punkten.\
\
Außerdem wird jede Metrik einmal unter Verwendung der selbst berechneten
Geschwindigkeit und einmal unter Verwendung der über die IMU bestimmten
Geschwindigkeit betrachtet. Ab jetzt sollen diese Methoden mit Vorwärts
(VW) beiziehungsweise Rückwärts (RW) deklariert werden, da es die IMU
Geschwindigkeit erlaubt Werte **vor** der Geschwindigkeitssortierung
auszusortieren, während die selbstberechnete Geschwindigkeit das erst
**rückwärtig** kann. Zur Erinnerung werden hier nochmal alle Metriken
zusammengefasst:

  Name                   Formel
  ---------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parallelität           $ \frac{ \hat{x}_i(\bar{v}_k-\hat{\omega} T)\cdot\hat{x}_i(\dot{x}_i-\hat{\omega}x_i)}{\Vert  \hat{x}_i(\bar{v}_k-\hat{\omega} T)\|_2\Vert \hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\|_2} $
                         
  Distanz                $\frac{\Vert  \hat{x}_i(\bar{v}_k-\hat{\omega} T)\|_2}{\Vert \hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\|_2}n^Tx $
                         
  $\Vert$ Residuum$\|$   $ \Vert\hat{x}_iv_k-\hat{x}_i(\dot{x}_i-\hat{\omega}x_i)\frac{d}{n^Tx}\|$

  : Sortiermetriken<span data-label="tab:err"></span>

![Simulation der Ebenenklassifikation bei 1 $\frac{m}{s}$<span
data-label="fig:for-back"></span>](plane_sort.png){width="\textwidth"}

Zunächst scheint es hier, dass sich die einzelnen Gaußkurven selbst bei
geringen Höhen überlappen. Nach der die in Kapitel \[stat\_metrik\]
getroffene Annahme einer Lücke größer als der Standardabweichung nicht
gegeben ist, kann so zunächst nicht sortiert werden. Eine genauere
Untersuchung zeigt jedoch, dass die Standardabweichung der einzelnen
Maße mit größerer Geschwindigkeit geringer werden. Fliegt die Drohne mit
10 m/s, so ergibt sich folgendes Bild:

![Simulation der Ebenenklassifikation bei 10 $\frac{m}{s}$<span
data-label="fig:for-back"></span>](plane_sort_v10.png){width="\textwidth"}

Hier ist es möglich die Ebenen über die ihnen zugeordneten Distanzen
selbst dann zu trennen, wenn die optisch bestimmte Rückwärtslösung
$\tilde{v}$ verwendet wird.\
\
Die Aussortierung bewegter Features, gegenüber unbewegter ist in
Abbildung \[fig:unmov\] dargestellt, dabei unterscheidet sich der Winkel
um mindestens $1^{\circ}$.

![Simulation der bewegten Objekte Klassifikation bei 1
$\frac{m}{s}$<span
data-label="fig:unmov"></span>](hist_sort_metrik.png){width="\textwidth"}

Es ergibt sich ein ähnliches Problem wie bei der Ebenensortierung.
Generell ist außerdem zu bemerken, dass sich das Residuum der
Vorwärtslösung gegenüber der Parallelität als bessere Metrik erweist.
Dabei fließt allerdings mit ein, dass die bewegten Punkte sich in dieser
Simulation nur in ihrer Richtung von korrekten Punkten unterscheiden.
Prinzipiell wäre es aber durchaus möglich, dass die ihnen zugewiesene
Distanz ebenfalls augrund der Eigengeschwindigkeit falsch ist. Im
Folgenden ist auch hier ist eine Simulation bei erhöhter Geschwindigkeit
dargestellt.

![Simulation der bewegten Objekte Klassifikation bei 10
$\frac{m}{s}$<span
data-label="fig:unmov"></span>](hist_sort_metrik_v10.png){width="\textwidth"}

Insgesamt ist das Geschwindigkeitsverhalten nicht weiter verwunderlich,
denn je schneller sich die Drohne linear bewegt, desto kleiner wird der
relative Driftfehler.\
\
Zusammenfassend kann gesagt werden, dass höhere Geschwindigkeiten zu
einer besseren Aufteilung in Ebenen, beziehungsweise bewegte und
unbewegte Features führen. Die momentane Implementierung besitzt eine
maximale Geschwindigkeit von
$v_\textnormal{max}= [(2,9\pm 0,43)d]\frac{m}{s}$. Fliegt sie über zwei,
jeweils ein und zwei Meter entfernte Ebenen, auf denen sich bewegte
Features befinden, so erhält man Abbildung \[fig:imple\].

![Simulation mit $v_\textnormal{max}= [(2,9\pm 0,43)d]\frac{m}{s}$<span
data-label="fig:imple"></span>](implementation_sorting.png){width="\textwidth"}

Hier sieht man nun gut, wie die grundsäzliche Vorgehensweise sein sollte
und wie gut die einzelnen Metriken arbeiten. Um die Schwierigkeit zu
erhöhen, waren nur 20% aller Punkte korrekt nutzbar. Trozdem kann die
Paralleliätsmetrik fasst perfekt zwischen unbewegten und bewegten
Features unterscheiden. Bei einer zugelassenen Abweichung von rund 1,2
werden für die Vorwärtslösung 82% aller bewegten Features aussortiert
und selbst mit der Rückwärtslösung immerhin 75%.\
\
Die Sortierung in Ebenen funktioniert nach der Aussortierung der
bewegten Punkte eindeutig über das Distanzmaß sowohl mit (RW) als auch
(VW). Hier zeigt sich deutlich der Vorteil der neuen Metrik. Das
rückwärtige Residuum, wie es in @robust_of verwendet wurde, ist nicht in
der lage die Punkte der zweiten Ebene korrekt zu sortieren. Das
vorwärtige Residuum ist im Gegensatz dazu eine geeignete Metrik wenn nur
zwischen verwendbaren und nicht verwendbaren Punkten unterschieden
werden soll. Hier verzeichnen sie bessere Ergebnisse als die bei
Diszanz- und Parallelitätmetrik. Auf die Vorteile der beiden anderen
Metriken wurde jedoch bereits im Kaptel \[stat\_metrik\] eingegangen.

Diskussion und Fazit
====================

Ziel dieser Arbeit war die äußere Stützung der Geschwindigkeit einer
SUAV. Zu diesem Zweck sollte eine geeignete Hardwareplattform aufgebaut
werden und mit einer entsprechenden Software versehen werden.\
\
Der Fokus dieser Arbeit lag dabei in der theoretischen Evaluation, da
ausgiebige Messreihen und anschließende Evaluationen aus Zeitgründen
nicht mehr möglich waren. Die Diskussion der Ergebnisse beschränkt sich
hier folglich auf die simulativen Ergebnisse.\
\
Wie bereits besprochen, verhält sich die Dynamik wie erwartet, nur der
numerische Fehler überschätzt die Standardabweichung stark. Die Metriken
zur Aussortierung ungeeigneter Features sind präziser als bisher
verwendete und stellen die größte Verbesserung gegenüber den etablierten
Methoden dar.\
\
An dieser Stelle soll noch kurz darauf eingegangen werden, inwiefern die
simulativen Ergebnisse aussagekräftig sind beziehungsweise reale Fehler
sinnvoll abbilden. Der Annahme nach werden auf die korrekten Werte
wiederholt gaußverteilte Fehler addiert um Mittelwert und
Standardabweichung der Lösung zu bestimmen.\
\
Die dynamischen Eigenschaften der SUAV werden dabei vollkommen
ignoriert, vielmehr werden die Werte so gesetzt, dass alle möglichen
Fehlereffekte auftreten. Ob die SUAV diese Bewegung überhaupt ausführen
kann, war hier irrelevant.\
\
Dies vernachlässigt assoziierte Fehler wie die Vibration der SUAV,
welche sich vor allem auf die Distanzmessung auswirken würden.
Vermutlich müsste hier ein Filter verwendet werden, um die Werte zu
glätten. In der Praxis würde dies mit den anderen Fehlern interagieren,
was zu einem anderen Endergebnis führen würde.\
\
Solche Fehler sind beispielsweise die mögliche Bildverwischung bei
starken Drehungen, welche den Positionsfehler von $\omega$ abhängig
macht. Welchen Einfluss all diese Phänomene haben, kann nur durch eine
ausführliche Untersuchung tatsächlicher Messungen bestimmt werden, aber
aufgrund der hier durchgeführten Simulation, von Verfahrenfehlern
unterschieden werden.\
\
Im Folgenden sind einige mögliche Experimente detailliert, die entweder
mit den simulierten Ergebnissen übereinstimmen müssten oder
wahrscheinlich neue Fehlerquellen aufdecken. Ein langsamer Flug mit rund
$2 \frac{m}{s}$ in einer Höhe von einem Meter über einem gut
strukturierten Untergrund, in windstiller Laborumgebung, sollte sich gut
mit den simulierten Ergebnissen decken.\
\
Als mögliche Flugbahn wäre ein Quadrat geeignet, wobei bei die Drohne
bei der 1. Ecke seitwärts fliegt und bei der 2. eine Drehung vollführt,
um beide Effekte zu beobachten. Anschließend sollte die 3. Kante in
einem leichten Aufwärtsflug abgeflogen werden und die 4. entsprechend in
einem Abwärtsflug zurück zum Ausgangspunkt.\
Mögliche Störbedingung, die neue Fehler aufdecken würden, wären
Umgebungen in denen der Sonarsensor leicht falsche Werte produzieren
kann. Dazu zählen viele Wände und Objekte im Flugraum. Interessant währe
außerdem ein Flug in wechselhaften Windsituationen.\

Fazit
-----

\
Aus dieser Arbeit lassen sich einige Schlüsse ziehen sowohl im Hinblick
auf das konkrete Problem, als auch generelle Methodologie.\
\
Zuerst ist hier zu bemerken, dass die statistische Analyse ein
geeignetes Werkzeug zur Betrachtung nichtlinearer Fehler ist. Allerdings
können durch das jeweilige Problem bedingt Polstellen auftreten, welche
eine analytische Lösung unmöglich machen.\
\
Wie in dieser Arbeit gezeigt wurde, bedeutet dies aber nicht, dass aus
einer solchen Analyse keine Informationen gewonnen werden können. Es ist
durchaus möglich, Aussagen über das dynamische Verhalten des Fehlers zu
treffen. Insgesamt ist es jedoch besser nichtlineare Fehler zu
vermeiden, da eine Korrektur, selbst wenn möglich, zusätzlichen
Rechenaufwand erfordern würde.\
\
Generell zeigt sich auch der Nachteil äußerer Stützungen, denn der
Fehler ist durch die Stützmessung fundamental nach unten beschränkt und
es passiert im Gegensatz zum geschlossenen Regelkreis keine
Fehlerunterdrückung. Trotz allem bewährt sich das Einbeziehen optischer
Daten als Methode der Geschwindigkeitsbestimmung.

Verbesserungsvorschläge und Zukunftsausblick
============================================

Hier muss zwischen zwei Arten von Verbesserungsvorschlägen unterschieden
werden. Verbesserungsvorschläge welche inhaltlich auf der hier
präsentierten Arbeit aufbauen und Verbesserungsvorschlägen des Ansatz
selbst welche die im Fazit genannten Probleme korrigieren.

Inhaltlich aufbauende Verbesserungen
------------------------------------

Zuerst sollen die Vorschläge erster Art betrachtet werden. Hierbei ist
direkt die Abwesenheit fundierter Messergebnisse und Auswertungen zu
bemerken, welche aus Zeitgründen weggelassen wurden. Die in dieser
Arbeit präsentierten Grundlagen sind ein Anhaltspunkt für die Güte der
Methode, ignorieren aber nicht nur Hardwarefehlerquellen wie Vibration,
die Keulenform des Distanzsensors sowie sphärische Aberrationen und
andere optische Effekte, sondern auch die Kopplung dynamischer Parameter
wie Schräglage und Geschwindigkeit.\
\
Diese sollten ausgiebig in mehreren Messreihen untersucht werden. Zu
diesem Zweck wäre es beispielsweise möglich ein Differentielles GPS als
Referenzgröße zu installieren und in einem Flug über eine strukturierte
Umgebung Daten zu sammeln.\
\
Desweiteren wäre es möglich den, für diese Arbeit geschriebenen,
Echtzeitcode auf eine perfomanteren Hardware zu transplantierten umd das
Realzeitverhalten des Algorithmus zu verbessern. Hierzu bietet sich zum
Beispiel das im Lehrstuhl vorhandenen Jetson Board an. Eine weitere
Möglichkeit währe auch das rechenaufwendige Finden und Tracken der
Bildpunkte auf einen dedizierten Chip auszulagern wie den PX4FLOW
@pxflow\
\
Daneben wäre auch eine Implementierung des Kamerakalibriervorgangs
interessant, auch wenn der Translationsfehler keinen großen Einfluss auf
den Gesamtfehler hat (siehe Abbildung \[sens:translation\]).\
\
Verbesserungswürdig wäre auch die Ebenen-detektion und -sortierung. Für
die einzelnen Momente (\[eq:moment\]) sollten Erwartungstreuere Schätzer
gesucht werden, wobei das Ergebniss auch mit den einfachen den
Definitionen genügenden Schätzern zufriedenstellend war. Für die
Aufteilung könnte noch nach geeigneteren Maßen gesucht werden, welche
das Trennen noch verrauschterer Ebenen ermöglichen. Ein möglicher Ansatz
wäre, die Differenz der Distanzen der Einzelfeatures nach Peaks zu
durchsuchen (siehe \[diff\_d\]). So könnten Abstände zwischen Ebenen
gefunden werden, ohne deren genauen Abstand vorher kennen zu müssen.

![Differenz der einzeln bestimmten Featuredistanzen <span
data-label="diff_d"></span>](diff_d.png){width="\textwidth"}

Desweiteren wäre eine genauere Untersuchung des dynamischen Verhalten
sinvoll. Hierzu muss ein Maß gefunden werden, welches die Überlappung
der Histogramme zufriedenstellend beschreibt, z.B.:
$$ov[a,b]_1=\begin{cases} m_1(b)+m_2(b)-m_1(a)+m_2(a)  &\textnormal{für } m_1(a) \geq m_1(b)\\m_1(a)+m_2(a)-m_1(b)+m_2(b)  &\textnormal{für } m_1(b) \geq m_1(a)\end{cases}$$
oder
$$ov[a,b]_2=\sum_{i\in\textnormal{bins}} \textnormal{min} (\alpha,\beta).$$
Dabei beschreiben $\alpha,\beta$ die Höhen der jeweiligen
*Histogrammbins*, und $m_1,m_2$ Mittelwert und Varianz.\
\
Denkbar wäre außerdem die Position der in einer Ebene befindlichen
Punkte zu nutzen, um das Suchgebiet für neue Punkte derart einzugrenzen,
dass mit hoher Wahrscheinlichkeit Features in derselben Ebene gefunden
werden. Dabei könnten die komplexe Hülle der Punkte oder
Farbeigenschaften des Bildes hilfreich sein.\
\
Ein weiterer Ansatzpunkt wäre die Dimensionierung der Funktionsparameter
des Tracking und Detection Algorithmus. Diese sollten nicht nur an die
Dynamik des Systems angepasst werden, sondern mit den oben beschriebenen
Eingrenzungen skalieren, sodass innerhalb gleicher Ebenen eine geringere
Minimaldistanz herrscht. Wie im Fazit erwähnt, ist der hier verwendete
Open-Loop Ansatz prinzipiell nicht ideal, weswegen als
Verbesserungsvorschlag zweiter Art eine Möglichkeit der
Geschwindigkeitsschätzung detailliert wird.

Verbesserungen des Ansatzes selbst
----------------------------------

Im Gegensatz zu bisherigen Ansatz wird nun die erwartete nächste
Position für jedes Feature berechnet und mit der später Gemessenen
verglichen. Dies erlaubt eine Regelung des internen
Geschwindigkeitszustand über einen *Extendet Kalman Filter* @ex_kalman.
Linearisiert gilt hier für jedes Feature $x$: $$x_k=x_{k-1}+\dot{x}_kt$$

und damit gilt mit (\[eq:x-dot\])
$$x_k=x_{k-1}+[ (v-e_z\cdot vx_{k-1})n^T\frac{x_{k-1}}{d} +\omega \times x_{k-1} - e_z\cdot(\omega \times x_{k-1})x_{k-1}]t.$$
Dies kann nun als Matrix $C$ mit Zustandsvektor $[v,\omega]^T$
ausgedrückt werden. Mit der Messung der Drehgeschwindigkeit $\omega$ und
der Beschleunigung $a$ als Input wäre so ein System gefunden, welches
als Basis eines Kalmanfilters verstanden werden kann. Hier könnte man
nach wie vor die oben besprochenen Sortieralgorithmen verwenden.

Anhang
======

Rotatorischer Anteil der Bildbewegung {#an:rot}
-------------------------------------

Um den rotatorischen Anteil der Bildbewegung zu isolieren, wird
zunächst(\[eq:cammvbild\]) nach $\dot{x}_i$ umgeformt.
$$\dot{x_i}=\frac{\dot{X_i}-\dot{X_{i_z}}x_i}{X_{i_z}}$$ In dieser
Beschreibung finden sich allerdings noch die dreidimensionalen
Raumpunkte, die nicht direkt gemessen werden können. Umformen und Nutzen
von (\[eq:cammv\]) führt auf:
$$\dot{x_i}= \frac{\hat{\omega} X_i+v - e_z\cdot(\hat{\omega}  X_i+v)x_i}{X_{i_z}}$$
Um $X_i$ ebenfalls zu eliminieren, lässt sich die Definition der
Bildpunkte: $ x_i :=\frac{X_i}{X_{i_z}}$ verwenden.
$$\dot{x_i}=\frac{v -e_z \cdot v x_i}{X_{i_z}}+ \hat{\omega} x_i - e_z \cdot (\hat{\omega}  x_i) x_i$$
Unter Einführung der in (\[eq2\]) genutzten Ebenenforderung ist es nun
möglich auch $X_{i_z}$ zu eliminieren:

$$\label{eq:x-dot}
    \dot{x}_i = (v-e_z\cdot vx_i)n^T\frac{x_i}{d} +\hat{\omega} x_i - e_z\cdot(\hat{\omega}  x_i)x_i$$

Damit besteht $\dot{x}_i$ aus Faktoren die entweder $v$ oder $\omega$
enthalten, oder anders gesagt einem translatorischen $u$ und einem
rotatorischen Teil $\Omega$. $$\dot{x}_i = u +\Omega$$ Eine genauere
Betrachtung des rotatorischen Anteils $\Omega$ liefert: $$\label{eq7}
    \Omega=\hat{\omega}  x_i - e_z\cdot(\hat{\omega}  x_i)x_i$$ Unter
der Verwendung einer schiefsymmetrischen Matrix anstelle des
Kreuzprodukts und den Vertauschungsregeln des Spatprodukts gilt:
$$\label{eq8}
\Omega = -\hat{x_i}\omega + (e_z \times x_i) \cdot \omega x_i$$
Umstellung und Zusammenfassung in einer Matrix liefert: $$\label{eq9}
\Omega = L\omega$$ mit $$\label{eq10}
 L =\begin{bmatrix}
     -x_{i_x} x_{i_y} & 1-{x_{i_x}}^2 & -x_{i_y} \\
     -1+x_{i_y}^2 & x_{i_x} x_{i_y} & x_{i_x}  \\
    0 & 0 &  0
\end{bmatrix}.$$ Dies unterscheidet sich von der in @robust_of
verwendeten Matrix
$$\begin{bmatrix}{-x_{x} x_{y}} & {1+x_{x}^{2}} & {-x_{y}} \\
     {-\left(1+x_{y}\right)^{2}} & {x_{x} x_{y}} & {x_{x}}\\
     0& 0 & 0
\end{bmatrix}$$ welche nicht einmal symmetrisch in x- und y-Richtung
ist. Der Fehler liegt hier allerdings nicht bei den Autoren, welche die
Matrix selbst auch nur aus @4015997 übernommen haben.

Spektralnorm der Pseudoinversen {#an:singval}
-------------------------------

Sei $\Vert M\|_2$ die Spektralnorm einer Matrix M $$\label{eq19}
    \Vert M\|_2=\sqrt[2]{\lambda_\textnormal{max}(M^TM)}$$ Wobei
$\lambda_\textnormal{max}(L)$ der maximale Eigenwert einer Matrix $L$
ist. Sei $U\Sigma V^*$ die Singulärwertzerlegung der Matrix M. Dann ist
$M^+ = V \Sigma^+ U^*$. Es gilt außerdem, dass:

$$\label{eq20}
    \Vert M\|=\Vert V \Sigma^+ U^* \| = \Vert V\|  \Vert \Sigma^+\| \Vert U^*\| = \Vert\Sigma^+\|$$

da $U,V^*$ singuläre Matrizen sind. Und weil $\Sigma$ eine
Diagonalmatrix mit Singulärwerten $\sigma_i$ oder 0 ist, gilt für die
Pseudoinverse $\Sigma^+$:

$$\label{eq21}
        (\Sigma^+)_{i,j} = \left\{
            \begin{array}{ll}
                \frac{1}{\sigma_i} & i=j \wedge \sigma_i \neq 0 \\
                0 & sonst
            \end{array}
            \right.$$

Aus (\[eq19\]),(\[eq20\]) und (\[eq21\]) folgt:

$$\label{eq22}
    \Vert M^+ \|_2 = \sqrt[2]{\lambda_\textnormal{max}(\Sigma^+ \Sigma^+)} = \frac{1}{\sigma_\textnormal{min}(M)}$$

Hierbei ist $\sigma_{min}(M)$ der kleinste Singulärwert der Matrix M.
Für $(A+\Delta A)^+$ folgt dann:
$$\Vert (A+\Delta A)^+\|_2 = \frac{1}{\sigma_\textnormal{min}(A+\Delta A)}$$

Erwartungswerte {#erwartung}
---------------

Der Erwartungswert ist linear für beliebige Zufallsvariablen $X_i$ :
$$\mathrm { E } \left( a X _ { 1 } + b X _ { 2 } \right) = a \mathrm { E } \left( X _ { 1 } \right) + b \mathrm { E } \left( X _ { 2 } \right)$$
Sind die Zufallsvariablen desweiteren stochastisch unabhängig, so gilt:
$$\mathrm { E } \left( \prod _ { i = 1 } ^ { n } X _ { i } \right) = \prod _ { i = 1 } ^ { n } \mathrm { E } \left( X _ { i } \right)$$
Der Erwartungswert einer reellwertigen Zufallsvariablen mit Dichte $f$
ist dabei allgemein gegeben durch:
$$\mathbf { E } [ X ] = \int _ { - \infty } ^ { \infty } d x x f ( x )$$
Ist $H$ eine messbare Funktion, so gilt weiterhin:
$$\mathbf { E } [ H ( X ) ] = \int _ { \mathbb { R } ^ { d } } d x H ( x ) f ( x )$$
Diese Aussage lässt sich auf Funktionen mehrerer Zufallsvariablen
ausweiten. Sei $g(x,y)$ eine reellwertige Funktion, dann ist der
Erwartungswert von $g(X,Y)$:
$$\mathbf{ E}[g(X,Y)]=\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} g(x, y) f(x, y) d x d y$$

In der SUAV verwendete Bauteile {#bauteile}
-------------------------------

Hier eine Liste sämtlicher Bauteile sowie Links zu Webseiten wo sie
erstanden werden können:

-   -   -   -   Mikrokopter Rotoren mit 5mm Mount (Version unbekannt)

-   -   -   -   -   -   -   -   

Setup und Aufbau der SUAV
-------------------------

### Pixhawk Setup

Die SUAV wird mit Hilfe der Software konfiguriert.

#### Firmware

Unter dem Reiter **Firmware** im **Vehicle Setup Interface** wird die
Arducopter Firmware auf den Pixhawk Flight Controller gespielt.

#### Airframe Auswahl

Unter dem Reiter **Airframe** werden folgende Einstellungen vorgenommen:
![image](frame-setup.png){width="\textwidth"}

#### Radio Setup

Die Auswahl der Flightmodi sowie die Steuerung und Kontrolle des
Hexakopters erfolgt mithilfe einer , welche über einen GR 16 Radio
Empfänger mit dem Pixhawk kommuniziert (Siehe Kapitel \[Hardware
Aufbau\]). Hierbei folge man zunächst einfach den Aufforderungen des
**Calibrate** Dialogs. Die momentane Konfiguration ist mit Aufklebern
auf der Fernbedienung markiert:

<span>0.3</span>
![Fernsteuerungskonfiguration](fern_1.jpeg "fig:"){width="\textwidth"}

<span>0.3</span>
![Fernsteuerungskonfiguration](fern_2.jpeg "fig:"){width="\textwidth"}

#### Flight Modes

Die SUAV kann in verschiedenen Flightmodes fliegen. Eine Liste der
Verfügbaren Flightmodes findet sich auf . Der in dieser Arbeit
verwendete Hexacopter ist wie folgt konfiguriert:

![image](flight-modes.png){width="70.00000%"}

#### Sensors

Um die Sensoren des Pixhawk zu Kalibrieren folge man der Es ist aber zu
bemerken, das sich der Pixhawk zur Kalibrierung nicht auf dem Frame
befinden muss, was diese erheblich erleichtert.

#### Safety

Unter dem Reiter **Safety** werden folgende Einstellungen vorgenommen:

![image](safety.png){width="\textwidth"}

#### Parameters

Damit der Raspberry Pi über Mavlink mit dem Flightcontroller
Kommunizieren kann, werden im Dialog **Parameters** folgende
Einstellungen vorgenommen:

-   SERIAL2\_PROTOCOL = 1

-   SERIAL2\_BAUD = 921600

-   LOG\_BACKEND\_TYPE = 3

Vergleiche hierzu die .Zur Aktivierung des Sonarsensors sind außerdem
die folgenden Parameter zu setzen:

-   RNGFND\_MAX\_CM = “700” (i.e. 7m max range)

-   RNGFND\_TYPE = “2” (MaxbotixI2C sonar)

### Raspberry Pi setup

Der Raspberry Pi wird mit dem (2018-11-15-ubiquity-xenial-lxde)
geflasht. Das Standartpasswort ist Ubuntu. Auf dem Image ist bereits das
komplette ROS Package sowie OpenCv installiert. ROS wird außerdem
automatisch *gesourced*, sodass alle Befehle direkt im Terminal
verwendet werden können. Damit der Sonarsensor mit dem Pi kommunizieren
kann, muss allerdings das *distance\_sensor* Addon von der *Blacklist*
entfernt werden, wozu die folgenden Schritte notwendig sind:

-   \$roscd mavros

-   \$cd launch/

-   \$sudo nano px4\_pluginlist.yaml

-   lösche “distance\_sensor”

### Hardware Aufbau

#### Anschluss des ESC an die Motoren

Die ESC ist in der Mitte des Flamewheels auf Gummiestüzten geschraubt.
Da werden Löcher in die untere Platte gebohrt. Jeder der Ports wird
entsprechend des Folgenden Diagramms mit dem entsprechenden Motor
verbunden.

![Anschluss der ESC](esc_connect.png){width="\textwidth"}

#### Anschluss des Pixhawk

Bevor die Drone in Betrieb genommen werden kann, muss der **Hardware
Safety Switch** mit dem GPS1 Port des Pixhawk verbunden werden, außerdem
muss der Powerbrick an den POWER1 Port angeschlossen werden. Optional
kann auch der Buzzer per USB Port angeschlossen werden. Der Anschluss
der restlichen Komponenten ist der folgenden Abbildung zu entnehmen.

![Anschluss des Pixhawk](pixhawk-con.png){width="\textwidth"}

#### Anschluss des Raspberry Pi

Der Raspberry Pi wird von der selben Batterie gespeist mit der auch der
Pixhawk betrieben wird. Um dies zu ermöglichen muss das Modul auf dem
Raspberry Pi installiert werden. Um das Modul in den korrekten Modus zu
bringen, folgt man der oben Anleitung auf .

### Starten des Hexacopters

1.  Fernbedienung anschalten

2.  Flightcontroller-Batterie and Pixhawk Flight Controller und
    Raspberry Pi anschließen

    ![Anschluss von Flightcontroller und Raspberry
    Pi](connector_1.jpeg){width="50.00000%"}

3.  Motor-Batterie an ESC anschließen, dabei darauf achten das die Hände
    außer Reichweite der Propeller sind. Diese können
    manchmal nachdrehen.

    ![Anschluss der ESC](connector_2.jpeg){width="50.00000%"}

4.  Den Rot Blinkenden Hardware Safety Switch drücken bis er
    konstant leuchtet.

5.  den Arming Switch an der Fernsteuerung betätigen

6.  In den Flugmodus **Stabilizing** oder **Loitering** wechseln

7.  Den linken Stick der Fernsteuerung nach unten rechts drücken bis die
    Motoren angehen. Bei einer zulangen verzögerung zwischen 5 und 6
    muss schritt 5 wiederholt werden. Ist ein Buzzer angeschlossen teilt
    dieser das disarming über ein piepen mit.

8.  Fliegen

### Landen des Hexacopters

1.  SUAV landen

2.  Motor Batterie von ESC trennen

3.  Flightcontroller Batterie von Pixhawk und Raspberry Pi trennen

Danksagung {#danksagung .unnumbered}
==========

Ich möchte diese Stelle nutzen um den vielen Personen zu danken, die
direkt oder indirekt dazu beigetragen haben das diese Arbeit notwendig
wurde. Zunächst gilt mein Dank dem gesammten Lehrstuhl für Automation,
welcher mir in seiner Gesammtheit immer mit Rat und Tat zur Seite stand,

Besonderer Dank gilt auch meinem Betreurer Holger Dieterich der sich
immer für mich eingesetzt hat auch wenn er eigentlich viel zu viel zu
tun hatte. Außerdem noch Tobias Bak ohne dessen technisches Verständniss
und Expertise im Drohnenbau der aufbau des Hexacopters in Hardware und
Software Wochen länger gedauert hätte.

Vielen Dank auch an meine Korrekturleser Oliver Fischer, Albert Loran
und Jenz Wagner, dank ihrer unermütlichen Arbeit wurde diese Arbeit
nicht nur Inhaltlich sondern auch Formal um ein vielfaches
verständlicher.

Zum schluss möchte ich noch meiner Familie danken, die mir Zuhause immer
eine Rückzugsmöglichkeit gegeben haben in der ich meine Batterien wieder
aufladen konnte und welche mich an jeder Ecke unterstütz haben damit ich
mich ganz auf meine Arbeit konzentrieren kann

Erklärung {#erklärung .unnumbered}
=========

Ich versichere, dass ich diese Arbeit selbstständig verfasst und keine
anderen als die angegebenen Quellen und Hilfsmittel benutzt habe.

Heidelberg, den ...,