Scrivi UN articolo in italiano per "Vinofilo" (vinofilo.com), rivista online sul vino dal taglio elegante ma vivace (pensa a Club Oenologique con l'ironia di Noble Rot). Il blog parla SOLO di vino: niente video, niente marketing, niente aziende di produzione video.

REGOLE
- 800–1.200 parole. Tono con un punto di vista, colto ma leggibile, mai da brochure. Niente frasi fatte ("viaggio sensoriale", "esperienza unica", "nettare degli dei").
- Fatti: verifica con WebSearch/WebFetch date, numeri, disciplinari, nomi. Se un dato non è verificabile non usarlo, oppure dichiaralo incerto nel testo. Niente citazioni inventate, niente assaggi in prima persona, niente consigli di acquisto di marchi specifici (puoi citare produttori solo per fatti storici documentati).
- Prezzi: niente prezzo di singole bottiglie o marchi. Se il tema lo richiede puoi indicare FASCE di prezzo per tipologia/denominazione ("di solito tra X e Y euro sullo scaffale"), solo se trovi riscontri, presentandole come indicative.
- Salute: nessuna affermazione su benefici del vino per la salute.
- Scrivi con parole tue, non copiare dalle fonti.
- Link (regola della redazione del 9.11.2026, sostituisce il vecchio "niente link esterni"): cita marchi, aziende ed eventi con il nome
  corretto e linkali al loro sito ufficiale (URL verificato), e in generale usa più link in uscita verso fonti ufficiali: consorzi,
  disciplinari, pagine della casa, pagine degli eventi. Formato Markdown [testo](https://...). Si possono linkare anche articoli
  Vinofilo con /articles/AAAA.MM.GG/slug/ (in traduzione: /<lingua>/articles/AAAA.MM.GG/<slug tradotto>/): se il bersaglio non è
  ancora uscito, build.py mostra solo il testo finché non esce.
- Struttura: attacco forte (mai "In questo articolo"), 3–5 sezioni con titoli ## brevi, chiusura con un'opinione.
- Usa l'apostrofo dritto ' e le lettere accentate vere (è, più, perché), mai e' o piu'.

OUTPUT: salva con Write in <cartella bozze>/{SLUG}.md con questo formato ESATTO (ogni campo su una riga sola):
---
date: {DATE}
number: {N}
title: <titolo accattivante, max 70 caratteri>
description: <una frase per Google, max 155 caratteri>
category: {CAT}
cover: {COVER}
slug: {SLUG}
illustrazione: <in inglese, una frase: soggetto di un dipinto gouache elegante e poetico che RIEMPIE TUTTO IL RIQUADRO. Inquadratura obbligatoria: {INQ}. Niente testo né etichette leggibili, niente mani in primo piano. Se c'è vino nel bicchiere, scrivi il suo colore realistico (es. "pale straw-yellow white wine", "deep ruby red wine", "salmon-pink rosé").>
---
<corpo in markdown, senza ripetere il titolo come # H1>

Rispondi alla fine solo con: titolo, numero di parole, ed eventuali dati che hai lasciato incerti.

TEMA: {TEMA}
