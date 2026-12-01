# Strumenti di estrazione

Script usati per generare `js/onu.js` dai PDF (non distribuiti nel repository):

- `dgl_pdf.py` – IMDG Code 42-24, Dangerous Goods List (pagine PDF 594–765): ogni parola viene assegnata alla colonna (1)–(18) in base alle linee verticali della tabella.
- `erg_t1.py` – ERG 2024, Tabella 1 (testo estratto con `pdftotext -layout`).
- `erg_guide.py` – ERG 2024, sezione EVACUATION delle 62 guide arancioni.
- `build_onu.py` – unisce i dati e scrive `js/onu.js`. Le Tabelle 2 e 3 e la mappa ONU → guida (pagine gialle) sono state lette con brevi script a parte; i risultati (`erg_t2.json`, `erg_t3.json`, `erg_onu.json`) sono input di `build_onu.py`.

I percorsi dei file sono quelli dell'ambiente di lavoro e vanno adattati.

Fase 6 – Scheda merce (22/11/2026):

- `imdg_codici.py` – tabelle di decodifica dal Codice IMDG 42-24: disposizioni speciali 3.3.1 (parole con coordinate, pagine PDF 767–801), codici E 3.5.1.2, codici SW 7.1.5 e H 7.1.6, gruppi SGG 7.2.5.2, codici SG 7.2.8, tabella di segregazione 7.2.4 (pagine 488–506).
- `build_imdg.py` – scrive `js/imdg.js` con tutte le colonne (2)–(17) della DGL (da `dgl_pdf.py`) e le tabelle di decodifica; il file si carica solo quando si apre la scheda.

Correzioni della DGL (v1.30-beta, 01/12/2026, dalla verifica dell'app di segregazione), da applicare in quest'ordine dopo `build_imdg.py`:

- `sillabazione.py js/imdg.js` – parole spezzate a fine riga nel PDF ("CHLOROPENTAFLUORO- ETHANE" → "CHLOROPENTAFLUOROETHANE"), con la tabella delle decisioni verificate sul Codice (trattino vero o parola unita).
- `colonna2.py js/imdg.js` – pedici e gradi nei nomi (LC50, C2–C12, "23°C").
- `colonna17.py testo.txt js/imdg.js` – colonna 17 ripresa dall'estrazione testuale del Codice dove lettere e cifre coincidono: rimette al loro posto segni meno e gradi (es. UN 2481 "-18°C").
- `verifica_dgl.py testo.txt js/imdg.js` – confronto di tutte le colonne con il testo del Codice (2855 voci su 2860 uguali carattere per carattere; 5 differenze dell'estrazione testuale).
