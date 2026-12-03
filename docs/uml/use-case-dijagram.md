# Dijagram slučajeva korišćenja

Prikazuje ko (aktor) šta može da radi u aplikaciji. Čitalac može sve što i gost, a administrator sve što i bibliotekar.

```mermaid
flowchart LR
    gost([Gost])
    citalac([Čitalac])
    bibl([Bibliotekar])
    admin([Administrator])

    gost --> g1(Pregled i pretraga kataloga)
    gost --> g2(Registracija i prijava)

    citalac --> c1(Rezervacija naslova)
    citalac --> c2(Pregled svojih pozajmica)
    citalac --> c3(Lista želja i recenzije)

    bibl --> b1(Izdavanje i vraćanje)
    bibl --> b2(Obrada rezervacija)
    bibl --> b3(Unos naslova i primeraka)

    admin --> a1(Upravljanje korisnicima)
    admin --> a2(Statistika)
    admin --> a3(Moderacija recenzija)
```
