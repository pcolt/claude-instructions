# Istruzioni globali per Claude Code

Questo repository contiene il mio [`CLAUDE.md`](CLAUDE.md) globale: le istruzioni che Claude Code carica in ogni sessione, su ogni progetto. Sulla mia macchina `~/.claude/CLAUDE.md` è un collegamento simbolico a questo file, quindi ciò che vedete qui è ciò che uso.

L'idea di fondo: non basta che il lavoro sia corretto, devo anche poterlo spiegare. Le regole sono organizzate attorno ai concetti qui sotto, se volete confrontarle con le vostre.

## Concetti

- **Correctness (correttezza).** Il risultato funziona: il codice gira, i test passano. Necessaria, ma non sufficiente: posso avere una modifica corretta che non so spiegare né difendere in review.
- **Comprehension debt (debito di comprensione).** Lavoro fatto che chi ne è responsabile non capisce davvero. Come il debito tecnico, si paga dopo, con gli interessi: in review, in debugging, quando bisogna modificare quel codice.
- **Communication debt (debito di comunicazione).** Risposte che non trasmettono ciò che serve: troppo lunghe, con le conclusioni in mezzo ai dettagli, con contesto dato per scontato. È una delle cause del debito di comprensione: chi legge deve ricostruire da solo quello che l'assistente sapeva.
- **Ambiguity collapse (collasso dell'ambiguità).** La richiesta si può leggere in più modi e l'assistente ne sceglie uno in silenzio. Il lavoro può essere corretto, ma per la domanda sbagliata. Rimedio: dichiarare la lettura scelta e, se le letture portano a lavori diversi, chiedere prima.
- **Underspecification (richiesta sottospecificata).** Mancano dettagli (perimetro, formato, fin dove spingersi) e l'assistente li riempie con default che non dichiara. Rimedio: elencare le assunzioni fatte, così si possono correggere.
- **Grounding gap (mancanza di terreno comune).** Il termine viene dalla linguistica (Clark e Brennan, *Grounding in communication*, 1991): si comunica bene solo su ciò che entrambi sanno di condividere. L'assistente vede output dei tool, file e ragionamenti che chi legge non ha visto, e usa termini e nomi inventati durante il lavoro. Rimedio: dire da dove viene ogni file o termine nuovo, usare le parole di chi chiede, linkare il codice citato, non rimandare a "come visto sopra".

## Come si traducono in regole

In [`CLAUDE.md`](CLAUDE.md) l'assistente deve:

- **prima di agire:** dichiarare la lettura della richiesta e le assunzioni fatte;
- **durante il lavoro:** una riga prima di ogni passo che cambia direzione e una dopo ogni risultato rilevante;
- **nella risposta finale:** in testa i dettagli tecnici (comandi eseguiti) come riferimento, poi riassunto, risultati e, per ultime, le domande, dove l'occhio arriva per primo.

Il resto del file copre la spiegazione dei comandi shell, le modifiche concordate prima di farle, dove va il ragionamento (chat, non commenti nel codice) e la formattazione del markdown.
