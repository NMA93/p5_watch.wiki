# Minuten – Schneepegel

Der linke Schneepegel auf dem Canvas zeigt die Minuten auf einer Höhe von 400px an.
Dafür musste ein maping von 60 Einheiten auf 400 Einheiten erfolgen:

`var min = minute (); var min = map (min, 0, 60, 0, 400);`

Damit sich die Fläche nach von Unten nach Oben füllt, musst mit einem Minuswert gearbeitet werden:

`rect(0,800,400,-min);`

