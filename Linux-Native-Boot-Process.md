## Introduzione

Questo articolo introduce il processo di boot adottato da Linux su architetture Intel. Esso guiderà il lettore, step by step, nella creazione di un floppy di boot capace di avviare una immagine di kernel che, nel nostro caso, sarà una semplice funzione C che stampa il messaggio "Hello Kernel". Gli esempi riportati in questo articolo sono prevalentemente scritte in linguaggio assembly e C, per cui è prerequisita la loro conoscenza. Poichè andremo a lavorare direttamente con l'hardware del PC, verranno illustrati anche i concetti base della gestione della memoria nei processori i386 (e superiori), il funzionamento dei chips PIC 8259 e del keyboard controller 8042.

Poichè l'obiettivo di questo articolo è prevalentemente didattico, il processo di boot sarà spiegato in una forma semplificata rispetto alle versioni di Linux 2.4, diciamo che come riferimento sono state prese le prime versioni di Linux molto più semplici da comprendere. Il lettore una volta compresi i concetti base potrà provare ad estendere le funzionalità del suo boot loader.

## Alcuni concetti di base: modalità reale e protetta

Un microprocessore a 32 bit della famiglia i386 (o superiori) ha due modalità di funzionamento: reale e protetta. La prima fu introdotta per mantenere la compatibilità con le applicazioni che giravano sui vecchi processori a 16 bit i86/i286. Nella seconda modalità, invece, il microprocessore lavora pienamente a 32 bit e supporta un set di istruzioni molto più ampio.

In modalità reale sono disponibili 20 linee di indirizzamento che consentono di indirizzare fino a 1 Mb. Ogni singolo byte della memoria viene indirizzato attraverso una coppia di puntatori SEGMENTO:OFFSET ciascuno a 16 bit. Questa coppia di puntatori vengono combinati dal processore in un particolare registro interno di 20 bit, ottenendo di conseguenza l'indirizzo lineare del byte da indirizzare in memoria.

Per poter indirizzare la memoria sono disponibili alcuni registri elencati qui di seguito.

**CS**: punta al segmento codice da eseguire. Questo registro in combinazione con il registro IP punta alla prossima istruzione da eseguire. Entrambi i registri sono modificabili solo attraverso istruzioni di jump e di chiamate a procedure.

**DS**: punta al segmento dati. Spesso durante operazioni di copia di blocchi di dati, questo registro viene utilizzato in coppia con il registro SI (source index) per indicare la cella di partenza dei dati sorgente.

**ES**: extra segment. Registro di segmento ausiliario, spesso utilizzato in coppia con il registro DI (destination index) durante la copia di blocchi di memoria per denotare la cella di partenza dei dati destinazione.

**SS**: punta allo stack segment. Lo stack viene utilizzato per il salvataggio dei registri. I moderni compilatori utilizzano lo stack per salvare i parametri passati a una procedura. In genere questo registro viene utilizzato in coppia con il registro SP per puntare al top dello stack.

Oltre a questi registri il processore i386 utilizza i seguenti registri general purpose: AX, BX, CX e DX. Per ognuno di questi registri a 16 bit è possibile accedere agli 8 bit più significativi o meno significativi attraverso i registri a 8 bit: AH-AL, BH-BL, CH-CL e DH-DL.

Ad esempio se AH=0x10 e AL=0x10 allora AX=0x1010.

Ipotizziamo di avere la coppia DS:SI con i seguenti valori, DS=8000h e SI=8F00h, allora per ottenere l'indirizzo lineare a cui la coppia di registri punta, basta operare in questo modo.

Si moltiplica DS per 10h e si somma poi l'offset: 80000h+8F00h = 88F00h.

Spiegata questa semplice modalità di indirizzamento, andiamo ad osservare come si presenta il primo Mb di memoria dopo l'accensione.

La coppia di registri CS:IP punta all'indirizzo F000h:FFF0h, che è anche l'entry point del BIOS. Quest'indirizzo di conseguenza contiene un'istruzione di JUMP al codice effettivo del BIOS.

