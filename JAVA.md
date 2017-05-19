In un programma è spesso necessario eseguire operazioni sui numeri; una di queste potrebbe essere la generazione di un numero casuale (o random number). In Java è possibile ottenere un numero casuale seguendo più strade differenti.Quella che ho scelto è di più facile comprensione per persone che come me non sono esperte nel linguaggio di programmazione java.
#  Utilizzare Math.random()
Consiste nell'utilizzo della classe Math e del suo metodo random() il quale restituisce un valore numerico casuale compreso tra 0.1 e 1.0. Quello che ci verrà restituito da Math.random(), quindi, è un numero decimale (o più correttamente un double) compreso nell'intervallo indicato. La sintassi è semplicissima:

`[tipo] [nome_variabile] = Math.random();`

Piccolo esempio per comprendere:

`double casuale = Math.random();` 

A fronte di questa operazione è anche possibile ottenere un numero intero, per farlo non dovremo far altro che effettuare una semplice moltiplicazione:

`double casuale = (int)(Math.random()*10);` //Questo codice restiturà, quindi, un numero casuale compreso tra 1 e 10.

Nel caso del programma richiestoci dal professore il numero casuale da generare doveva essere compreso tra 100 e 300 quindi la sintassi sarà la seguente:

`int random=100+(int)(Math.random()*300);`


***

## @OVERRIDE

è una annotazione che nasce per soddisfare esigenze di pratiche di buona programmazione e facilitare il programmatore nel prevenire errori di difficile individuazione

## I MONITOR
