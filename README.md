# Vymotion — brand condiviso

Tutto quello che serve per creare materiale **Vymotion** on-brand con qualsiasi AI
(Claude, Gemini, ChatGPT…) o a mano: regole, loghi, forme, font, template ed esempi approvati.

**Versione 2.1.0 · 29 novembre 2026** — il numero è anche in cima a [`SKILL.md`](SKILL.md).

| | |
|---|---|
| [`SKILL.md`](SKILL.md) | le regole complete: **l'unico file che l'AI deve leggere** |
| [`esempi/`](esempi/INDEX.md) | 13 grafiche approvate con le schede "cosa notare" |
| [`template/`](template/) | volantino A5, buono fronte/retro, post 4:5 (HTML pronti da compilare) |
| [`assets/`](assets/) | loghi, chevron e forme (SVG + PNG), font League Gothic corsivo |
| [`token/`](token/) | colori, font e misure come variabili CSS/JSON, per chi scrive codice |
| [`gem/`](gem/) | i 10 file pronti da caricare in un Gem di Gemini (o in un GPT) |
| [`GEM.md`](GEM.md) | come creare, condividere e aggiornare il Gem |
| [`GUIDA-STAFF.md`](GUIDA-STAFF.md) | messaggio e istruzioni d'uso per lo staff |
| [`VERSION`](VERSION) · [`CHANGELOG.md`](CHANGELOG.md) | versione attuale e storico delle modifiche |

## Perché il risultato non cambia da un'AI all'altra
1. **Un solo file di regole**, tutto in chiaro, senza rimandi.
2. **Le forme sono file**: l'AI le posiziona, non le disegna.
3. **Template** con le posizioni fisse: l'AI cambia solo testi e foto.
4. **Esempi approvati** con le misure ricavate (chevron, fasce, pannelli).
5. **Checklist finale** uguale per tutte le AI.

## Come usarlo

### Con un link (qualsiasi AI che legge il web)
Scrivi all'AI:
> Segui alla lettera le regole del brand Vymotion in
> https://raw.githubusercontent.com/vymotion/vymotion-brand-shared/main/SKILL.md
> e guarda gli esempi elencati lì. Poi crea: [cosa ti serve].

### Gemini (Gem) — il modo consigliato per lo staff
Istruzioni complete in [`GEM.md`](GEM.md); i file da caricare sono in [`gem/`](gem/).

### ChatGPT (GPT personalizzato o Progetto)
Come per Gemini: stessi file, stessa istruzione.

### Claude
App: aggiungi la cartella come skill (zip della repo) o i file a un Progetto.
Claude Code / Gemini CLI / Cursor: clona la repo e indica *"usa SKILL.md"*.

### Con i template
Apri un file di `template/` nel browser (dalla repo clonata o scaricata), chiedi all'AI di
compilare **solo** gli spazi `data-slot`, sostituisci `FOTO.jpg`, esporta (screenshot a misura o
stampa in PDF).

## Come si aggiorna
- Questa repo è l'**unica fonte**. Le copie su Gem e GPT si ricaricano dopo ogni versione.
- Regola cambiata → nuova versione in `SKILL.md` + riga in [`CHANGELOG.md`](CHANGELOG.md).
- Nuova grafica approvata → PNG in `esempi/approvati/` + scheda in `esempi/INDEX.md`.

## Licenza
Vedi [`LICENSE.md`](LICENSE.md): marchio, loghi, grafiche e foto sono di Vymotion e **non** sono
liberamente riutilizzabili; i font sono sotto SIL Open Font License.
