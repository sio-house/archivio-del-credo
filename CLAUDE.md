# Archivio del Credo — istruzioni per Claude

Portale amatoriale e non ufficiale su Assassin's Creed: timeline, percorsi di lettura,
personaggi e la mia collezione. Progetto di portfolio di S-IO.
Astro 7 con content collections tipizzate, Pagefind per la ricerca. Sito statico.
Le regole generali (lingua, decisioni, sicurezza) stanno in `~/.claude/CLAUDE.md`.

## Dove stanno le cose
- Dati: tutto in `data/` (opere, personaggi, percorsi, glossario, verità, YAML vari).
  Schemi in `src/content.config.ts`. Il README spiega ogni file.
- Pagine e stili: `src/pages/`, `src/styles/` (`global.css`, `animus.css`).
- `dist/` e `data/metriche.json` li genera la build: non modificarli a mano.

## Comandi
- `npm run dev` — sviluppo (la ricerca funziona solo dopo la build).
- `npm run build` — build + indice Pagefind + metriche. Fallisce se un riferimento
  punta a un id inesistente: è voluto, non aggirarlo.
- `npm run check`, `npm run verifica` — controlli sui tipi e sulle voci "da verificare".

## Contenuti
- Testi con parole mie. Wikipedia e Fandom sono CC BY-SA: niente copia alla lettera.
- Non inventare date, trame o dettagli: ciò che non è controllato su una fonte
  resta `verificato: false`.
- Niente immagini, loghi o materiale ufficiale Ubisoft.

## Grafica
- Direzione scelta: "lo scaffale". Restano intro, modalità Animus e mappa.
- Deve sembrare fatto da una persona, non da un modello: niente effetti aggiunti
  per riempire. Per cambi di grafica proponi prima una bozza.

## Pubblicazione
- Repository `sio-house/archivio-del-credo`, pubblicato su GitHub Pages da
  `.github/workflows/deploy.yml`: un push su `main` pubblica il sito.
  Quindi push solo se te lo chiedo.
- Prima di lavorare: `git pull`. Questa cartella era rimasta indietro rispetto a GitHub.

## Brain (memoria del progetto)
`brain/` raccoglie ciò che gli agenti imparano su questo progetto. È anche un vault Obsidian.
- Prima di agire leggi `brain/index.md` e i soli file utili all'attività.
- Scrivi dopo errori, correzioni o scoperte importanti sul codice. Un argomento per file, collegato con `[[wikilink]]`.
- Togli le note superate.
- Se un principio in `brain/principles/` è in conflitto con questo file, vale questo file.
- Il repository è pubblico: niente dati personali, credenziali, frasi delle conversazioni o informazioni su altri progetti.
