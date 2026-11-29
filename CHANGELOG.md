# Changelog

Versione MAGGIORE.MINORE.CORREZIONE: maggiore = una regola cambia il risultato; minore = regola,
asset o esempio aggiunto; correzione = refuso.

## 2.1.0 · 2026-11-29 — correzioni di Simone sulle prove
- League Gothic sempre a peso regolare: i titoli dei template erano ingrossati dal grassetto
  simulato del browser (`<h1>`); aggiunti `font-weight: 400` e `font-synthesis: none`.
- Nuova regola 6.2: margine uguale sui quattro lati per testi e logo; possono uscire solo chevron,
  forme, foto e fondi. Template corretti (volantino chiaro: indirizzo e telefono erano troppo
  vicini al bordo inferiore; logo e titolo del volantino rientrati nel margine).
- Logo: ammesso in alto a sinistra, al centro, a destra, o in basso a destra; mai in basso a
  sinistra (salvo footer di sito ed email); sempre lontano dalla CTA.
- CTA: una sola, massimo 3 parole. Post 4:5 rifatto: logo in alto, CTA "Scrivici PROVA".
- Versione tracciata: file `VERSION`; ogni risposta dell'AI inizia con `Vymotion Brand v2.1.0`.
- Nuova sezione 14 "Cosa consegnare" e nota per Gem/GPT.
- Pacchetto `gem/` (10 file: regole + schede in un file, 7 tavole, 2 loghi), `GEM.md` e `GUIDA-STAFF.md`.

## 2.0.0 · 2026-11-26 — repo pubblica, regole ricavate dalle grafiche approvate
- Nuova repo pubblica `vymotion/vymotion-brand-shared`, separata dal brain interno; link diretti a
  ogni file.
- 13 esempi approvati con schede: canone di novembre (volantini inaugurazione, buoni) e
  esempi precedenti con note su cosa non imitare.
- Regole riscritte sugli esempi:
  - chevron: accanto al badge alla stessa altezza; in alto a sinistra sulla foto; al bordo destro
    fuori per ~30%; massimo due gruppi; bianche sulla fascia verde;
  - nuovi mattoni: fascia titolo 3°, pannello foto obliquo 18°, pannello verde del retro,
    barra obliqua, nastro d'angolo (solo buoni);
  - foto: a tutto campo in alto o in pannello obliquo, desaturate o B/N; la cornice a quadrilatero
    resta solo per sito e app;
  - verde fino a circa un terzo della superficie; vietato il verde chiaro/fluo;
  - titoli con ombra netta su fascia verde e su scuro; esclamativo ammesso nei titoli d'evento.
- Template rifatti sugli esempi: volantino A5 (scuro/chiaro), buono fronte, buono retro, post 4:5.

## 1.0.0 · 2026-11-26
- Prima versione nel brain interno (`vymotion-brain/skills/vymotion-brand-shared`), scritta dalle
  regole del sito prima di vedere le grafiche approvate. Sostituita dalla 2.0.0.
