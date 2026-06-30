# Guida semplice all'app Claude Desktop: Chat, Cowork e Code

Quando apri l'app trovi tre sezioni sulla sinistra: **Chat**, **Cowork** e **Code**. Non sono tre programmi diversi: è sempre Claude, ma impostato per fare tre tipi di lavoro diversi. Pensali così:

- **Chat** = parli con Claude, come faresti con una persona al telefono
- **Cowork** = dai a Claude un compito da svolgere da solo sul tuo computer, come a un assistente
- **Code** = lavori insieme a Claude per scrivere e modificare programmi

Vediamoli uno per uno.

---

## 1. Chat — la conversazione

È la modalità più semplice e quella con cui probabilmente hai già iniziato. Scrivi una domanda o un'idea, Claude risponde. Niente di più: **Claude qui non tocca i file del tuo computer**, lavora solo con quello che gli scrivi o gli allegui tu.

È perfetta per: fare domande, chiedere spiegazioni, buttare giù idee, scrivere testi insieme, farsi aiutare a capire qualcosa.

### Le voci che incontrerai

**Progetti**
Immagina una cartella che raccoglie più conversazioni sullo stesso argomento. Dentro un progetto puoi:
- caricare documenti che Claude potrà leggere in *tutte* le conversazioni di quel progetto (es. carichi il manuale della tua azienda una volta sola, e ogni chat dentro quel progetto lo conosce già)
- scrivere istruzioni fisse ("rispondi sempre in modo informale", "usa sempre questo formato") che Claude seguirà in ogni conversazione del progetto

Serve per non dover ripetere ogni volta lo stesso contesto. Sono disponibili anche con l'account gratuito (massimo 5 progetti).

**Artefatti**
Quando chiedi a Claude di creare qualcosa di abbastanza lungo o complesso — un documento, una pagina web, un piccolo programma, un disegno, un grafico — lui non lo scrive in mezzo alla conversazione, ma lo apre in una **finestra separata a destra**. Questo ti permette di:
- vederlo per intero senza scorrere tutta la chat
- chiedere modifiche e vedere subito il risultato aggiornato
- scaricarlo o copiarlo per usarlo altrove
- tornare a una versione precedente se una modifica non ti piace

Pensalo come un "foglio di lavoro" che Claude tiene aperto accanto alla conversazione.

**Altre voci utili**
- *Connettori*: collegamenti a servizi che usi già (calendario, Slack, le tue note, ecc.), così Claude può leggerne il contenuto quando gli serve
- *Skill*: piccoli "manuali di istruzioni" che insegnano a Claude come svolgere un compito specifico in un certo modo
- Su Mac, funzioni rapide come richiamare Claude con un doppio tocco del tasto Option, fare uno screenshot per fargli vedere cosa stai guardando, o dettare a voce invece di scrivere

---

## 2. Cowork — Claude lavora da solo su un compito

Qui la differenza è grande: **Cowork può leggere e scrivere file veri sul tuo computer**, dentro le cartelle che tu gli permetti di usare. Gli dai un compito articolato, lui costruisce un piano, lo segui dalla barra laterale, e alla fine trovi il lavoro pronto — anche se nel frattempo hai fatto altro.

È pensata per lavori che richiedono più passaggi: organizzare file, leggere tanti documenti e tirarne fuori un riassunto, preparare un report, gestire ricevute, navigare diversi siti web per raccogliere informazioni.

Per sicurezza, Cowork lavora dentro uno **spazio protetto e isolato** sul tuo computer: può leggere e modificare solo le cartelle che gli hai indicato, non l'intero PC. Prima di cancellare qualsiasi file in modo permanente, ti chiede comunque conferma.

### Le voci che incontrerai

