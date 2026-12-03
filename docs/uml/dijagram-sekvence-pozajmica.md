# Dijagram sekvence: rezervacija, izdavanje i vraćanje

Prikazuje redosled koraka od rezervacije do vraćanja naslova.

```mermaid
sequenceDiagram
    actor C as Čitalac
    actor B as Bibliotekar
    participant A as Aplikacija
    participant DB as Baza

    C->>A: Rezerviši naslov
    A->>DB: Sačuvaj rezervaciju
    A-->>C: Rezervacija je primljena

    B->>A: Izdaj naslov
    A->>DB: Sačuvaj pozajmicu (rok 14 dana)
    A-->>B: Naslov je izdat

    B->>A: Vrati naslov
    A->>DB: Upiši datum vraćanja
    A-->>B: Vraćanje je evidentirano
```
