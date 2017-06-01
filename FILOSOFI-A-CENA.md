Un problema classico che doverosamente deve essere ricordato è quello che viene riportato con il nome di "problema dei filosofi a cena". 
Una possibile formulazione è la seguente: 
cinque filosoi sono seduti attorno a un tavolo circolare, ciascuno di essi ha di fronte un piatto che necessita di DUE FORCHETTE per poter essere mangiato e sul tavolo vi sono in totale CINQUE FORCHETTE disposte come nell'immagine:
<a href='https://postimg.org/image/zfj5ig9xl/' target='_blank'><img src='https://s12.postimg.org/8hp8gppal/filosofi_a_cena.png' border='0' alt='filosofi a cena'/><br /><a target='_blank' href='https://postimage.io/index.php?lang=italian'>hostare immagini</a><br />
Ogni filosofo ha un comportamento che alterna due fasi: 
* una fase in cui pensa, lasciando le forchette sul tavolo;
* una fase in cui mangia, per la quale ha bisogno di avere in ciascuna mano una forchetta;

***
La prima considerazione che possiamo fare immediatamente è che i filosofi non possono mangiare tutti insieme: dato che ci sono solo cinque forchette solo due filosofi alla volta possono nutrirsi (altrimenti servirebbero dieci forchette).
La seconda è che due filosofi vicini di posto non possono mangiare contemporaneamente perchè condividono una forchetta e, pertanto, quando uno mangia, l'altro è costretto ad attendere che i suoi vicini finiscano per potersi impossessare delle risorse.

Vediamo un esempio di funzionamento, supponendo che il filosofo quando ha fame e smette di pensare si comporta nel seguente modo:
1. come prima mossa prende la forchetta a sinistra del suo piatto;
2. quindi prende quella che è alla destra del suo piatto;
3. mangia finchè è sazio;
4. quindi rimette  posto, sul tavolo, le due forchette;
***
Cosa succede se contemporaneamente i cinque filosofi prendono la forchetta di sinistra?
I filosofi muoiono di fame, in quanto il sistema andrebbe in _deadlock_: ciascun filosofo rimarrebbe con una sola forchetta in mano in attesa di un evento che non si potrà mai verificare.

***



## I METODI WAIT, NOTIFY E NOTIFYALL
Questi metodi offrono maggiori funzionalità alla sincronizzazione tra thread con l’uso della parola chiave synchronized.
Il metodo WAIT ,chiamato su un oggetto x, mette il thread corrente in attesa che qualche altro thread chiami i metodi notify o notifyAll sullo stesso oggetto x. Wait è un metodo bloccante, e come tutti i metodi bloccanti solleva l’eccezione InterruptedException se interrotto. Quando viene chiamato il metodo wait su un thread, la JVM sospende il metodo e lo aggiunge alla coda d’attesa di thread. Quando viene chiamato il metodo wait, il thread deve possedere il mutex di this altrimenti verrà sollevata un’eccezione.
Esiste una variante di wait che accetta come argomento un intero n che rappresenta dei millisecondi, questa versione consente di far uscire il thread corrente dopo n millisecondi.
Possiamo schematizzare il comportamento di wait su un mutex x in questo modo:
1. Se il thread corrente non possiede il mutex di x, lancia un’eccezione;
2. Se lo stato di interruzione del thread corrente è vero, lancia un’eccezione;
3. In un’unica operazione:
* Mette il thread corrente nella lista di attesa di x;
* Rilascia il mutex di x;
* Sospende l’esecuzione del thread.

Il metodo NOTIFY risveglia un thread a caso, il contratto non specifica quale. Mentre il metodo NOTIFYALL risveglia tutti i thread in attesa del mutex, questi thread competeranno tra loro per il mutex quando il thread aspettato (chiamato con wait) esce dalla fase critica.
Quando il thread viene risvegliato con notify:
1. Se il thread corrente non possiede il mutex di x, lancia un’eccezione;
2. Preleva un thread dalla coda di attesa di x e lo rende nuovamente eseguibile;
3. Restituisce il controllo al chiamante.

Quando il thread viene risvegliato con notifyAll:

1. Se il thread corrente non possiede il mutex di x, lancia un’eccezione;
2. Preleva tutti i thread dalla coda di attesa di x e li rende nuovamente eseguibili. Questi thread concorreranno per l’acquisizione del mutex di x;
3. I thread che non sono riusciti ad acquisire il mutex di x verranno inseriti nuovamente nella lista d’attesa;
4. Restituisce il controllo al chiamante.

La differenza sostanziale tra notify e notifyAll è che il primo risveglia un singolo thread a caso (il contratto non specifica quale), mentre notifyAll risveglia tutti i thread in attesa. Entrambi i metodi possono essere chiamati su un oggetto x solo se il thread corrente detiene il mutex di x; in caso contrario lanceranno un’eccezione a runtime.