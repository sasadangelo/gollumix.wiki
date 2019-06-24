# Introduzione

Questo articolo vuole essere una guida step by step che guiderà il lettore nella scrittura di un driver per console (video e tastiera) basato sul codice sorgente di Linux. Prerequisito necessario alla lettura di questo articolo è la lettura dell'articolo [3] il cui codice allegato sarà la base di partenza su cui scriveremo il nostro driver. Per la scrittura di questo driver sono state presi come riferimento i kernels 0.96a e 1.0 del codice ufficiale di Linux, oltre al kernel [1].

Il driver di tastiera intercetterà i tasti premuti dall'utente e li stamperà su console video. Si gestiranno 4 console video a cui è possibile accedere attraverso la pressione dei tasti CTRL-ALT-Fn (con 1<=n<=4). Il driver è scritto in modo tale da gestire diverse locale di tastiere. Nel nostro caso, le locale supportate sono solo due: americana e italiana.

Prima di iniziare la codifica del driver, l'articolo effettua una ampia panoramica sugli aspetti teorici legati alla programmazione della tastiera e console.

# Keyboard Programming

Sui PC IBM la gestione hardware della tastiera è delegata al chip 8042 (vecchie macchine AT) o ai chips 8741/8742 (nuove macchine). Nell'articolo [3] abbiamo già visto che il controller 8042 viene anche utilizzato per consentire al processore di indirizzare più di 1 Mb di memoria RAM attraverso l'abilitazione della linea A20.

Sui PC IBM è possibile accedere alla tastiera in tre modi diversi, attraverso il sistema operativo, attraverso il BIOS (quando il processore lavora in modalità reale) e attraverso la programmazione diretta del controller 8042. Nel nostro caso le prime due modalità non sono applicabili visto che il nostro software non poggia su alcun sistema operativo e lavora in modalità protetta, per cui l'unico modo che abbiamo per gestire la tastiera è attraverso la sua programmazione low level.

Per poter intercettare i dati provenienti dalla tastiera è necessario associare questa periferica ad una linea IRQ sul PIC. Nell'articolo sul boot process di Linux abbiamo parlato ampiamente di cosa sia il PIC e i comandi necessari alla sua programmazione. Abbiamo visto anche che il processo di boot disabilita tutte le linee IRQ eccetto IRQ2 sul Master. Sui PC IBM, generalmente, la tastiera la si associa all'IRQ1 del PIC Master che, nel processo di boot, è stato associato al vettore di interrupt 0x21.

Ogni volta che si verifica un evento di tastiera, viene settato la linea IRQ1 la quale notificherà alla CPU il verificarsi di questo evento. In base al valore del bit IF (gestito attraverso i comandi assembler STI e CLI) del registro EFLAGS la CPU puo' decidere di ignorare o gestire l'evento. Nel primo caso la CPU continuerà a fare quello che stava facendo, nel secondo caso, invece, attiverà l'handler che si occuperà della gestione dell'evento.

Quando un utente preme un tasto la tastiera genera due eventi, uno associato alla pressione del tasto ed uno al rilascio. Ad ogni tasto è generalmente associato uno scan code di 8 bit, dove i 7 bits meno significativi contengono il codice relativo al tasto, mentre quello più significativo conterrà 0 o 1 a seconda se il tasto è stato premuto o rilasciato.

E' chiaro, quindi, che scan codes < 128 indicano la pressione di un tasto, mentre quelli >= 128 indicano un rilascio. Vedremo più avanti che, in alcuni casi, questa regola ha delle eccezioni.

Supponendo che l'utente prema il tasto ESC, allora verrà generato uno scan code pari a 1. Se l'utente continua a mantenere premuto il tasto verranno generati degli scan code pari a 1 con una frequenza che dipenderà dal keyboard type rate correntemente settato per la tastiera. Quando l'utente rilascerà il tasto verrà generato uno scan code uguale a 129 (1+128).

Ci sono dei tasti che generano scan code estesi, come ad esempio accade per il tasto RIGHT CTRL. Per questi tipi di tasti vengono generati due interrupt, il primo restituisce uno scan code pari a 224 (0xE0), mentre il secondo restituirà il vero e proprio scan code del tasto che, nel nostro caso, è 29 (29 è lo scan code del tasto LEFT CTRL). Mantenendo premuto il tasto RIGHT CTRL verranno generati a ripetizione gli scan code 224 29 con una frequenza che dipende dal keyboard typing rate correntemente settato. Quando il tasto verrà rilasciato verranno generati due scan code pari a 224 157 (157=29+128).

Esistono poi dei tasti a cui vengono associati due codici estesi. Ad esempio, quando si preme il tasto PGUP vengono generati i seguenti due codice estesi 224 42 - 224 73. Mantenendo premuto il tasto verranno generati i soli scan code 224 73. Al rilascio del tasto verranno generati, invece, i due scan code estesi 224 170 224 201 (si osservi come 170 = 42+128, 201=73+128).

