Nonostante l’evoluzione tecnologica abbia incrementato le capacità computazionali grazie all’aumento
della velocità delle CPU, la gestione del processore ancora oggi deve essere ottimizzata perché
spesso presenta situazioni di criticità: tutti i moderni SO cercano di sfruttare al massimo le
potenzialità di parallelismo fisico dell’hardware per minimizzare i tempi di risposta e aumentare il
throughput del sistema, ossia il numero di programmi eseguiti per unità di tempo.
Il programma è un’entità passiva finché non viene caricato in memoria e mandato in esecuzione: diviene
un processo che evolve man mano che le istruzioni vengono eseguite dalla CPU, cioè si trasforma
in un’entità attiva.
Quindi possiamo dare come definizione sintetica di processo quella riportata di seguito.

**PROCESSO** --> entità logica in evoluzione che necessita per la sua evoluzione di risorse.

**RISORSA** -->ogni componente riusabile o meno, sia hardware, sia software necessario al processo
o al sistema.

Nel modello a processi tutto il software che può essere eseguito su di un calcolatore, compreso il Sistema
Operativo stesso, è organizzato in un certo numero di processi sequenziali un unico processore può essere condiviso tra parecchi processi,utilizzando un algoritmo di schedulazione (di scheduling) per determinare quando interrompere
l’evoluzione di un processo e servirne un altro.
Questa tecnica di gestione della CPU si chiama multiprogrammazione, che richiede la contemporanea
presenza di più programmi in memoria: dato che l’esecuzione di un programma, quindi un processo, è costituita da una successione di fasi di elaborazione della CPU e fasi di attesa che di fatto lasciano inattiva la CPU, la multiprogrammazione permette l’evoluzione contemporanea di più processi limitando al minimo i tempi morti e sfruttando appieno le potenzialità di calcolo del processore.
I processi che abbiamo descritto sino a ora vengono anche definiti **PROCESSI PEANTI** per distinguerli
dai **THREAD** che sono spesso chiamati **PROCESSI LEGGERI**.

### Il processo in evoluzione può essere visto come l’unione di due componenti:

◗ le risorse che utilizza, cioè quelle comprese nel suo spazio di indirizzamento;

◗ l’esecuzione del codice, cioè il flusso di evoluzione del programma che condivide la CPU con gli
altri processi.

### Il sistema operativo gestisce questi due componenti in modo indipendente, e questa osservazione è
### alla base dei thread:

◗ la parte del processo alla quale viene assegnata la CPU viene definita processo leggero (thread);

◗ la parte del processo che possiede le risorse viene definita processo pesante (processo);

In altre parole, un thread è un “segmento di codice” che viene eseguito in modo sequenziale all’interno di un processo pesante e tutti i thread defi niti all’interno di un processo ne condividono le risorse, risiedono nello stesso spazio di indirizzamento e hanno accesso a tutti i suoi dati.