Il BIOS (Basic Input Output System) non è altro che un insieme di routine software che fornisce il supporto per gestire le periferiche del computer. Oltre a fornire questa interfaccia, il compito del BIOS è quello di verificare il corretto funzionamento dei dispositivi hardware essenziali in un computer, e di segnalare eventuali errori all'utente. Una volta che il diagnostico di sistema termina, viene invocato l'interrupt software 19h, meglio conosciuto come interrupt di boot-strap.

Compito di questo interrupt è quello di caricare dai dispositivi di memoria di massa il codice di boot e stampare un messaggio di errore se questo non viene trovato.

In modalità protetta il processore i386 (o superiori) hanno piene funzionalità a 32 bit, tuttavia il modo in cui vengono gestite le cose cambia completamente. Per comprendere le potenzialità di un processore i386 in modalità protetta, si consideri la seguente frase estratta da [1].

_"L'80386 è un potente microprocessore a 32 bit ottimizzato per i sistemi operativi multitasking e progettato per applicazioni che necessitano di prestazioni molto elevate. Il processore può indirizzare fino a 4 Gb di memoria fisica e 64 Tb (246 bytes) di memoria virtuale. I mezzi di gestione della memoria onchip comprendono i registri per la conversione dell'indirizzo, un avanzato hardware multitasking, un meccanismo di protezione e il sistema di paginazione della memoria virtuale. Speciali registri di debugging forniscono breakpoint di dati e di codice perfino nel software basato su ROM"._

Queste poche righe dovrebbero dare un idea delle novità introdotte da questi tipi di microprocessori.

Il nuovo processore è dotato di un set di registri general purpose chiamati EAX, EBX, ECX, EDX, EBP, ESP, ESI, EDI che sono la versione a 32 dei noti registri a 16 bit AX, BX, CX, DX, BP, SP, SI, DI. Infatti è possibile accedere ai primi 16 bit del registro semplicemente usando il vecchio nome e così via anche per le due diverse parti a 8 bit.

Tra i registri messi a disposizione dal microprocessore, ci sono quelli di segmento che sono sempre CS, DS, ES, SS a cui si aggiungono FS e GS. In modalità protetta questi registri conterranno il selettore di un determinato indirizzo logico. Più avanti introdurremo il concetto di indirizzo logico e di selettore. Per ora ci basta tener presente che SS e ESP conterranno il valore dello stack pointer, mentre CS e EIP conterranno il valore del program counter.

Ci sono poi alcuni registri flags e altri utilizzati nella gestione della memoria tra cui figurano:

* **GDTR**, Global Descriptor Table Register;
* **LDTR**, Local Descriptor Table Register;
* **IDTR**, Interrupt Descriptor Table Register;
* **TR**, Task Register.

Esistono poi dei registri di controllo come CR0, CR2 e CR3. CR0 contiene i flags di controllo del sistema, che controllano o indicano le condizioni applicabili al sistema nel suo complesso e non ad un singolo task. Il registro CR2 viene impiegato per gestire gli errori di pagina qualora vengano utilizzate tabelle di pagine per convertire gli indirizzi. Il registro CR3 consente al processore di individuare l'elenco di tabelle di pagine per il task corrente.

Infine ci sono registri di test e debugging che però non prenderemo in considerazione in questa sede.

Ora concentriamo la nostra attenzione su come venga gestita la memoria in modalità protetta.

In questa modalità di funzionamento un indirizzo è costituito da una coppia (selettore, offset) detto indirizzo logico. La Fig. 1 riporta il formato di un selettore. E' possibile notare un indice di 13 bit che identifica una entry in una GDT o LDT. C'è poi un Table Indicator (TI) che indica se l'indice fa riferimento a una GDT (TI=0) o LDT (TI=1), (quest'ultima non è presa in considerazione in questo articolo). Infine, ci sono due bits che rappresentano il Requestor Privilege Level (RPL) che in Linux può essere 0 (kernel mode) o 3 (user mode).

