# Die Schneflocken - Sekunden

Die Schneeflocken zeigen die Sekunden an, dafür müssen sie eine Strecke von 400px, auf einer Fläche von 800px x 800px zurücklegen.

`createCanvas(800, 800);`

`/*Variables-Snowflakes*/    
        var sec = second ();
        var sec = map (sec, 0, 60, 0, 360);`

Damit die Schneeflocken sich "unregelmässig regelmässig" auf dem Canvas verteilen, wurde eine Laufvariable eingesetzt.

`randomSeed(99); `
`var x = random(800);
         x=0;`

Und diese durch einen Loop und einen Abstandwert erweitert.

`while (x < width) var abst=random (-5,5);`
`ellipse (x+abst, sec+abst*150, 10, 10);`

## Resultat:
Die Schneeflocken verteilen sich optisch unregelmässig auf dem Canvas, zusätzlich legen sie durch das maping eine Strecke von 400px in 60 Sekunden zurück. Optisch erscheinen die Sekunden so wie Schneeflocken. Dieser Effekt wird durch eine reduzierte Deckkraft noch verstärkt.

`background(0,0,0,10);`



