# Matricola

Prototipo di webapp per studenti degli ultimi due anni di liceo che vogliono capire cosa fare dopo il diploma e prepararsi all'università. Funziona da browser, anche su telefono: niente app store.

- **Account**: registrazione con nome, cognome, email, liceo frequentato e password. Progressi, storico e flashcard restano salvati.
- **Home**: cosa hai fatto, dove eri rimasto, prossima lezione e la serie di giorni consecutivi di utilizzo (streak).
- **Studia**: lezioni ed esercitazioni per materia in stile summer school, allenamento con domande a crocette e aperte, flashcard.
- **Test**: esami dei corsi (es. Microeconomia, Statistica) e test d'ammissione, divisi per università. Modalità con correzione, modalità come all'esame con timer, flashcard per l'orale.
- **Risposte aperte e a voce**: lo studente scrive o detta la risposta (riconoscimento vocale gratuito del browser, Web Speech API: Chrome, Edge, Safari). La risposta è confrontata con i concetti chiave della risposta attesa; si vedono i concetti trovati, quelli mancanti e la risposta attesa.
- **Fonti**: ogni domanda e flashcard cita una fonte pubblica e ufficiale (CISIA, Senato, Normattiva, BCE, ISTAT, OpenStax/Rice University).
- **Tema**: chiaro oppure Notte (nero, blu e viola).
- **Gestione materiali** (`admin.html`): per le email nella tabella `admins` di Supabase. Lezioni, esami, domande a crocette e aperte, flashcard e fonti; si sceglie cosa è visibile nell'app.

Pagine statiche pubblicate con GitHub Pages; i dati arrivano da Supabase con la chiave pubblicabile. Le regole RLS permettono agli studenti di leggere e scrivere solo i propri progressi e agli admin di modificare i contenuti.

I contenuti sono di esempio: le domande sono scritte a partire dalle fonti citate, non sono domande reali d'esame.

Link pubblico: https://edoardo-spec.github.io/matricola-prototipo/
