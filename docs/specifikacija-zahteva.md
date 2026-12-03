# Specifikacija zahteva – Knjigoteka

| | |
|---|---|
| **Projekat** | Knjigoteka – veb aplikacija za online pozajmicu knjiga i mangi |
| **Tim** | BiT: Bogdan Stanković (2434/26), Tamara Strahinjić (2227/26) |
| **Verzija dokumenta** | 1.0 |
| **Osnova** | Predlog projekta (`docs/Knjigoteka-Predlog-projekta.pdf`) |

---

## 1. Uvod

### 1.1 Svrha dokumenta
Dokument precizno definiše šta aplikacija **Knjigoteka** treba da radi: ko su njeni korisnici, koje funkcije im stoje na raspolaganju, koja poslovna pravila važe i koja se tehnička ograničenja moraju poštovati. Na osnovu njega se u narednim nedeljama projektuje baza podataka (nedelja 2) i implementiraju funkcionalnosti (nedelje 3 i 4), a u poslednjoj nedelji proverava da li je sve što je ovde navedeno zaista ispunjeno (nedelja 5).

### 1.2 Problem koji se rešava
U manjim bibliotekama i čitaonicama evidencija knjiga, mangi i pozajmica često se vodi ručno ili u tabelama. Čitaoci zato ne znaju da li je željeni naslov trenutno slobodan, bibliotekari teško prate rokove vraćanja i kašnjenja, a mange koje izlaze u serijama od više tomova teško se vode u klasičnim katalozima – čitalac ne zna koji tom je slobodan.

### 1.3 Predloženo rešenje
Veb aplikacija koja objedinjuje katalog knjiga i mangi, proveru dostupnosti, rezervacije, evidenciju pozajmica, recenzije i praćenje serija, sa posebnim interfejsom za svaki tip korisnika.

---

## 2. Korisnici sistema

| Korisnik | Opis | Ovlašćenja |
|---|---|---|
| **Gost** | Posetilac koji se nije prijavio | Pregleda katalog, pretražuje i filtrira, otvara detalje naslova i serije, registruje se i prijavljuje |
| **Čitalac** | Registrovani član biblioteke | Sve što i gost + rezervacije, pregled svojih pozajmica, lista želja, praćenje serija, recenzije, obaveštenja |
| **Bibliotekar** | Zaposleni koji vodi fond i izdavanje | Vođenje kataloga i primeraka, izdavanje i vraćanje naslova, obrada rezervacija, pregled kašnjenja |
| **Administrator** | Nadgleda rad cele aplikacije | Sve što i bibliotekar + upravljanje nalozima i ulogama, moderacija recenzija, statistika |

---

## 3. Funkcionalni zahtevi

Kolona „Nedelja“ pokazuje u kojoj nedelji plana realizacije se zahtev implementira.

### 3.1 Gost

| ID | Zahtev | Nedelja |
|---|---|---|
| FZ-01 | Pregled kataloga naslova (knjige i mange) sa oznakom da li je naslov slobodan ili zauzet | 3 |
| FZ-02 | Pretraga kataloga po nazivu naslova ili imenu autora | 3 |
| FZ-03 | Filtriranje po tipu, žanru i dostupnosti („samo slobodni“) i sortiranje (po nazivu, novo, ocena) | 3 |
| FZ-04 | Detalji naslova: opis, autori sa ulogama (pisac, ilustrator, prevodilac), žanrovi, broj slobodnih primeraka, recenzije i prosečna ocena, ostali tomovi serije | 3 |
| FZ-05 | Pregled serija i njihovih tomova, sa oznakom koji su tomovi trenutno slobodni | 3 |
| FZ-06 | Registracija novog korisnika | 2 |
| FZ-07 | Prijava i odjava | 2 |

### 3.2 Čitalac

| ID | Zahtev | Nedelja |
|---|---|---|
| FZ-08 | Rezervacija naslova i otkazivanje rezervacije | 3 |
| FZ-09 | Pregled aktivnih pozajmica sa rokovima vraćanja i upozorenjem kada pozajmica kasni | 3 |
| FZ-10 | Istorija čitanja (vraćene pozajmice) | 3 |
| FZ-11 | Lista želja | 3 |
| FZ-12 | Praćenje serija | 3 |
| FZ-13 | Ocenjivanje i recenziranje naslova koje je čitalac pozajmio | 3 |
| FZ-14 | Obaveštenja: novi tom praćene serije, vraćen rezervisan naslov, preuzeta pozajmica, odbijena rezervacija, promena uloge (prikaz u nedelji 3, a slanje obaveštenja koje pokreću radnje bibliotekara i administratora u nedelji 4) | 3–4 |

### 3.3 Bibliotekar

| ID | Zahtev | Nedelja |
|---|---|---|
| FZ-15 | Pregledna strana: aktivne pozajmice, kašnjenja, rezervacije na čekanju, broj slobodnih primeraka | 4 |
| FZ-16 | Izdavanje naslova čitaocu | 4 |
| FZ-17 | Evidencija vraćanja | 4 |
| FZ-18 | Produženje roka vraćanja | 4 |
| FZ-19 | Obrada rezervacija (izdaj / odbij) | 4 |
| FZ-20 | Unos i izmena naslova sa autorima (uključujući ulogu autora) i žanrovima | 4 |
| FZ-21 | Upravljanje fizičkim primercima: dodavanje, stanje (dobro / oštećeno), otpis | 4 |
| FZ-22 | Upravljanje autorima, žanrovima i serijama | 4 |
| FZ-23 | Pregled čitalaca koji kasne sa vraćanjem | 4 |

