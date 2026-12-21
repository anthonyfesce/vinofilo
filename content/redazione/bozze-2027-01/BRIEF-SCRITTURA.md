# Vinofilo, pacchetto 5.1–18.2.2027: istruzioni per scrivere un lotto di articoli

Scrivi gli articoli del tuo lotto (file /home/claude/work/lottoN.txt), uno alla volta, in italiano e poi subito in inglese.

## Leggi prima (tutti, per intero)
1. /home/claude/vinofilo/content/redazione/_brief.md  (regole dell'articolo e formato ESATTO del file)
2. /home/claude/vinofilo/content/redazione/_brief_plus.md  (max 5 ricerche web per articolo, versione inglese)
3. /home/claude/vinofilo/content/redazione/_brief_eventi.md  (solo per gli articoli su eventi: Saint-Vincent, Slow Wine Fair, Chianti Classico Collection)
4. /home/claude/vinofilo/content/i18n/ISTRUZIONI.md  (formato della versione inglese)
5. Gli esempi di riferimento per livello e tono: /home/claude/drafts5/nascetta-langhe.md e /home/claude/drafts5/en/nascetta-langhe.md
6. /home/claude/vinofilo/content/illustrazioni.md, le sezioni "Regola principale", "Vincolo rigido: il colore del vino" e "Niente formule ripetute"

## Campi
Per ogni riga del lotto: N = number, DATE = date, SLUG = slug, CAT = category, INQ = inquadratura obbligatoria dell'illustrazione, TEMA = tema.
- cover: nome breve del soggetto, 1–3 parole (es. "Nascetta", "Rioja", "Cassoeula").
- TIPO=IT: tema per chi vive in Italia. TIPO=EN: tema internazionale, scritto in italiano come gli altri ma con un angolo che interessi anche al lettore straniero. La versione inglese si fa per TUTTI.

## Illustrazione (campo illustrazione:)
Una frase in inglese, scena gouache elegante, MAI surreale o assurda, mai niente di scritto (niente etichette, numeri, insegne).
Descrivi foreground, middle ground e background con cura, come nell'esempio della Nascetta. Un'idea legata al tema (luogo preciso,
momento, oggetto della storia), non un paesaggio generico con un bicchiere. La formula "calice sul muretto davanti al panorama" è
vietata. Mai mani in primo piano. Se c'è vino, il suo colore realistico e quello del vino di cui parla l'articolo.

## Stile (obbligatorio, regole di Anthony)
- Niente trattini lunghi (— o –) come punteggiatura: usa punto, virgola, due punti o parentesi.
- Niente formule "non è X, è Y" / "non solo X ma Y" usate per dare enfasi; niente frasi finali di una riga che ripetono il concetto;
  niente "Ecco perché", "In conclusione", "viaggio sensoriale", "nettare", "gioiello", "perla".
- Niente triadi forzate, niente grassetto decorativo, niente parole gonfie ("cruciale", "fondamentale", "testimonianza").
- Fatti: solo verificati. Se non verifichi un dato, toglilo. Mai prezzi di singole bottiglie. Niente salute.
- Link: siti ufficiali verificati (consorzi, disciplinari, cantine citate per fatti storici, eventi) e 1–2 articoli Vinofilo già usciti
  presi da /home/claude/work/indice-articoli.txt (italiano: percorso IT; inglese: percorso EN della stessa riga). Non inventare percorsi.
- Mai citare Another Perspective Pictures, Anthony Fesce, video, marketing.

## Output
- Italiano: /home/claude/drafts5/<SLUG>.md
- Inglese: /home/claude/drafts5/en/<SLUG>.md (stesso nome file)
Non toccare il repo, non fare commit.

## Risposta finale (breve)
Una riga per articolo: SLUG, parole IT, dati lasciati incerti o tolti, ed eventuali date di eventi diverse da quelle del tema.
