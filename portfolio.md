---
name: GS++ (GameSense++)
tagline: 49.000 righe di Java su una codebase che non era mia
description: Client per Minecraft 1.12.2 da 49.000 righe, con 173 moduli e 37 patch al gioco, portato per un anno come main developer. Un anno di manutenzione su codice che non era mio, 56 stelle e 15 fork.
highlight: 49.000 righe · 173 moduli · 1 anno
stack:
  linguaggi: [Java]
  devops: [GitHub Actions, Gradle]
  giochi: [Forge, Mixin, OpenGL]
types: [game, tool, sicurezza, concorrenza]
priority: 1
status: finished
start_date: 2020-11
end_date: 2021-12
---

Il progetto più grande che ho portato a termine: 49.000 righe, un anno di lavoro, un team da coordinare.

## Contesto

GS++ nasce quando GameSense, il client a cui contribuivo già dal novembre 2020, è stato discontinuato. È un client per Minecraft 1.12.2 pensato per i server anarchy (server senza regole, dove ognuno usa il client che vuole): ambienti dove i giocatori stessi programmano i propri client e si sfidano a chi ha fatto la mod migliore.

In pratica: un client è un'estensione che aggiunge funzioni a un programma chiuso, come un plugin molto complesso per un software che non puoi modificare. Non è un gioco, è il software che sta intorno al gioco.

Va detto subito, perché è la verità e perché è la parte interessante: **l'architettura iniziale non è mia**. Il progetto parte da GameSense, che a sua volta deriva da Osiris e da KAMI. Ho lavorato al progetto per un anno, dal novembre 2020 fino alla chiusura a dicembre 2021: moduli nuovi, correzioni, compatibilità, release, revisione e coordinamento delle altre persone che hanno contribuito.

## Il mio ruolo

Main developer di GS++: ho tenuto il progetto e le persone che ci lavoravano, fino alla versione 2.3.4 e alla chiusura. Ho deciso cosa entrava e cosa no, revisionato il lavoro degli altri contributori, assegnato le parti e sistemato le incompatibilità, oltre a scrivere moduli, configurazione e GUI.

Ho dovuto lavorare su una struttura che non era mia, e ho imparato a gestirla completamente: alla fine conoscevo il progetto abbastanza da decidere dove intervenire senza rompere il resto, e da spiegare agli altri perché una modifica andava fatta in un modo e non in un altro.

Coordinare un progetto open source senza gerarchia è la parte che non si vede: le persone contribuiscono quando vogliono, e tenerle allineate su cosa fare, con che stile e senza rompere quello che c'è, è più difficile che scrivere il codice. Prima di questo ero stato contributore di GameSense, il client da cui GS++ è nato: conoscevo già il codice da dentro, ed è il motivo per cui ho potuto prenderlo in mano senza fermarmi.

## Il progetto in numeri

- **49.000 righe** di Java in 372 file.
- **173 moduli** in sette categorie.
- **37 patch** al gioco, applicate a runtime.
- **28 comandi** in chat.
- **Un anno** di lavoro, dal novembre 2020 a dicembre 2021.
- **56 stelle** e **15 fork** su GitHub, con licenza GPL-3.0: altre persone l'hanno usato e modificato.

## Cosa dimostra

- **Java su una codebase che non ho scritto**: 49.000 righe da leggere, estendere e mantenere senza rompere il resto.
- **Architettura a moduli**: aggiungere una funzione senza toccare le altre, con i metadati nel codice invece che in un registro.
- **Prestazioni**: parallelismo e ottimizzazione di un calcolo che deve stare dentro un tick di gioco.
- **Coordinamento**: direzione e revisione di altri contributori, con decisioni su cosa entra e cosa no.
- **Sicurezza**: mitigazione di Log4Shell all'avvio del client.

## Cosa fa

- **173 moduli**, divisi in combat, exploits, movement, render, hud, misc e gui: dalle utility di combattimento a quelle di movimento, dalla HUD ai moduli che patchano il rendering.
- **28 comandi** in chat, per attivare moduli, cambiare impostazioni e gestire la configurazione.
- **37 mixin**, cioè patch dichiarative al codice di Minecraft applicate a runtime.
- **GUI**: pannelli e impostazioni costruite sopra PanelStudio, con i controlli generati dalle impostazioni di ogni modulo.
- **Configurazione**: ogni modulo salva le sue impostazioni in JSON, con keybind e profili separati.
- **Fix contro Log4Shell**: all'avvio il client disabilita il JNDI manager di Log4j, la via usata dall'exploit del 2021.

## Architettura

Un modulo è una classe con un'annotazione `@Declaration` che dichiara nome, categoria, priorità, tasto e stato iniziale. All'avvio `ModuleManager` scandisce i package delle categorie, trova le classi con `ClassUtil` (leggendo le voci dello zip quando il client è impacchettato) e le istanzia. Non esiste un registro centrale da aggiornare: aggiungere un modulo significa aggiungere una classe.

