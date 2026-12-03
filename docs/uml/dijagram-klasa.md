# Dijagram klasa

Prikazuje glavne entitete sistema i kako su povezani. Iz njega se u 2. nedelji izvodi baza podataka.

- Čitalac **rezerviše naslov**, a **pozajmljuje se fizički primerak** tog naslova.
- Naslov može imati više autora, a autor više naslova (veza više-prema-više).

```mermaid
classDiagram
    class Korisnik {
        ime
        email
        uloga
    }
    class Naslov {
        naziv
        tip
        brojToma
    }
    class Autor {
        ime
        prezime
    }
    class Serija {
        naziv
    }
    class Primerak {
        inventarskiBroj
    }
    class Pozajmica {
        datumIzdavanja
        rokVracanja
        datumVracanja
    }
    class Rezervacija {
        status
    }

    Serija "1" --> "0..*" Naslov : sadrži tomove
    Naslov "0..*" -- "1..*" Autor : napisali
    Naslov "1" --> "0..*" Primerak : ima
    Primerak "1" --> "0..*" Pozajmica : izdaje se
    Korisnik "1" --> "0..*" Pozajmica : pozajmljuje
    Korisnik "1" --> "0..*" Rezervacija : pravi
    Naslov "1" --> "0..*" Rezervacija : rezerviše se
```
