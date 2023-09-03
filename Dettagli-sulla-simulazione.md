## Classe `State`
La classe `State` rappresenta lo stato istantaneo di tutti i neuroni della rete ed è sostanzialmente composta da uno _std::vector<double>_ in parte privata. 
### Member function
Alcuni metodi pubblici importanti per la classe `State` sono:
* Il costruttuore parametrico:`State st = State(N)` inizializza un oggetto `State` composto da $N$ neuroni il cui stato di attivazione è casualmente stabilito.
* `void randomShuffle(int N):` mescola casualmente lo stato di attivazione dei neuroni 
* `int get(int n)`: restituisce lo stato di attivazione del $n$-esimo neurone
* `void set(int n, int a)`: imposta lo stato di attivazione del $n$-esimo neurone pari a $a$

## Classe `HopfieldNetwork`