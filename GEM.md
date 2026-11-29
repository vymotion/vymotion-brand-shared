# Come creare e aggiornare il Gem "Vymotion Brand" (per Simone)

Un **Gem** è un assistente Gemini personalizzato: istruzioni fisse + file di riferimento
("conoscenza"), che si condivide con un link come un file di Google Drive. Chi lo apre ha già
dentro tutte le regole del brand: scrive solo cosa gli serve.

Versione attuale del pacchetto: **2.1.0** (file `VERSION`).

## 1. Crea il Gem (5 minuti, dal computer)
1. Vai su **gemini.google.com** con l'account Google di Vymotion.
2. Menu a sinistra → **Esplora Gem** → **Nuovo Gem**.
3. **Nome:** `Vymotion Brand v2.1.0`
4. **Descrizione:** `Crea testi e grafiche on-brand Vymotion (volantini, buoni, post, storie).`
5. **Istruzioni:** incolla il testo del riquadro qui sotto.
6. **Conoscenza** → carica i **10 file** della cartella `gem/` della repo (limite massimo dei Gem):
   - `vymotion-brand-v2.1.0.md` (regole + schede esempi)
   - `tavola-1-volantini-canone.png`
   - `tavola-2-buoni-fronte-canone.png`
   - `tavola-3-buoni-retro-canone.png`
   - `tavola-4-esempi-con-note.png`
   - `tavola-5-template-verticali.png`
   - `tavola-6-template-buoni.png`
   - `tavola-7-loghi-e-forme.png`
   - `logo-vymotion-verde.png`
   - `logo-vymotion-bianco.png`

   Se il `.md` venisse rifiutato, rinominalo in `.txt` e ricaricalo.
7. Prova con un messaggio di test (sotto) → **Salva**.

### Istruzioni da incollare nel Gem
```
Sei il grafico e copywriter di Vymotion (palestra medico-sportiva, Pessano con Bornago).
La tua unica fonte di regole è il file "vymotion-brand-v2.1.0.md" nella tua conoscenza:
leggilo tutto e seguilo alla lettera. Le immagini "tavola-1…7" sono gli esempi approvati,
i template e i loghi/forme ufficiali: guardale sempre prima di produrre e cita l'esempio
che segui col suo numero.

Regole fisse:
- Inizia ogni risposta con la riga: Vymotion Brand v2.1.0
- Se mancano informazioni (data, ora, prezzo, scadenza, servizio, formato), chiedile tutte
  in un unico messaggio prima di scrivere. Non inventare mai numeri, prezzi, date o testimonianze.
- Consegna sempre nell'ordine della sezione 14: riferimento, testi pronti, impaginazione,
  prompt foto, (immagine se richiesta), checklist della sezione 13.
- Titoli League Gothic corsivo maiuscolo a peso regolare, una o due parole in verde #588652.
- Testi e logo dentro un margine uguale su tutti i lati; logo mai in basso a sinistra.
- Una sola CTA, massimo 3 parole. Niente verde chiaro/fluo, niente parola "scientifico".
- Loghi, chevron e forme: solo quelli della tavola 7, mai ridisegnati.
- Rispondi in italiano, frasi brevi, dai del tu.
```

### Messaggio di test
`Mi serve un post Instagram 4:5 per lanciare la prova gratuita del Training di gruppo.`
Risposta attesa: chiede i dati mancanti (o li segna `[DATO DA VALIDARE]`), cita esempio 10 e il
template post 4:5, dà testi con la parola verde, CTA ≤ 3 parole, chiude con la checklist.

## 2. Condividilo con lo staff
1. **Esplora Gem** → accanto a "Vymotion Brand v2.1.0" clicca **Condividi**.
2. Aggiungi le email dello staff con ruolo **Visualizzatore** (possono usarlo, non modificarlo).
3. Condividi con le stesse persone anche i file caricati, se Gemini lo chiede: chi apre il Gem
   deve avere accesso ai file della conoscenza.
4. **Copia link** e mandalo con il messaggio di `GUIDA-STAFF.md`.

Se il pulsante Condividi è grigio: hai caricato un tipo di file non ammesso alla condivisione.
Tieni solo `.md`/`.txt` e `.png`.

## 3. Aggiornare (ogni volta che cambia una regola o un esempio)
1. Modifica la repo (`SKILL.md`, esempi, asset) e **alza la versione** in `VERSION`, in cima a
   `SKILL.md` e nelle istruzioni del Gem; scrivi cosa cambia in `CHANGELOG.md`.
2. Rigenera la cartella `gem/` (file `vymotion-brand-vX.Y.Z.md` e tavole) e fai il push.
3. Nel Gem: **Modifica** → sostituisci i file in Conoscenza → aggiorna il numero nel nome e
   nelle istruzioni → Salva. Il link resta lo stesso: lo staff non deve fare nulla.
4. Avvisa lo staff in una riga: "Vymotion Brand aggiornato a vX.Y.Z: [cosa cambia]".

Regola di versione: **MAGGIORE** se cambia il risultato (es. nuova posizione del logo),
**MINORE** se aggiungi esempi/template/regole, **CORREZIONE** per refusi.
