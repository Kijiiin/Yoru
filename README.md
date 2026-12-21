<p align="center">
  <img src="docs/yoru/logo.svg" width="82" alt="">
</p>

<h1 align="center">Yoru</h1>

<p align="center"><strong>Anime e manga su Windows e Android</strong></p>

<p align="center">
  <a href="https://github.com/Kijiiin/Yoru/releases"><strong>Scarica Yoru</strong></a> ·
  <a href="#primi-passi">Primi passi</a> ·
  <a href="#per-te">Per te</a> ·
  <a href="#aggiornamenti">Aggiornamenti</a>
</p>

**Yoru** riunisce in un’unica app la tua libreria di anime e manga, il calendario delle uscite e i consigli personalizzati. Riprendi un episodio dal punto in cui ti eri fermato, leggi un capitolo o scopri una serie in base ai tuoi gusti. Puoi usare i tuoi file, collegare [AniList](https://anilist.co/) e aggiungere sorgenti online tramite estensioni.

Su Android l’app funziona anche a PC spento. Ogni dispositivo ha il proprio profilo locale.

<p align="center">
  <img src="docs/yoru/yoru-windows.png" width="100%" alt="La pagina Per te su Windows con il menu laterale, il banner e i consigli personalizzati">
  <br>
  <sub>La pagina Per te su Windows con un profilo di anteprima.</sub>
</p>

## Installazione

Apri le [release di Yoru](https://github.com/Kijiiin/Yoru/releases) e cerca la versione stabile più recente che include il file per il tuo dispositivo. Windows e Android ricevono aggiornamenti indipendenti. I nomi qui sotto si riferiscono alla versione **2.5.8**.

| Dispositivo | File da scaricare | Come installarlo |
| --- | --- | --- |
| Windows x64 | `Yoru-Setup-2.5.8-Windows-x64.exe` | Se Yoru è aperta, chiudila anche dall’area di notifica. Avvia il programma di installazione e apri Yoru dal menu Start. |
| Android 8 o successivo a 64 bit (ARM64 o x86_64) | `Yoru-2.5.8-Android.apk` | Apri l’APK sul dispositivo e conferma l’installazione. Se hai già Yoru, scegli **Aggiorna** per conservare i dati locali. |

Per installare l’app basta l’EXE o l’APK. Su Android mantieni aggiornato **Android System WebView**. Su Windows il file `yoru-windows.json` viene letto dall’app per verificare gli aggiornamenti. L’installer 2.5.8 è privo di firma Authenticode.

## Primi passi

1. **Collega AniList, se lo usi.** Apri **☰ → Accedi ad AniList → Ottieni il codice AniList**. Autorizza l’accesso, incolla il codice in Yoru e premi **Continua**. Ritroverai le tue liste, i voti e i progressi.
2. **Scegli da dove iniziare.** Apri **Esplora** per scoprire nuovi anime, **Anime locali** per i video sul dispositivo o **Manga** per le tue letture.
3. **Componi la Home.** Premi **Organizza Home**, aggiungi le sezioni che preferisci, trascinale nell’ordine desiderato e conferma con **Salva Home**.

Una combinazione da provare è **Continua a guardare**, **Per te** e **Prossimi episodi**. In questo modo trovi prima la serie che stai seguendo, poi qualche proposta nuova e infine le prossime uscite.

## Per te

Apri **☰ → Per te**, subito sotto **Home**. La pagina è disponibile anche senza il riquadro nella Home. Trascina il banner o i caroselli con il mouse su Windows, oppure scorri con il dito su Android.

Yoru usa il catalogo AniList e calcola i suggerimenti sul dispositivo in base a generi, voti e progressi della tua lista. La percentuale sulla locandina indica l’affinità stimata con i tuoi gusti. Quando la lista è ancora vuota, puoi iniziare da **Da scoprire**.

| Sezione | Cosa trovi |
| --- | --- |
| **Scelti per te** | I titoli più vicini ai tuoi gusti. |
| **Perché hai visto…** | Suggerimenti legati a una serie che hai visto o stai seguendo. |
| **Dalla tua lista** | Anime che hai già messo in programma. |
| **Gemme nascoste** | Serie e film conclusi, meno popolari, con voto medio superiore a 72 su 100. |
| **Novità per te** | Anime in onda che potrebbero interessarti. |
| **Prova qualcosa di diverso** | Proposte fuori dai generi che guardi più spesso. |

Il riquadro **Per te** nella Home propone solo titoli che non hai in lista. Nella pagina completa, quelli che hai in programma compaiono solo in **Dalla tua lista**.

Yoru cerca di mostrare una sola stagione per serie, preferendo la prima. Se ne hai già una in lista, evita di suggerirti le altre. Il raggruppamento dipende dai titoli e dai collegamenti tra stagioni presenti nel catalogo. Dai consigli sono escluse le produzioni che AniList contrassegna con il codice `CN`.

- **Aggiorna** rinnova subito i consigli senza modificare le liste su AniList. Se le alternative sono poche, qualche titolo può ricomparire.
- **Organizza Per te** permette di riordinare e nascondere le righe, scegliere quanti titoli mostrare e attivare o disattivare il banner. Conferma con **Salva Per te**.
- **Non mi interessa** nasconde un consiglio sul dispositivo. Per recuperarlo, apri **Come funziona → Suggerimenti nascosti**.

Per aggiungere i consigli anche alla Home, scegli **Organizza Home → Aggiungi sezione → Per te**. Scegli griglia o carosello e l’affinità minima, poi premi **Fine → Salva Home**. La frequenza di rinnovo vale anche per la pagina dedicata. L’intervallo iniziale è di **24 ore** e puoi cambiarlo in 6 ore, 12 ore, 3 giorni o una settimana.

## Libreria, manga e calendario

- **Anime locali** mostra le locandine della raccolta indicizzata. Su Windows configura **Impostazioni → Anime locali → Cartelle** e avvia una scansione. Seleziona una locandina per aprire gli episodi della serie.
- **Manga** raccoglie le tue letture. Puoi leggere capitoli locali o usare una sorgente compatibile e tenere traccia dei progressi.
- In **Le mie liste** puoi organizzare ciò che segui, aggiornare i voti e ritrovare i titoli salvati per dopo.
- **Calendario** mostra le prossime uscite. Puoi aggiungere alla Home anche **Appena trasmessi**, **Seguiti da recuperare** e, con l’estensione dedicata, **Palinsesto AnimeUnity**.

## Player e comandi

Nel lettore integrato puoi scegliere le tracce audio, i sottotitoli e la qualità video quando la sorgente offre più opzioni. Apri l’icona dei cursori per regolare la velocità, le lingue preferite e i comandi.

| Funzione | Windows | Android |
| --- | --- | --- |
| Mostrare i comandi | Porta il mouse nella parte bassa del video a schermo intero. | Tocca una volta il video. |
| Spostarsi nel video | Usa la barra di avanzamento o le scorciatoie configurabili. | Tocca due volte a sinistra o a destra per saltare di 10 secondi. |

**Auto Next** avvia l’episodio successivo. **AutoFullscreen** apre il video a schermo intero. Con **Picture in Picture** puoi continuare a guardare in una finestra ridotta sui dispositivi compatibili. Su Android tocca la finestra per visualizzare i comandi.

## Aspetto e lingua

In **Impostazioni → Aspetto** puoi cambiare tema e colori, scegliere un banner e usare come sfondo una foto, una GIF o un video in loop senza audio. L’anteprima indica la risoluzione consigliata per il tuo schermo. Puoi regolare opacità, sfocatura e adattamento.

Su Windows puoi tenere il menu **Sempre aperto** oppure farlo comparire **Al passaggio del mouse** avvicinando il puntatore al bordo superiore o sinistro.

**Trame in italiano** traduce sul dispositivo le sinossi e le descrizioni degli episodi dall’inglese. La traduzione funziona anche offline per i testi già disponibili. Per leggere gli originali, disattivala in **Impostazioni → Generali → Contenuti**. Nella stessa schermata puoi nascondere spoiler e voti del pubblico.

### Yoru su Android

<p align="center">
  <img src="docs/yoru/yoru-android.png" width="31%" alt="I consigli della pagina Per te su Android">
  <img src="docs/yoru/organizza.png" width="31%" alt="La schermata Organizza Per te con i controlli per spostare e nascondere le sezioni">
  <img src="docs/yoru/sfondo.png" width="31%" alt="La scelta dello sfondo personalizzato nelle impostazioni di Android">
  <br>
  <sub>Per te · Organizza Per te · Sfondo personalizzato</sub>
</p>

## Estensioni e servizi

Yoru non include un catalogo di video o capitoli pronti da riprodurre. Puoi usare i tuoi file o configurare sorgenti a cui hai accesso. In **Estensioni → Aggiungi estensioni** inserisci l’indirizzo del manifest o di un repository di estensioni. Controlla la provenienza e i permessi richiesti.

Tra le opzioni avanzate trovi lettori esterni, transcodifica, client torrent, servizi debrid e integrazioni come Discord. La disponibilità dipende dalla piattaforma, dai programmi installati e dai servizi configurati.

## Aggiornamenti

1. Apri **☰ → Aggiornamenti**.
2. Inserisci `Kijiiin/Yoru` nel campo **Repository GitHub** e premi **Salva e controlla**.
3. Quando trovi una nuova versione, scegli **Scarica aggiornamento**, poi **Installa e riavvia** su Windows o **Installa aggiornamento** su Android.

Dopo la configurazione Yoru controlla le release all’avvio e ogni sei ore mentre l’app è attiva. Puoi anche premere **Cerca aggiornamenti**. Non serve un account GitHub.

## Domande frequenti

**Posso usare Yoru senza AniList?**  
Sì. Puoi partire con un profilo locale e collegare l’account in seguito.

**Perché vedo la scheda di un anime ma non gli episodi?**  
La scheda proviene dal catalogo. Per guardare gli episodi occorrono file riconosciuti nella libreria o una sorgente compatibile configurata in Yoru.

**Se collego lo stesso account sul telefono e sul PC, cosa ritrovo?**  
AniList sincronizza le liste, i voti e il numero di episodi visti o capitoli letti registrati sull’account. Il minuto esatto di riproduzione, i file, le estensioni, gli sfondi e la disposizione delle schermate restano sul singolo dispositivo.

## Progetto e licenza

Yoru è un progetto indipendente basato su [Seanime](https://github.com/5rahim/seanime). La traduzione locale delle trame utilizza Bergamot e il modello inglese–italiano di Mozilla.

I sorgenti Windows e Android sono distribuiti insieme negli allegati delle [release](https://github.com/Kijiiin/Yoru/releases). Per la versione 2.5.8 cerca `Yoru-2.5.8-Sorgenti.zip`.

Nell’archivio trovi `upstream/LICENSE` con il testo della **GNU GPL v3 o successiva** e `upstream/seanime-denshi/plot-engine/NOTICE.txt` con le attribuzioni del motore di traduzione.

<sub>Guida aggiornata per Yoru 2.5.8.</sub>
