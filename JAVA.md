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
Esiste una terminologia ben precisa riguardo la sincronizzazione dei thread. Nei vari testi che riguardano l'argomento, viene definito il concetto di monitor di un oggetto. 
In Java ogni oggetto ha associato il proprio monitor, se contiene del codice sincronizzato. 
A livello concettuale un monitor è un oggetto utilizzato come blocco di mutua esclusione per i thread, il che significa che solo un thread può "entrare" in un monitor in un determinato istante.
I dati sono accessibili in mutua esclusione solo tramite la
chiamata di una procedura del monitor:
Quando un thread sta eseguendo una procedura del monitor,
gli altri thread devono attendere
Solo un thread alla volta pu`o eseguire un metodo
synchronized su uno stesso oggetto:
Prima di eseguirlo deve ottenere il lock (mutua esclusione)
Appena uscito dal metodo il lock viene rilasciato
Se un thread sta eseguendo un metodo synchronized altri
thread non possono eseguire quel metodo o altri metodi
synchronized sullo stesso oggetto
Ma possono eseguire metodi non synchronized sullo stesso
oggetto
Il thread che sta eseguendo un metodo synchronized pu`o
eseguire altri metodi synchronized sullo stesso oggetto

synchronized

Quando un thread deve eseguire un metodo synchronized su
un oggetto si blocca finch´e non riesce ad ottenere il lock
sull’oggetto
Quando lo ottiene pu`o eseguire il metodo (e tutti gli altri
metodi synchronized)
Gli altri thread rimarranno bloccati finch´e il lock non viene
rilasciato
Quando il thread esce dal metodo synchronized rilascia
automaticamente il lock
A quel punto gli altri thread proveranno ad acquisire il lock
Solo uno ci riuscir`a e gli altri torneranno in attesa