### 3.4 Administrator

| ID | Zahtev | Nedelja |
|---|---|---|
| FZ-24 | Sve funkcije bibliotekara | 4 |
| FZ-25 | Statistika: broj korisnika i fonda, pozajmice po mesecima, knjige naspram mangi, najčitaniji i najbolje ocenjeni naslovi, najaktivniji čitaoci, kašnjenja | 4 |
| FZ-26 | Upravljanje korisnicima: promena uloge, blokiranje i odblokiranje | 4 |
| FZ-27 | Moderacija recenzija: sakrivanje i brisanje | 4 |

---

## 4. Poslovna pravila

| ID | Pravilo |
|---|---|
| PR-01 | Pozajmica traje **14 dana** (vrednost se podešava na jednom mestu u konfiguraciji). |
| PR-02 | Čitalac može istovremeno da ima najviše **3 aktivne pozajmice**. |
| PR-03 | Svaki novi nalog dobija ulogu **čitalac**. Ulogu bibliotekara ili administratora dodeljuje isključivo administrator. |
| PR-04 | Blokiran korisnik ne može da se prijavi, a ako bude blokiran dok je prijavljen, odjavljuje se pri sledećem zahtevu. |
| PR-05 | Dostupnost se ne čuva kao podatak nego se **izračunava**: primerak je slobodan ako je aktivan i nema nevraćenu pozajmicu; naslov je slobodan ako ima bar jedan slobodan primerak. |
| PR-06 | Čitalac ne može imati dve aktivne rezervacije istog naslova. |
| PR-07 | Rezervacija ima status: aktivna, realizovana (naslov je izdat), odbijena (odbio je bibliotekar) ili otkazana (otkazao je čitalac). |
| PR-08 | Produženje roka dodaje još 14 dana, a pozajmica koja već kasni ne može se produžiti. |
| PR-09 | Primerak koji je trenutno pozajmljen ne može se otpisati. Otpis je „meki“ – primerak ostaje u evidenciji, ali se više ne izdaje. |
| PR-10 | Recenziju može da ostavi samo čitalac koji je naslov pozajmio, jednu po naslovu (ponovno slanje menja postojeću). Ocena je od 1 do 5. |
| PR-11 | Naslov mora imati bar jednog autora. Broj toma ima smisla samo ako je naslov deo serije. |
| PR-12 | Administrator ne može da menja sopstveni nalog (uloga, blokiranje), da ne bi slučajno ostao bez pristupa. |
| PR-13 | Kada se vrati naslov koji je neko rezervisao, prvi čitalac na čekanju (najstarija aktivna rezervacija) dobija obaveštenje. |
| PR-14 | Kada se doda novi tom serije, svi čitaoci koji prate tu seriju dobijaju obaveštenje. |

---

## 5. Nefunkcionalni zahtevi

| ID | Zahtev |
|---|---|
| NZ-01 | **Tehnologije:** frontend HTML, CSS i JavaScript; backend PHP; baza MySQL; lokalno okruženje XAMPP (Apache, PHP, MySQL / phpMyAdmin). |
| NZ-02 | **Bezbednost:** lozinke se čuvaju heširane; upiti ka bazi su pripremljeni (zaštita od SQL injection-a); korisnički unos se bezbedno ispisuje (zaštita od XSS-a); sve forme imaju CSRF token; svaka zaštićena stranica proverava ulogu. |
| NZ-03 | **Responzivnost:** interfejs se prilagođava i mobilnim uređajima. |
| NZ-04 | **Jezik:** korisnički interfejs je na srpskom jeziku. |
| NZ-05 | **Preglednost:** svaki tip korisnika ima poseban, jednostavan interfejs. |
| NZ-06 | **Prenosivost:** aplikacija radi bez izmena u bilo kom folderu, a bazu je moguće vratiti na početno stanje ponovnim uvozom jedne SQL datoteke. |

---

## 6. Podaci koje sistem čuva

Detaljan model (tabele, ključevi, veze) je predmet 2. nedelje. Na nivou specifikacije sistem čuva: **korisnike**, **naslove** (jedan tom = jedan naslov), **autore**, **žanrove**, **serije**, **fizičke primerke**, **pozajmice**, **rezervacije**, **recenzije**, **liste želja**, **praćenja serija** i **obaveštenja**.

Planirane su četiri **veze više-prema-više**:

1. Naslov ↔ Autor (sa dodatnim podatkom o ulozi: pisac, ilustrator, prevodilac)
2. Naslov ↔ Žanr
3. Čitalac ↔ Naslov (lista želja)
4. Čitalac ↔ Serija (praćenje serije)

---

## 7. Van opsega projekta

- slanje obaveštenja e-poštom (obaveštenja se prikazuju unutar aplikacije);
- otpremanje slika korica (korice se generišu automatski);
- čitanje elektronskih izdanja u aplikaciji;
- naplata članarine ili kazni za kašnjenje;
- mobilna aplikacija i javni API.
