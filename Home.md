## # Modellazione Spatola
## Fase 1 creazione manico
### Nella prima fase della modellazione, dopo aver inserito 2 immagini della mia spatola nella zona di lavoro, ho creato un cilindro, ho cancellato la parte superiore e quella laterale facendolo diventare un cerchio, ho estruso il bordo e ho eliminato la parte centrale, creando una sorta di buco. Ho iniziato quindi a modellare il manico partendo dal foro situato all'estremità della mia spatola. 
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/tutorial/Schermata%202017-10-12%20alle%2017.47.09.png?raw=true)
### Dopo aver creato il buco, ho convertito l'elemento in un editable poly, ho modificato i suoi vertici con move fino ad ottenere una forma simile a quella del fondo del manico e ho estruso la forma, poi ho mosso i vertex fino ad ottenere una forma simile a quella della parte che sto modellando.
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/tutorial/Schermata%202017-10-12%20alle%2018.49.01.png?raw=true)
### Mi sono focalizzato poi sul foro presente all'estremità, in particolare sulle sue curve, lavorando con gli strumenti cut, Swift loop e move ho creato dei cerchi concentrici molto vicini tra loro e successivamente con il comando move ho spostato i vertici della parte interessata verso il basso. Ho effettuato questa manovra in quanto dopo diversi tentativi fallimentari, è risultata la migliore al fine di ottenere la topologia da me desiderata. 
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/tutorial/Schermata%202017-10-14%20alle%2016.34.14.png?raw=true)
### Dopo aver terminato questa parte, ho creato un'ellisse, ne ho tagliato le estremità, ho mosso i vertex fino ad ottenere una forma uguale a quella del manico, l'ho posizionata davanti alla parte finale del manico e utilizzando il comando bridge dopo aver selezionato gli edges di entrambe le figure, ho ottenuto un pezzo unico. Questo pezzo unico può considerarsi una prima versione molto grezza del manico.
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/tutorial/Schermata%202017-10-14%20alle%2016.48.09.png?raw=true)
### Successivamente ho diviso a metà il manico in versione grezza, ho messo su uno stesso piano i vertici muovendoli uno a uno e dopo con simmetry ho specchiato questa parte. La parte sotto però, nella spatola reale, non risulta perfettamente simmetrica nella parte finale, muovendo i vertici e tenendo come riferimento l'immagine sotto della spatola, ho ricreato la forma.
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-14%20alle%2019.46.28.png?raw=true)
### Dopo di che ho selezionato gli edges nella parte superiore del manico e usando il comando scala ho creato la parte superiore del manico. Mentre selezionando i vertici di entrambi i lati della figura e muovendoli ho arrotondato il manico. 
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-14%20alle%2022.57.56.png?raw=true)
### Per creare gli intagli che vanno a determinare l'impugnatura ho utilizzato il comando cut con degli Swift loop molto vicini tra di loro, e poi ho mosso selezionando i vertici interessati, la parte interessata verso il basso, mantenendo le proporzioni dell'oggetto reale. 
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-15%20alle%2015.59.58.png?raw=true)
### Lo stesso procedimento è stato adottato anche nei confronti dell'intaglio presente nella parte superiore
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-15%20alle%2016.25.00.png?raw=true)
### Nella parte superiore del manico invece, utilizzando degli Swift loop molto vicini tra di loro, ho fatto in modo che a turbosmooth attivato, le curve generate abbiano la conformazione ideale per questa superficie.
## Fase 2 creazione spatola
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-15%20alle%2017.34.07.png?raw=true)
### Per la creazione di questa parte, ho preso l'immagine di partenza, l'ho clonata, e l'ho ruotata fino a far combaciare la parte piana della spatola con quella del piano dell'area di lavoro. Dopo di che ho creato un piano e l'ho opportunamente curvato per fargli seguire le curve delle piegature del metallo. 
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-15%20alle%2018.01.48.png?raw=true)
### Ho preso poi il mio piano, l'ho collocato sotto alla figura della spatola e ne ho tagliato metà, per poter lavorare meglio sulla forma. Sopra a questo piano ho poi lavorato con lo strumento muovi e ho ricalcato la forma originaria della parte in ferro della spatola.
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-15%20alle%2018.21.59.png?raw=true)
### Dopo aver fatto questo, con lo strumento cut ho ricalcato i fori presenti sulla superficie del mio oggetto, con lo strumento simmetry l'ho specchiato e selezionando i border, ho usato bridge per ottenere un piano unico.
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-15%20alle%2018.58.38.png?raw=true)
### Con lo strumento muovi ho selezionato i vertici di entrambe le parti e li ho spostati fino ad ottenere le piegature laterali del ferro presenti nel mio oggetto e, utilizzando il comando shell, ho dato un piccolo spessore al mio piano, uguale a quello del ferro in figura. Questo comando ha creato una situazione complicata nel mio modello, dove ho avuto un eccesso di vertici e edges, che ho eliminato, modificando e rivedendo la topologia del mio modello con i comandi cut, move e Swift loop, in quanto in fase di turbosmooth, gli n-gons costituivano un serio problema in quanto creavano delle ombreggiature nere indesiderate. 
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-16%20alle%2019.16.08.png?raw=true)
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-16%20alle%2019.38.21.png?raw=true)
### Ora, utilizzando il turbosmooth, la spatola assume la forma corretta.
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-17%20alle%2022.48.57.png?raw=true)
### L'ultima fase della modellazione consiste nell'unire i due pezzi da me creati, ovvero il manico e la parte in metallo della spatola, attraverso il comando (s) snap ed ottenere così la figura da me desiderata. Prima di aver unire i pezzi, li sovrappongo alla figura di partenza, per verificare che questi coincidano.
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-17%20alle%2023.00.39.png?raw=true)
### Una volta uniti i pezzi con il comando snap, la spatola è completa e la modellazione può dirsi conclusa.
![](https://github.com/ManuelVenturini/labmod17_ex1/blob/master/img/ref/Schermata%202017-10-17%20alle%2023.36.15.png?raw=true)