Quindi da tutto cio' si evince che i tasti possono essere raggruppati in tre categorie:

* tasti con scan code singolo;
* tasti con scan code esteso;
* tasti con doppio scan code esteso;

A queste tre categorie non appartengono i tasti PRTSCN e BREAK su cui va fatto un discorso a parte.

PRTSCN

Quando questo tasto viene premuto senza modificatore (ALT, CTRL or SHIFT) invia i seguenti scan codes 224 42 224 55. Se il tasto rimane premuto, solo lo scan code 55 viene restituito al driver. Al rilascio del tasto vengono generati due extended scan codes 224 170 224 183 (si noti come 170=128+42 e 183=128+55). Quando il tasto viene premuto in combinazione con SHIFT o CTRL (sinistro o destro) vengono generati gli scan codes 224 55, mentre al rilascio vengono generati 224 183. Infine, in combinazione con uno dei tasti ALT genera il solo scan code 84.

BREAK

La pressione di questo tasto genera i seguenti scan codes: 225 29 69 225 157 197. Mantenendo il tasto premuto non vengono generati altri scan codes. In combinazione con il tasto CTRL (sinistro o destro) viene generato la seguente sequenza di scan codes 224 70, mentre in fase di rilascio viene generata la sequenza 224 198.

La comunicazione del driver con il controller 8042 avviene attraverso le porte di I/O standard 0x60, 0x61 e 0x64 che ora analizzeremo in maggiore dettaglio.

## Porta I/O 0x60

La porta di I/O 0x60 è la porta attraverso la quale l'interrupt handler legge lo scan code relativo al tasto premuto. Questa è una porta sia di input che di output. Quando viene utilizzata come porta di input puo' restituire sia lo scan code del tasto premuto sia un particolare codice di ritorno, che esprime il risultato di un comando precedentemente inviato al controller.

Nella sezione Scan Code Map sono elencati gli scan code relativi a ciascun tasto, mentre i seguenti sono gli altri possibili codici di ritorno prelevabili da questa porta.

