# Matricola

Prototipo dimostrativo di un'app per studenti degli ultimi due anni di liceo che vogliono capire cosa fare dopo il diploma e prepararsi ai test di ammissione.

- **Studia**: lezioni ed esercitazioni per materia, in stile summer school.
- **Test**: esami dei corsi (es. Microeconomia, Statistica) e test d'ammissione, divisi per università, con correzione e spiegazioni.
- **Account**: registrazione con nome, cognome e password; lezioni completate e storico delle simulazioni restano salvati.
- **Gestione materiali** (`admin.html`): per le email nella tabella `admins` di Supabase. Si creano e modificano lezioni, esami e domande, e si sceglie cosa è visibile nell'app.
- **Atenei**: università, corsi e test di accesso.

Pagine statiche pubblicate con GitHub Pages; i dati arrivano da Supabase con la chiave pubblicabile. Le regole RLS permettono agli studenti di scrivere solo i propri progressi e agli admin di modificare i contenuti.

Tutti i contenuti sono di esempio: le domande sono scritte nello stile dei test ufficiali, non sono domande reali d'esame.

Link pubblico: https://edoardo-spec.github.io/matricola-prototipo/