Il client è un mod Forge: il ciclo di vita passa per gli eventi di FML (costruzione, pre-init, init), e il caricatore dei mixin è dichiarato come coremod, quindi entra in gioco prima del codice del gioco stesso. Il resto è stratificato: `api/event` contiene gli eventi del client (pacchetti, rendering, movimento) e un event bus con fasi; `api/setting` definisce impostazioni tipizzate (booleane, intere, decimali, liste, stringhe, colori), ognuna con la sua serializzazione; `client/manager` gestisce pacchetti, totem e stato del giocatore; `client/clickgui` è l'interfaccia costruita su PanelStudio; `mixin/mixins` sono le patch al gioco. La configurazione passa da Gson in file JSON separati per modulo. Le operazioni che possono bloccare, come risolvere il nome di un giocatore quando arriva un pacchetto, girano su thread separati: il thread di gioco non aspetta mai una risposta di rete.

## Perché è interessante

Tre cose, in ordine di difficoltà.

**Un'architettura che regge 173 moduli.** Ogni modulo dichiara i propri metadati nell'annotazione e viene scoperto scandendo i package. Non c'è un elenco da tenere allineato, quindi il progetto può crescere senza che nessuno aggiorni un registro a mano.

**Lavorare dentro codice che non hai scritto, con altre persone.** 49.000 righe di cui non conoscevo l'architettura, un anno di lavoro e contributori da coordinare: capire dove intervenire, estendere senza rompere, tenere la compatibilità e decidere insieme cosa merita di entrare. È la competenza che serve in qualunque azienda con un prodotto già avviato e un team che ci lavora sopra.

**Gestire una struttura che non era mia.** All'inizio il progetto era un'altra cosa: un client che conoscevo come contributore, non come responsabile. Ho imparato a leggerne l'architettura, a riconoscere i punti in cui si poteva intervenire e a tenere insieme le decisioni degli altri. È la differenza tra scrivere codice in un progetto e possederlo.

**Patchare un gioco chiuso.** I 37 mixin modificano il bytecode di Minecraft a runtime: si dichiara dove e come intervenire, e il caricatore applica la patch. È la stessa famiglia di problemi del reverse engineering, applicata a un programma che altre persone usavano ogni giorno.

## Il modulo che mi ha insegnato di più

Il cuore del client era AutoCrystal, il modulo che piazza e rompe i cristalli in combattimento: 4.370 righe da solo, e cinque o sei mesi di lavoro per portarlo al punto giusto.

Quattro problemi, in ordine di difficoltà.

- **Dove piazzare**: ogni cristallo va valutato per il danno che può fare al nemico e per il rischio che crea a te, quindi il codice esplora le posizioni valide e calcola il danno di ognuna prima di scegliere.
- **In parallelo**: la ricerca delle posizioni gira su un pool di thread configurabile, da uno a venti, perché valutarle tutte in fila significava arrivare in ritardo di un tick. È il motivo per cui il modulo si chiama "rewrite": la prima versione era troppo lenta.
- **Predizione**: il nemico si muove, quindi la posizione non si legge al momento, si stima su una finestra di tempo e si sceglie il cristallo che colpirà dove sarà.
- **Rotazioni e pacchetti**: piazzare e rompere passa da rotazioni sincronizzate e pacchetti inviati nel momento esatto, coordinati con il resto del client.

Era anche una competizione. Con altri sviluppatori ci misuravamo su chi scriveva la soluzione più veloce e più intelligente, e il modulo era il campo di gara: stessa funzionalità, ognuno con la sua idea, e vinceva chi la faceva meglio. Nei tornei tra client arrivavo quasi sempre primo o secondo, e la differenza la faceva proprio questo modulo. A fine 2021 era il pezzo di cui andavo più fiero, ed è ancora quello che mi ha insegnato dove si guadagna davvero in prestazioni.

## Scelte tecniche

- **Annotazioni e scansione al posto di un registro**: il codice dichiara se stesso, e il caricatore lo trova. Meno manutenzione, meno errori.
- **Event bus invece di chiamate dirette**: i moduli reagiscono agli eventi del client e non si conoscono tra loro. Aggiungere un modulo non richiede toccare gli altri.
- **Impostazioni tipizzate**: ogni tipo sa come si salva e come si disegna, quindi la GUI si genera dalle impostazioni invece di essere scritta a mano per ogni modulo.
- **Configurazione in JSON per modulo**: file leggibili, diff-abili, e un modulo rotto non compromette la configurazione degli altri.
- **Mixin invece di modificare il sorgente del gioco**: le patch sono dichiarative e isolate, e si possono togliere senza riscrivere il client.

## Stato e limiti

Progetto chiuso il 26 dicembre 2021, con licenza GPL-3.0, 56 stelle e 15 fork. Il repository resta come archivio, con il lavoro concluso e finito, e richiede Minecraft 1.12.2.

I limiti: è un client per server anarchy, quindi viola le regole di molti server e non è pensato per un uso legittimo in gioco; una parte consistente dell'architettura viene da GameSense e dai progetti che l'hanno preceduta, e nel README i crediti sono elencati per esteso; e non ci sono test automatici, perché la verifica era in gioco.