0x00, keyboard error, sono stati premuti troppi tasti contemporaneamente;
0xAA, Basic Assurance Test (BAT) completato;
0xAB-0x41, risultato della richiesta di Keybord ID su tastiere di tipo MF II;
0xEE, risultato di un comando di echo;
0xFA, ACK(noledge). Ad ogni comando che il driver invia al controller 8042 quest'ultimo risponde con un valore di ACK per indicare che esso è stato eseguito con successo.
0xFC, BAT fallito;
0xFE, indica al driver che per vari motivi il controller desidera che gli venga reinviato il precedente comando (forse perchè quest'ultimo risultava invalido);
0xFF, keyboard error.
La porta di I/O 0x60 oltre ad essere utilizzata per leggere informazioni provenienti dal controller 8042, puo' anche essere utilizzata per inviare comandi alla tastiera.

Un comando puo' essere costituito da uno o due bytes. Nel secondo caso, prima di inviare il secondo byte, bisogna aspettare che il primo byte venga inviato al controller. Quando cio' avviene il bit 1 sulla porta 0x64 viene attivato. Durante la trasmissione di un comando a due bytes, la tastiera interrompe la ricezione degli scan codes. Quando si invia un comando invalido, il controller reagisce con un codice di resend (0xFE) che invita il driver a rinviare il comando.

Vediamo ora i comandi di nostro maggior interesse, che è possibile inviare al controller della tastiera.

## Comandi della Tastiera

Tutti i comandi, eccetto echo e resend chiedono la ricezione di un ACK da parte del controller.

Keyboard LEDs (0xED)

Questo comando è composto da due bytes, il primo è 0xED e il secondo indica quali dei tre leds bisogna accendere (valore 1) o spegnere (valore 0).

FOTO

Echo (0xEE)

Questo comando è costituito da un solo byte ed è utilizzato solo a scopi diagnostici. Se il comando viene eseguito con successo, viene attivato un interrupt con scan code 0xEE.

Select scan code set (0xF0)

E' possibile selezionare 3 possibili scan code set: 1, 2 o 3; dove 2 è quello di default. Questo comando è costituito da due bytes. Il primo è ovviamente 0xF0, mentre il secondo puo' assumere i seguenti valori a seconda dell'operazione voluta.

FOTO

Keyboard identification (0xF2)

Questo comando serve a stabilire che tipo di tastiera stiamo utilizzando: XT, AT o MF II.

Nel primo caso, come valore d'output non otterremo nulla, cioè un time out error sulla porta 0x64. Nel secondo caso si verifica un interrupt con codice di ACK e nel terzo caso 3 si verificano 3 interrupt con i codici 0xAB e 0x41.

Set type rate (0xF3)

Il secondo byte di questo comando indica il type rate da impostare.

FOTO

Timing indica il type rate, mentre Pause è l'attesa prima di poter ricevere il prossimo scan code. Questi sono i valori ammissibili per i due parametri.

FOTO

Enable Scanning (0F4)

Azzera l'output buffer e fa partire la ricezione degli scan code da parte della tastiera.

Reset keyboard disable scanning (0xF5)

Effettua il reset della tastiera sospendendo la ricezione degli scan code.

Reset keyboard enable scanning (0xF6)

Come il comando precedente effettua il reset della tastiera ma non inibisce la ricezione degli scan code.

Resend last transmission (0xFE)

Invia di nuovo il precedente comando al controller.

## Porta I/O 0x61

Questa porta viene utilizzata per avvisare il controller dell'avvenuta ricezione di uno scan code, disabilitando e riabilitando subito la tastiera. Finchè non si effettua questa doppia operazione è possibile leggere dalla porta 0x60 lo scan code quante volte si vuole.

Qui a noi interessa solo il bit 7 il quale disabilita la tastiera se viene impostato a 1 e la riabilita se viene impostato a 0.

Quindi dopo aver letto lo scan code, spesso quello che viene fatto è disabilitare/abilitare la tastiera in modo da poter ricevere il successivo scan code.

FOTO

## Porta I/O 0x64

Questa porta è sia di input che di output. Quando viene utilizzata come porta di input, fornisce le seguenti informazioni.

FOTO

La porta 0x64 quando viene utilizzata come porta di output puo' essere utile per inviare alcuni comandi di controllo al controller 8042. Qui di seguito riportiamo alcuni dei comandi che è possibile inviare alla tastiera attraverso questa porta.

Keyboard self-test (0xAA)

Questo comando avvia un self-test della tastiera. Se il controller effettua tale test con successo, nel successivo interrupt restituisce il codice 0x55.

Disattiva tastiera (0xAD)

Impedisce la ricezione di scan code da parte del controller. Alcuni driver Linux (vedi [9]) utilizzano questo comando per disattivare la tastiera, anzichè il bit 7 della porta 0x61.

Attiva tastiera (0xAE)

Riattiva la ricezione di scan code da parte del controller. Alcuni driver Linux (vedi [9]) utilizzano questo comando per attivare la tastiera, anzichè il bit 7 della porta 0x61.

Scan Code Map

Abbiamo visto come la pressione di tasti, se sono vere certe condizioni, generano un serie interrupt che attiverà un handler attraverso cui si potrà leggere lo scan code relativo al tasto premuto.

In genere il controller 8042 gestisce tre scan code map: 1, 2 (default) e 3. In questa sezione mostriamo la mappa degli scan code di default prendendo come riferimento una tastiera italiana.

FOTO

# Video Programming

Il PC IBM usa un video mappato in memoria per il terminale di sistema (video). In pratica la scrittura di pixel sullo schermo avviene scrivendo opportunamente dei bytes in una precisa regione della memoria RAM. In questa sezione prenderemo in considerazione solo la modalità video a caratteri, trascurando quella grafica. Le regioni di video RAM partono all'indirizzo 0xB0000 per i video monocromatici (oggi davvero rari) e 0xB8000 per quelli a colori. Ogni carattere sullo schermo occupa due bytes: il byte di ordine inferiore contiene il codice ASCII del carattere, mentre quello di ordine superiore è il byte degli attributi che ne specifica il colore, il lampeggiamento ecc. L'intero schermo di 26 righe per 80 colonne occupa 4 Kb in video RAM.

## K&C Programming step 0: setup keyboard interrupt handler

Per prima cosa da fare in questo step è quella di modificare la routine principale del kernel affinchè inizializzi il TTY layer del kernel. Il TTY layer gestisce i terminali del kernel. Un terminale non è altro che un dispositivo composto da una tastiera ed un video.

Quindi creiamo un nuovo file chiamato tty_io.c in cui va scritta la routine di inizializzazione del layer TTY. Per ora questa routine chiamerà solo la routine di inizializzazione della console.

```
        void tty_io(void) {
            con_init();
        }
```

La routine con_init è implementata in un nuovo file chiamato console.c che conterrà tutto il codice necessario per la gestione delle 4 consoles.

Questa routine per ora non farà altro che inizializzare il codice del driver della tastiera.

```
        void con_init(void) {
            keyboard_init();
        }
```

La funzione keyboard_init è definita in un nuovo file keyboard.c che conterrà tutto il codice relativo al driver della tastiera.

Questa routine non fa altro che definire un handler per gestire l'interrupt di tastiera. L'handler dell'interrupt di tastiera viene associato in questa routine all'IRQ1 a cui corrisponde, come sappiamo, il vettore di interrupt 0x21 (vedi la sezione PIC programming in [3]).

Per fare cio' utilizzeremo la routine set_intr_gate, definita nel file system.h, che associa un handler a uno specifico vettore di interrupt nella IDT.