**Progetti (attenzione: sono diversi da quelli della Chat!)**
Anche qui esiste la parola "progetto", ma significa qualcosa di diverso: in Cowork un progetto è **una cartella vera sul tuo computer**, non un contenitore di conversazioni. Quando ne crei uno puoi:
- partire da zero (Claude crea una nuova cartella)
- usare una cartella che hai già sul PC
- importare i file e le istruzioni da un progetto della Chat (è una copia: da quel momento in poi i due restano separati, le modifiche in uno non si vedono nell'altro)

Ogni progetto Cowork ha le sue istruzioni, i suoi file e ricorda cosa Claude ha imparato lavorandoci, ma solo per quel progetto specifico.

**Attività pianificate**
Puoi far ripetere un compito automaticamente a intervalli regolari (es. ogni lunedì mattina prepara un riepilogo). Funziona solo quando il computer è acceso e l'app è aperta: se erano spenti quando doveva partire, Claude lo recupera al ritiro.

**Plugin**
Sono pacchetti che danno a Cowork capacità in più, pensate per un certo tipo di lavoro (es. collegarsi a dati finanziari in tempo reale, o cercare in archivi aziendali interni). Si scelgono e si aggiungono direttamente dall'interfaccia di Cowork.

**Artefatti (anche qui il significato cambia rispetto alla Chat)**
In Cowork un "artefatto" è quasi sempre un **file vero, salvato sul disco** (un Word, un Excel, un PDF) oppure un cosiddetto **"Live Artifact"**: una specie di cruscotto interattivo che resta sempre aggiornato — lo chiudi, lo riapri la settimana dopo, e i dati sono già rinfrescati da solo, senza che tu debba richiederlo ogni volta.

**Navigazione web**
Se colleghi l'estensione Claude per Chrome, Cowork può visitare siti web da solo, leggere pagine e raccogliere informazioni per il compito che gli hai dato.

---

## 3. Code — per chi scrive software

Questa sezione è pensata per chi programma. Claude lavora direttamente dentro il codice di un progetto: legge i file, li modifica, esegue comandi, e ti mostra le modifiche come un "confronto" tra come era prima e come è dopo, così puoi controllare tutto facilmente.

A differenza di Cowork (che resta dentro una cartella isolata), qui Claude ha accesso pieno al progetto, al terminale e agli strumenti di sviluppo che hai installato.

### Le voci che incontrerai

**Tre modalità di lavoro** (si scelgono da un menu vicino al pulsante di invio):
- **Ask** — Claude propone ogni modifica e aspetta che tu la approvi, una per una
- **Code** — applica da solo le modifiche ai file, ma chiede conferma prima di eseguire comandi nel terminale
- **Plan** — prima ti spiega tutto il suo piano, senza toccare nulla; tu lo leggi, e solo dopo che lo approvi Claude inizia a lavorare

**Dove lavora**
- **Locale**: sul tuo computer, su una cartella che scegli tu
- **Remoto**: su un computer "in cloud" di Anthropic — il lavoro continua anche se chiudi l'app

---

## In breve: quale uso quando?

| | Chat | Cowork | Code |
|---|---|---|---|
| A cosa serve | Parlare, fare domande, scrivere insieme | Far completare a Claude un compito su file e dati | Scrivere o modificare codice |
| Tocca i file del tuo PC? | No, solo ciò che alleghi tu | Sì, dentro le cartelle che permetti | Sì, nel progetto scelto |
| "Progetto" cosa significa | Una cartella di conversazioni con documenti e istruzioni salvate | Una cartella reale sul computer | Non si usa questa parola: si parla di "sessioni" legate a una cartella di codice |
| "Artefatto" cosa significa | Un contenuto creato da Claude, mostrato in una finestra a parte | Un file vero salvato sul disco, o un cruscotto sempre aggiornato | Le modifiche al codice, mostrate come confronto prima/dopo |

**Regola pratica per iniziare:**
- Vuoi solo parlare o farti spiegare qualcosa? → **Chat**
- Vuoi che Claude faccia un lavoro vero per te su file o cartelle, magari mentre fai altro? → **Cowork**
- Vuoi scrivere o modificare un programma? → **Code**
