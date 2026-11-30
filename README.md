# MedLab

Sistema software in Java per la gestione di un laboratorio di analisi cliniche: prenotazione dei test nelle varie sedi, profili dei pazienti, referti, recensioni e report periodici.

Progetto del corso di Ingegneria del Software (Laurea Magistrale in Ingegneria Informatica, A.A. 2024/25), sviluppato in quattro iterazioni: casi d'uso, modello di dominio, diagrammi UML di classi e di sequenza, test unitari e di sistema.

## Struttura del repository

- `01_ideazione` e `02_elaborazione_1` ... `05_elaborazione_4`: documentazione delle fasi del progetto
- `documentoCompleto`: documento finale
- `src/main`: codice Java
- `src/test`: test

## Pattern di progettazione utilizzati

Observer, Decorator, Factory, State e Proxy.

## Autori

Progetto svolto in gruppo da [Giorgia Arena](https://github.com/ArenaGiorgia), Alessio Tornabene e Giorgia Maria Musumeci. Il repository originale è `ArenaGiorgia/Medlab`; questa è una copia con lo stesso storico dei commit.

### Contributi di Alessio Tornabene

- Classe centrale `Medlab` e logica dei casi d'uso
- Classi `Paziente`, `Sede`, `Prenotazione`, `Esame` e `PersonaleLaboratorio`
- Pattern Decorator per i controlli sugli esami (`EsameDecorator`)
- Applicazione di avvio `App`

Il resto del sistema è stato sviluppato insieme al gruppo.
