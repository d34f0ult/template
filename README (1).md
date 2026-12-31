# La mia pagina web

Pagina singola in HTML, CSS e JavaScript, senza installazioni né framework.

## Funzioni

- Menu fisso e intestazione
- Galleria lavori con filtri per categoria
- Domande frequenti apribili
- Tema chiaro e scuro
- Modulo contatti che apre il programma di posta del visitatore
- Titolo, meta description e icona della scheda

## File

| File | A cosa serve |
| --- | --- |
| `pagina-seo.html` | La pagina (rinominala `index.html` per GitHub Pages) |
| `logo.png` | Icona della scheda del browser, da aggiungere (meglio quadrata) |

## Come provarla

Scarica il repository e apri il file HTML con un browser.

## Come personalizzarla

Apri il file HTML con un editor di testo.

- **Titolo e descrizione:** tag `<title>` e `<meta name="description">`.
- **Testi:** direttamente nell'HTML.
- **Lavori:** copia un blocco `<article class="scheda">` e cambia `data-categoria`, titolo, testo e colore.
- **Email:** riga `const EMAIL = "tua@email.it";` in fondo al file. L'indirizzo sarà visibile a chiunque legga il codice.
- **Colori:** variabili in `:root`, all'inizio di `<style>`.

## Pubblicazione con GitHub Pages

1. Rinomina la pagina in `index.html` e tienila nella cartella principale, insieme a `logo.png`.
2. Nel repository apri **Settings → Pages**.
3. In **Source** scegli **Deploy from a branch**, poi il ramo `main` e la cartella `/ (root)`, e salva.
4. Dopo qualche minuto nella stessa schermata comparirà l'indirizzo del sito.
