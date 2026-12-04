# Venuti nel Dungeon — frontend autonomo

## Giocare subito
Aprire `dist/index.html` con Chrome, Edge, Firefox o Safari. Il file contiene JavaScript, CSS, sprite, sfondi e copertina; non richiede Node, Python, un server, API, database o CDN. Si puo anche pubblicare lo stesso file come `index.html` su un hosting statico.

## Album originale
Il gioco avvia la ricerca automaticamente all'apertura. Inserire le sei canzoni nella stessa cartella di `index.html` mantenendo i titoli originali. Non occorre premere Verifica o selezionare file per i nomi riconosciuti. Esempi:

| Esempio di nome | Brano |
|---|---|
| Pulzella Puttanella.mp3 | Pulzella Puttanella |
| 02 - Il Re ha la Vagina.mp3 | Il Re ha la Vagina |
| Il Pifferaio Tragico.mp3 | Il Pifferaio Tragico |
| 04 Brucia la Cappella.mp3 | Brucia la Cappella |
| Venuti nel Dungeon.mp3 | Venuti nel Dungeon |
| Knight Club (A A I).mp3 | Knight Club (A A I) |

Sono riconosciute anche le denominazioni track1.mp3 ... track6.mp3 e altre varianti comuni (numero di traccia, separatori, artista, maiuscole/minuscole, formati OGG/M4A/WAV/FLAC se supportati dal browser). Il gioco prova direttamente gli URL relativi, non richiede un backend. Se il server offre una lista HTML della directory, prova anche a individuare i titoli nei nomi elencati. I browser non permettono di enumerare arbitrariamente i file locali senza autorizzazione, e i normali hosting con index.html possono non offrire una lista dei file: pertanto i nomi arbitrari non sono sempre riconoscibili automaticamente. Il menu Colonna sonora mostra il nome rilevato e permette di riprovare o selezionare un file come ripiego. La quinta traccia accompagna i menu, la sesta il finale; ciascun livello usa la propria traccia. Durante la ricerca o in assenza di un brano viene usata la musica chiptune. L'audio parte dopo una prima interazione.

## Logo e pubblicazione
Il logo originale fornito dall'utente e incluso in `logo.png`, nelle favicon e nell'icona Apple Touch. Le anteprime Open Graph e Twitter puntano allo stesso file. In pubblicazione, se il servizio social richiede URL assoluti, sostituire i valori `./logo.png` nei meta tag `og:image` e `twitter:image` con l'URL HTTPS pubblico del logo; le anteprime possono essere in cache.

## Sorgenti e modifica
Il progetto originale React + TypeScript e il motore Canvas sono mantenuti. I componenti e gli asset sono in `src/` e `public/`. Per lo sviluppo:

```sh
npm install
npm run dev
npm run build
```

La build standard Vite genera i file statici in `dist/` (sovrascrive la versione HTML autonoma gia inclusa). Conservare una copia di quella versione se si desidera mantenere il file unico. Pubblicare tutti i file della nuova build. La configurazione usa base relativa, senza proxy o backend. L'installazione npm non e stata eseguita nell'ambiente di conversione, che non ha accesso al registry.

## Dati e differenze rispetto all'originale
- L'Albo d'Onore conserva i primi 10 punteggi per punteggio decrescente, a parita di punti per data crescente (`mml-scores-v1` in localStorage). Non e globale, non sincronizza dispositivi e non importa automaticamente i punteggi MongoDB.
- Progressi e impostazioni conservano le chiavi originali `mml-progress-v1` e `mml-settings-v1`. I salvataggi dipendono dal browser e dall'origine; per i file aperti localmente il comportamento di localStorage dipende dal browser. Se necessario, usare un hosting statico.
- Il poster remoto originale non era nell'archivio: viene usata la copertina inclusa come sfondo del titolo. Le icone sono SVG locali e i font mancanti sono sostituiti dai fallback di sistema. Nessuna risorsa remota viene caricata per giocare.
- I file audio originali non erano presenti nello ZIP. La versione autonoma li cerca accanto all'HTML o in `music/`; senza di essi utilizza la musica chiptune. Per una build Vite, posizionare i file in `public/music/` prima della build.
- La vita dei sei boss e aumentata del 20% (168, 204, 228, 252, 288, 336 HP); le altre meccaniche sono invariate. Nuovo menu principale con conferma di nuova partita e indicatore del progresso.
- Spotify e la condivisione WhatsApp/Instagram restano disponibili; i servizi esterni richiedono rete. La card PNG e generata nel browser.
- Come ogni gioco solo client, la classifica non ha validazione anti-manomissione server-side. Il progetto conserva gli hook di test originali `__mmlWin` e `__mmlState`.

## Verifiche
La ricerca automatica e la riproduzione sono verificate con file MP3 di prova e URL relativi simulati. La sincronizzazione con i brani originali e l'accesso diretto ai file locali dipendono dal browser e non sono verificati con l'album originale.
