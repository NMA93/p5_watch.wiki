# Stunden - Schneepegel

Der rechte Schneepegel auf dem Canvas zeigt die Stunden auf einer Höhe von 400px an. Dafür musste ein maping von 60 Einheiten auf 400 Einheiten erfolgen:

`var h = hour (); var h = map (h, 0, 24, 0, 400);`

Damit sich die Fläche nach von Unten nach Oben füllt, musst mit einem Minuswert gearbeitet werden:

`rect(400,800,400,-h);`