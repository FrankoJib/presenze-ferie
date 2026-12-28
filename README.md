# Presenze e ferie

App per il telefono che tiene traccia di giornate di lavoro, orari di entrata e uscita, straordinari, ferie e permessi, e li confronta con la busta paga.

## Installarla su Android

1. Apri il link dell'app con **Chrome** sul telefono.
2. Tocca il menu ⋮ e scegli **Aggiungi a schermata Home** (oppure **Installa app**).
3. L'icona compare tra le app. Funziona anche senza internet.

## Primo avvio: importa i tuoi dati

Vai in **Impostazioni → Ripristina da file** e scegli il file `presenze-backup.json`.
Contiene impostazioni, saldi di ferie e permessi, giornate e buste già inserite. Non va caricato in questo repository: i dati personali restano fuori da GitHub.

I dati restano solo sul telefono. Ogni tanto usa **Scarica backup** e conserva il file.

## Cosa fa

- **Oggi**: non serve timbrare. Ogni giorno feriale conta da solo come giornata normale (orario abituale); con "+30 min straordinario" segni lo straordinario del giorno.
- **Giornate automatiche**: si attivano in Impostazioni scegliendo da quale data partire.
- **Mese**: calendario con ufficio, ferie, permessi (anche a ore), malattia e festivi. Il sabato lavorato conta tutto come straordinario. Riepilogo del mese in PDF.
- **Saldi**: ferie e permessi disponibili, maturazione mensile e giorni già programmati.
- **Busta**: confronto tra i tuoi conti e la busta paga (ore, straordinari, importo, buoni pasto, saldi).
- Straordinari a blocchi di 30 minuti, pagati il mese dopo, come nella busta.
