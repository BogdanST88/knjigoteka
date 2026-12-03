# Izveštaj – 1. nedelja: specifikacija zahteva i UML dijagrami

**Projekat:** Knjigoteka · **Tim:** BiT (Bogdan Stanković, Tamara Strahinjić)
**Predviđeno planom:** „1. nedelja – specifikacija zahteva i UML dijagrami.“

---

## 1. Cilj nedelje
Pre programiranja precizno definisati **šta** aplikacija treba da radi i kako su njeni delovi povezani, da bi se u narednim nedeljama gradilo prema jasnom dogovoru. Ovaj korak razrađuje Predlog projekta (`docs/Knjigoteka-Predlog-projekta.pdf`) do nivoa na kome se iz svakog zahteva može izvesti konkretna funkcija.

## 2. Šta je urađeno

### 2.1 Specifikacija zahteva (`docs/specifikacija-zahteva.md`)
- **Tipovi korisnika** i njihova ovlašćenja: gost, čitalac, bibliotekar, administrator.
- **27 funkcionalnih zahteva** (FZ-01 do FZ-27) po korisniku, svaki sa oznakom u kojoj se nedelji plana realizuje. Time je plan iz predloga projekta povezan sa konkretnim funkcijama.
- **14 poslovnih pravila** (PR-01 do PR-14): rok pozajmice 14 dana, najviše 3 aktivne pozajmice, izračunavanje dostupnosti umesto njenog čuvanja, pravila rezervacija i recenzija…
- **Nefunkcionalni zahtevi:** tehnologije, bezbednost, responzivnost, jezik, prenosivost.
- **Podaci koje sistem čuva** i četiri planirane veze više-prema-više.
- **Van opsega:** e-pošta, slike korica, čitanje e-izdanja, naplata, mobilna aplikacija.

### 2.2 UML dijagrami (`docs/uml/`)
Napisani u Mermaid sintaksi, pa se prikazuju direktno na GitHub-u i mogu se menjati kao tekst.

| Dijagram | Fajl | Šta prikazuje |
|---|---|---|
| Slučajevi korišćenja | `use-case-dijagram.md` | četiri aktera (gost, čitalac, bibliotekar, administrator) i šta svaki od njih radi u aplikaciji |
| Klase | `dijagram-klasa.md` | glavni entiteti (korisnik, naslov, autor, serija, primerak, pozajmica, rezervacija) i veze među njima |
| Sekvenca | `dijagram-sekvence-pozajmica.md` | kratak tok rezervacija → izdavanje → vraćanje |

### 2.3 Ostalo
`README.md` sa opisom projekta, tehnologijama i planom po nedeljama; `.gitignore`.

## 3. Ključne odluke
1. **Naslov i primerak su različiti pojmovi.** Čitalac rezerviše naslov, a pozajmljuje se fizički primerak – inače ne bi mogla da postoji više primeraka iste knjige.
2. **Serije i tomovi:** svaki tom mange je poseban naslov sa brojem toma i serijom; tako čitalac vidi koji je tom slobodan (problem iz predloga projekta).
3. **Dostupnost se izračunava**, ne čuva.
4. **Uloga autora je deo veze Naslov ↔ Autor** – kod mangi je isti čovek često i pisac i ilustrator, a kod prevoda postoji i prevodilac.
5. **Četiri veze više-prema-više** ispunjavaju uslov zadatka i istovremeno služe stvarnim funkcijama.

## 4. Rizici uočeni u ovoj nedelji
- Manje iskustva sa PHP-om i bazama – zato je 2. nedelja posvećena samo bazi i prijavi.
- Usklađivanje rada u paru – zato su zahtevi numerisani (FZ, PR), pa je jasno ko radi koji deo.

## 5. Plan za 2. nedelju
Projektovanje baze (relacioni model, ER dijagram, SQL šema sa test podacima), povezivanje na bazu, registracija, prijava, odjava i kontrola pristupa po ulogama.
