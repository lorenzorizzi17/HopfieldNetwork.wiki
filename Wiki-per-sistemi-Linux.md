# Come accedere alla simulazione

Per prima cosa, è necessario clonare la repository sulla propria macchina in locale. Per farlo, basta digitare sul terminale Bash:

`$ git clone git@github.com:lorenzorizzi17/HopfieldNetwork.git`

L'intera repository è ora disponibile localmente e può essere modificata a proprio piacere.

## Compilazione ed esecuzione codice  
_N.B. Il codice proposto fa uso della libreria [SFML](https://www.sfml-dev.org/) per la visualizzazione grafica. Perché il codice compili correttamente, è necessario che questa_
_sia presente sulla propria macchina. È inoltre necessario l'uso di un X server per la gestione dell'interfaccia grafica_
La compilazione avviene grazie allo strumento di automazione CMake. In particolare, basterà digitare sul proprio terminale:

`$ cmake -S ./source -B ./build -DBUILD_TESTING=ON`


`$ cmake --build build`


Se tutto procede correttamente, nella cartella `build` verranno prodotti due eseguibili, `HopfieldNetwork.out` e `HopfieldNetwork.t`. Il primo esclude la visualizzazione grafica della matrice sinaptica per una maggiore fluidità del codice. Per eseguirne uno, è necessario il comando:

`$ build/HopfieldNetwork.out`


# Utilizzo della simulazione
La simulazione è pronta per essere impiegata. Inizialmente la rete di Hopfield è inizializzata casualmente e la matrice sinaptica è identicamente nulla.
Il pulsante _shuffle neurons_ permette di mescolare randomicamente lo stato di attivazione dei neuroni visualizzati (nero acceso, grigio spento). Per salvare una memoria, basta premere il pulsante `save memory` e la matrice delle sinapsi verrà automaticamente aggiornata secondo la regola di Hebbs. Per far evolvere naturalmente il sistema (secondo le regole di trasformazione predefinite), basta premere il tasto `Space`. Per rimuovere le memorie già salvate, pulsante `remove memories`.

### Parametri della simulazione
I parametri della simulazione sono salvati all'interno del file sorgente `main.cpp`, presente nel folder _`source`_. In particolare,
* `int N`: è il numero di neuroni che compongono la rete. Si consiglia di impiegare sempre quadrati perfetti per una corretta visualizzazione, nonostante questo non sia strettamente necessario ai fini del funzionamento del modello.
* `double alpha`: è il fattore di Hebbs, moltiplicatore nella regola omonima.
* `int evoPerClick`: rappresenta il numero di neuroni che vengono aggiornati (scelti casualmente) dopo ogni pressione del tasto fisico `Space`.

### Shortcut 
Il programma prevede alcune scorciatoie di tasti per eseguire alcune operazioni ricorrenti:
* Tasto `Space`: come già detto, permette al sistema di evolvere spontaneamente aggiornando `evoPerClick` neuroni alla volta. Per assestarsi su uno stato di stabilità, premere più volte il tasto finché la rete non evolve più.
* Tasto `P`: stampa sul terminale la distanza dello stato attuale (quello mostrato graficamente) delle varie memorie salvate precedentemente. La distanza è intesa come differenze delle componenti in valore assoluto (distanza hebbiana)
* Tasto `E`: lascia che il sistema evolva spontaneamente finché un certo criterio di convergenza è rispettato (l'algoritmo si arresto dopo che per $n$ evoluzioni la rete rimane invariata)
* Tasto `R`: altera, scegliendoli a caso, $10$ neuroni (valore hard coded modificabile in 'main.cpp') 
* Tasto `C`: stampa a schermo la matrice di correlazione delle memorie salvate
* Tasti numerici `0,1, ..., p`: configura lo stato attuale della rete uguagliandolo alla memoria del numero prescelto.