![Selettore](https://cloud.githubusercontent.com/assets/12810456/11340645/22b62444-91ff-11e5-894d-f9dbf81152da.gif)

Il registro GDTR contiene il base address della GDT, per cui sommando il suo contenuto con quello del selettore moltiplicato per 8 (visto che ogni entry occupa 8 bytes) si ottiene una entry nella GDT che contiene un descrittore di segmento il cui formato è riportato in Fig. 3. Questo descrittore contiene il base address di un segmento nell'area di indirizzamento lineare che, sommato all'offset dell'indirizzo logico ci restituisce un indirizzo lineare, come mostra la Fig. 2.

![Global Descriptor Table](https://cloud.githubusercontent.com/assets/12810456/11340647/22b73104-91ff-11e5-9252-343e11ed0f6d.gif)

 Osservando la Fig. 3 si può constatare che il descrittore è composto da un certo numero di campi di cui diamo una descrizione solo per quelli che ci interessano ai fini del nostro articolo.

- **LIMIT** I due campi Limit 0-15 e Limit 16-19 costituiscono il limite del segmento. Il limite indica la dimensione del segmento. Concatenando i due campi contenuti nel descrittore otteniamo un indirizzo a 20 bit. Questo indirizzo può assumere un valore da 0 a 2^20-1.

- **GRANULARITY** Nel descrittore questo bit è indicato con la lettera G ed indica in che modo deve essere interpretato il campo LIMIT. Qualora questo bit non sia settato, il contenuto di LIMIT viene interpretato come unità in byte, quindi si ha un limite massimo di 1Mb, mentre se il bit G è settato il limite sarà considerato come il numero di unità da 4 Kb, ed in tal caso avremo un max di 4 Gb (come avviene nel nostro caso).

- **BASE** Questo valore identifica la locazione del segmento entro lo spazio d'indirizzi lineare da 4 Gb. In parole semplici, identifica l'indirizzo assoluto in memoria dove si trova il primo byte del segmento.

- **DPL** Questi 2 bit indicano il livello di privilegio del descrittore e di conseguenza i relativi permessi concessi al codice o ai dati in esso contenuti. Nel nostro caso utilizzeremo solo la modalità 0 (kernel mode) e 3 (user mode).

![Descriptor](https://cloud.githubusercontent.com/assets/12810456/11340644/22b49426-91ff-11e5-9a68-d40e7d981642.gif).

 La prima entry della GDT viene generalmente settata con 8 bytes nulli (cioè uguali a 0) al fine di una corretta gestione dei page fault. La seconda e terza entry, in genere, sono riservati al code e data segment del kernel.

Come ultimo aspetto riguardo la modalità protetta, vediamo invece come viene gestita la tabella degli interrupt.

Il registro IDTR contiene l'indirizzo della tabella dei vettori di interrupt. In modalità reale questa tabella è costituita da vettori di 4 bytes per un numero massimo di 256 elementi, collocata all'indirizzo di memoria 0x0. In modalità protetta, ogni task può avere una sua tabella di interrupt. Gli elementi possono essere fino ad un massimo di 256 elementi, ed ognuno di essi è rappresentato da una struttura di 64 bit come riportato in Fig. 4.

![Interrupt Descriptor](https://cloud.githubusercontent.com/assets/12810456/11340643/22b42298-91ff-11e5-93f8-76f766ae2c0e.gif)

 Analizziamo ora in dettaglio i campi di un Interrupt Descriptor.

- **SELECTOR**: insieme ad OFFSET fornisce l'indirizzo logico dell'handler di interrupt.
- **OFFSET**: insieme ad SELECTOR fornisce l'indirizzo logico dell'handler di interrupt.
- **Bit P**: indica la presenza o meno dell'interrupt.
- **DPL**: indica il livello di privilegio dell'interrupt.
- **Bit T**: indica se si tratta di una trap (T=1) oppure di un interrupt (T=0).

Quando si verifica un errore, la CPU in modo protetto lo comunica al sistema operativo generando una eccezione. Le eccezioni sono delle interruzioni che mandano in esecuzione i relativi interrupt.

Pertanto, i primi 17 interrupt sono riservati al codice di sistema operativo.

- IDT[00] Errore di divisione
- IDT[01] Eccezione di debugging
- IDT[02] Non usato
- IDT[03] Breakpoint/Debugging
- IDT[04] Overflow
- IDT[05] Check limits
- IDT[06] Codice operativo non valido (istruzione sconosciuta)
- IDT[07] Coprocessore non disponibile
- IDT[08] Doppio difetto
- IDT[09] Superamento del segmento di coprocessore
- IDT[0A] TSS non valido
- IDT[0B] Segmento non presente
- IDT[0C] Eccezione di stack
- IDT[0D] Protezione generale
- IDT[0E] Difetto di pagina
- IDT[0F] Non usato
- IDT[10] Errore di processore

I rimanenti interrupt possono essere definiti dal sistemista o dall'applicativo.

## Software di test

Gli esempi riportati in questo articolo sono stati testati su una distribuzione Linux RedHat 8.0 dove è disponibile l'utility make, il compilatore gcc, l'assemblatore as ed il linker ld.

### Boot process step 0: stampa di un messaggio di boot

Questa sezione illustrerà come creare un floppy di boot che permette la stampa del messaggio "Hello World" all'avvio del computer. Quando un computer parte e da BIOS viene configurato il floppy come drive di boot, esso cerca di caricare il primo settore nella locazione 0:0x07C0. E' importante che questo settore al primo byte contenga già una istruzione eseguibile e che l'ultima word sia uguale a 0xAA55 (identificativo di un settore di boot).

Quindi per stampare il messaggio di "Hello World" al boot basta utilizzare il servizio 0x0E dell'interrupt 0x10 che consente la stampa di un carattere (caricato nel registro AL) a video .

In [4] è possibile trovare la specifica di tutte le routines di interrupt del BIOS più comuni.

```
    .code16
    .text
 
    .global _start
    _start:
        movb $0x0E,  %ah
        movb $'H', %al                     // stampa il carattere 'H'
        int 0x10
        movb $'e', %al                     // stampa il carattere 'e'
        int 0x10
        ......                             // stampa altri caratteri
    done:
        jmp done                           // loop infinito
 
    .org 510
        boot_flag: .word 0xAA55
```

 Il programma termina con un loop infinito, questo serve per evitare che la CPU esegua codice invalido. Si noti come i bytes finali 510 e 511 siano, rispettivamente, uguali a 0xAA e 0x55.

Una volta scritto il programma in un file che chiameremo bootsect.S è possibile compilarlo attraverso i seguenti comandi.

as -o bootsect.o bootsect.S
ld -Ttext 0x0 -s oformat binary -o bootsect bootsect.o

Il primo comando crea un object file partendo dal codice in assembler. Il secondo comando crea l'immagine di boot chiamata **bootsect**. L'opzione -Ttext 0x0 indica che 0x0 è l'indirizzo di partenza per i segmenti code, data e bss. L'opzione -oformat specifica il formato di output prodotto da ld.

A questo punto per creare il dischetto di boot basta eseguire il seguente comando.

dd if=bootsect of=/dev/fd0 bs=512

Spegniamo ora il computer e inseriamo il dischetto nel floppy driver (assicuriamoci che il BIOS sia configurato in modo tale da consentire il boot da dischetto). Durante lo startup della macchina ecco che per magia compare il messaggio "Hello World".

A questo punto per velocizzare il processo di sviluppo abbiamo bisogno di due cose, un sistema più rapido del reboot per testare il nostro codice e un Makefile.

Il primo problema si risolve semplicemente scaricando da sourceforge il tool bochs che è un emulatore Intel open source.

Vediamo, invece, come creare il nostro Makefile.

Chi lavora in ambiente Unix sa che l'utility make viene utilizzata per la build automatizzata di progetti sotware. In pratica se la build di un programma richiede l'inserimento di molti comandi questa utility consente allo sviluppatore di definire semplici comandi con cui gestire lo sviluppo del proprio progetto. Il nostro Makefile dovrà fornire tre semplici comandi.

make -> per una build completa del progetto
make disk -> per creare l'immagine di boot
make clean -> rimozione di tutti i file generati in fase di build

Qui di seguito è riportato il Makefile utilizzato nel nostro progetto.

```
    AS=as
    LD=ls

    all: bootsect image

    bootsect: bootsect.o
        $(LD) -Ttext 0x0 -s oformat binary -o $@ $<

    bootsect.o: bootsect.S
        $(AS) -o $@ $<

    disk: image
        dd if=image of=/dev/fd0 bs=512

    image: bootsect
        cat bootsect > image

    clean:
        rm bootsect
        rm image
        rm *.o
```
Si provi ora a buildare il nostro software con i comandi di build nel seguente ordine:

_make clean_  
_make_  
_make disk_  

### Boot Process step 1: copia del boot sector in 0x9000:0

Il primo passo del processo di boot è quello di spostare il boot sector dalla locazione 0x07C0:0 a 0x9000:0. Questo per evitare che, quando si caricherà il kernel nello step 7, questi vada a sovrascrivere il codice correntemente in esecuzione.

I registri DS:SI punteranno alla cella iniziale dei dati sorgenti, cioè all'indirizzo 0:0x07C0. I registri ES:DI punteranno, invece, all'indirizzo iniziale del blocco destinazione che, nel nostro caso, sarà 0x9000:0. Per fare la copia si utilizzeranno le istruzioni assembler:

_CLD_  
_REP_  
_MOVSW_  

con CLD si stabilisce che ad ogni word copiata il registro DI venga incrementato. REP indica che l'istruzione successiva deve essere ripetuta per un numero di volte pari al contenuto del registro CX (che nel nostro caso conterrà 256 word= 512 bytes). MOVSW muove una word da DS:SI a ES:DI.

Dopo questa operazione si fa un jump alla locazione 0x9000:go che conterrà l'istruzione successiva da eseguire nel boot sector.

Qui di seguito riportiamo il codice che effettua la copia sopra citata. Per testare che la copia sia avvenuta con successo e che il jump non abbia generato problemi, stampiamo in questa nuova regione il messaggio "Hello World". 

```
    BOOTSEG=0x07C0
    INITSEG=0x9000

    .code16
    .text
    .global _start:

    _start:
        movw $BOOTSEG, %ax
        movw %ax, %ds                      # DS = 0x07C0
        movw $INITSEG, %ax
        movw %ax, %es                      # ES = 0x9000
        movw $256, %cx                     # CX = 256
        subw %si, %si                      # SI = 0
        subw %di, %di                      # DI = 0
        cld
        rep
        movsw                              # copia boot sector
        ljmp $INITSEG, $go                 # jump a 0x9000:go

    go:
        <stampa Hello World come l'esempio precedente>

    .org 510
        boot_flag: .word 0xAA55
```
Compiliamo il nostro programma e creiamo il disco di boot con i comandi make illustrati nello step precedente.

### Boot Process step 2: definizione dello spazio per lo stack

Negli steps che seguiranno, si effettueranno chiamate a procedure, per cui è importante definire uno spazio per lo stack settando opportunamente i registri SS e SP.

Abbiamo visto che il boot sector occupa uno spazio compreso tra 0x9000:0 e 0x9000:0x01FF. A partire dall'indirizzo 0x9000:0x0200 nei prossimi steps caricheremo 4 settori (2048 bytes) che conterrano del codice di setup. Per cui la regione di memoria compresa tra 0x9000:0x0200 e 0x9000:0x09FF sarà riservato al codice di setup. Dopo questa regione definiamo la regione dello stack che si estenderà fino a 0x9000:(0x4000-12).

Il motivo per cui i primi 12 bytes non fanno parte dello stack è che questi nel vero codice di boot di Linux servono a contenere la Disk Parameter Table utilizzata per ottimizzare la lettura dei settori.

L'unica cosa che per ora ci interessa sapere è che la regione stack parte dall'indirizzo 0x9000:(0x4000-12) e si estende verso l'alto fino all'indirizzo 0x9000:0x0A00 (vedi Fig. 5). 

![Stack](https://cloud.githubusercontent.com/assets/12810456/11340648/22b7a0bc-91ff-11e5-8119-4b7a3d49d5e4.gif)