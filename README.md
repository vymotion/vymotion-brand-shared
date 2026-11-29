# Vymotion — brand condiviso

Tutto quello che serve per creare materiale **Vymotion** on-brand con qualsiasi AI
(ChatGPT, Claude, Gemini, Copilot…) o a mano: regole, loghi, forme, font, template ed esempi approvati.

**Versione 2.1.0 · 29 novembre 2026** — il numero è anche in cima a [`SKILL.md`](SKILL.md).

| | |
|---|---|
| [`GUIDA-STAFF.md`](GUIDA-STAFF.md) | **da qui parte lo staff**: prompt d'avvio, file da allegare, messaggio pronto |
| [`SKILL.md`](SKILL.md) | le regole complete: **l'unico file che l'AI deve leggere** |
| [`esempi/`](esempi/INDEX.md) | 13 grafiche approvate con le schede "cosa notare" |
| [`gem/`](gem/) | i 10 file da allegare a qualsiasi AI (o da salvare in un Progetto ChatGPT/Claude o in un Gem) |
| [`template/`](template/) | volantino A5, buono fronte/retro, post 4:5 (HTML pronti da compilare) |
| [`assets/`](assets/) | loghi, chevron e forme (SVG + PNG), font League Gothic corsivo |
| [`token/`](token/) | colori, font e misure come variabili CSS/JSON, per chi scrive codice |
| [`GEM.md`](GEM.md) | (facoltativo) come creare e condividere un Gem di Gemini |
| [`VERSION`](VERSION) · [`CHANGELOG.md`](CHANGELOG.md) | versione attuale e storico delle modifiche |

## Perché il risultato non cambia da un'AI all'altra
1. **Un solo file di regole**, tutto in chiaro, senza rimandi.
2. **Le forme sono file**: l'AI le posiziona, non le disegna.
3. **Template** con le posizioni fisse: l'AI cambia solo testi e foto.
4. **Esempi approvati** con le misure ricavate (chevron, fasce, pannelli).
5. **Checklist finale** uguale per tutte le AI.

## Come usarlo

### Con qualsiasi AI (il modo standard)
Incolla all'inizio della chat il **prompt d'avvio** di [`GUIDA-STAFF.md`](GUIDA-STAFF.md), che fa
leggere all'AI `https://raw.githubusercontent.com/vymotion/vymotion-brand-shared/main/SKILL.md`.
Per le grafiche, o se l'AI non apre i link, allega anche i file di [`gem/`](gem/).
Tutto il pacchetto in un clic: https://github.com/vymotion/vymotion-brand-shared/archive/refs/heads/main.zip

### Salvato una volta (Progetto ChatGPT o Claude, GPT personalizzato, Gem)
Istruzioni = prompt d'avvio; file/conoscenza = cartella `gem/`. Per Gemini c'è la guida passo
passo in [`GEM.md`](GEM.md).

### Da terminale (Claude Code, Gemini CLI, Cursor)
Clona la repo e indica *"usa SKILL.md"*.

### Con i template
Apri un file di `template/` nel browser (dalla repo clonata o scaricata), chiedi all'AI di
compilare **solo** gli spazi `data-slot`, sostituisci `FOTO.jpg`, esporta (screenshot a misura o
stampa in PDF).

## Come si aggiorna
- Questa repo è l'**unica fonte**. Le copie salvate in Progetti, GPT o Gem si ricaricano dopo ogni versione.
- Regola cambiata → nuova versione in `VERSION` e `SKILL.md` + riga in [`CHANGELOG.md`](CHANGELOG.md) + nuova release.
- Nuova grafica approvata → PNG in `esempi/approvati/` + scheda in `esempi/INDEX.md`.

## Licenza
Vedi [`LICENSE.md`](LICENSE.md): marchio, loghi, grafiche e foto sono di Vymotion e **non** sono
liberamente riutilizzabili; i font sono sotto SIL Open Font License.
