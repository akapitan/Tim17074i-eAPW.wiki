# Tehnička dokumentacija
Ovdje se nalazi tehnička dokumentacija projekta eAPW

# 1. Specifikacija zahtjeva
## 1.1 Uvod
U ovom dijelu tehničke dokumentacije napravljen je detaljna specifikacija zahtjeva po standardu IEEE Std 830-1998.  
Definirana područja u ovom dijelu su :
* Svrha
* Djelokrug
* Definicije
* Reference
* Pregled dokumenta

### 1.1.1 Svrha 
Ovaj dokument predstavlja opis funkcionalnosti aplikacije za omogućivanje rada poduzeća za prodaju. Koristi kako bi naručitelj aplikacije kao i njegovi programeri dobili informacije o radu ove aplikacije.
Svrha ove aplikacije je pojednostavljivanje upravljanjem lancem poduzeće za prodaju auto dijelovima koje s svojim radnicima mogu napraviti jedan kontinuirani sustav. Ova aplikacija mora udovoljavati svim dogovorenim zahtjevima korisnika. 

### 1.1.2 Djelokrug

Aplikacija je namijenjena našem naručitelju za njegov lanac prodavaonica auto dijelovima. Cijela aplikacija napravljena je po dogovorenim zahtjevima što čini aplikaciju personaliziranom za naručitelja. 
Sam krajnji sustav jer namijenjen zaposlenicima tvrtke. U sustav ulaze :
* Desktop aplikacije namijenjena zaposlenicima gdje zaposlenici moraju imati korisničke podatke dane od strane administratora
* Centralizirana baza podataka. Postavljena na serveru s kojom instalirani programi na različitim lokacijama komuniciraju.

### 1.1.3 Definicije

Korištene fraze/skračenice/termini u dokumentaciji i njihovo pojašnjenje.
* Administrator - Najveća razina korisnika. Ima pristup svim funkcijonalnostima aplikacije. 
* Vođa nabave - Srednja razina korisnika aplikacije. Selektirani pristup funkcijonalnostima aplikacije. 
* Zaposlenik - Osnovna razina korisnika aplikacije. Funkcionalnost aplikacije srozana je na osnovne funkcionalnosti. 
* Centralizirana baza - Smještaj podataka na središnjem računalu i terminalski pristup od strane korisnika. Svi zahtjevi i obrade podataka vrše na središnjem računalu, (na kojem su smješteni i podaci).Korisnik preko terminala, jedino unosi svoje zahtjeve, te dobija prikaz rezultata željenih operacija. 

### 1.1.4 Reference

Reference koje su se koristile za izradu ovoga dokumenta:
* Karl Wiegers' Software Requirements Specification (SRS) Template, dostupno 17.2.2019. na  [linku](http://www.exinfm.com/training/M2C3/srs_template.doc)
* IEEE Computer Society, IEEE Recommended Practice for Software Requirements SpeciÞcations, Dostupno na Moodle-u sustavu pod kategorijom "Programsko inženjerstvo"
### 1.1.5 Pregled dokumenta
U sljedećim poglavljima opisani su sljedeći elementi:

* Perspektiva proizvoda
* Funkcije proizvoda
* Karakteristike proizoda
* Ograničenje aplikacije
* Pretpostavke i ovisnosti
* Specifični zahtjevi

## 2. Opći opis

### 2.1 Perspektiva proizvoda
Proizvod je zamišljen kao desktop aplikacija koja se povezuje s centraliziranom bazom podataka. Aplikacija se sastoji od jedne glavne forme sa kontrolama koje su intuitivne korisniku i može obaviti svoj cilj prodaje ili rezervacije u stvarnom svijetu. 
### 2.2. Funkcije proizvoda
* Prijava korisnika - Prijava je namijenjena svakom zaposleniku aplikacije. Svaki korisnik aplikacije mora imati svoj jedinstveni pristupno korisničko ime i pripadajuću lozinku. Jedinstven par korisničkog imena i lozinke je valjan samo na lokacijama na kojima je zaposlenik prijavljen. Svakom zaposleniku jedinstveni par korisničkog imena i lozinke daje administrator.
* Pregled i upravljanje skladištem - Zaposlenik aplikacije može pregledati dijelove na skladištu na lokaciji gdje je aplikacija instalirana. Uz to može i pregledavati stanja na ostalim lokacijama. Postavljena je mogućnost pretraživanje dijelova u tražilici. 
* Evidencija računa i izdavanje novih računa - Zaposlenik ima mogućnost pregleda svih računa izdanih la lokaciji gdje je aplikacija instalirana. Svaki taj račun može pregledati njegov sadržaj i ima mogućnost da ga izbriše. Brisanje je dozvoljeno u slučaju da je izdani račun izdan greškom. Zaposlenik ima mogućnost izdavanja računa. Račun može biti maloprodajni malim kupcima i može biti veleprodajni većim kupcima, odnosno tvrtkama. Prije izdavanja računa, na račun se dodaju dijelovi koji se nalaze na skladištu i specificira se količina (ne više nego što je na skladištu)
* Rezervacija dijelova - Zaposlenik može dijelove iz asortimana koji nisu trenutno na skladištu staviti na rezervaciju. Pri tome važno je da zaposlenik uzme valjane podatke i upiše ih u valjanom obliku.
* Evidencija i upravljanjem narudžbenica - Vođa nabave ima obavezu naručivati dijelove koji fale na skladištu. Time je zadužen da obavi evidenciju u skladištu i napiše plan naručivanja auto dijelova. Taj plan poslije izdaje odobrava administrator. Isto tako, vođa nabave ima mogućnost pregleda prošlih narudžbenica na lokaciji gdje je aplikacija instalirana. 
* Upravljanje zaposlenicima - Administrator sustava ima mogućnost da upravlja zaposlenicima. To znači dodavanje novih zaposlenika, deaktivacija starih zaposlenika i ažuriranje starih zaposlenik. 
* Pregled izvješća - Zaposlenik ima mogućnost pregleda izvještaja na lokaciji na kojoj je prijavljen. Izvještaji su tipa: stanja na skladištu na lokaciji gdje je aplikacija instalirana, dijelova prodanih u vremenskom periodu, dijelova rezerviranih u vremenskom periodu.

### 2.3 Karakteristike korisnika
* Administrator - Administrator je najveća razina korisnika aplikacije koja ima na raspolaganju svu funkcionalnost aplikacije. Jedinstvene funkcionalnosti koje ima samo administrator su: odobravanje plana nabave i upravljanjem podacima zaposlenika.
* Vođa nabave - Srednja razina korisnika aplikacije. Ima selektirani pristup funkcionalnostima aplikacije.  Viša razina od korisnika, jer ima pristup evidenciji plana nabave.
* Zaposlenik - Najniža razina korisnika. Korisnik ima osnovne funkcionalnosti aplikacije kao što su prodaja, rezervacije, izvješća i pregled skladišta.

### 2.4 Ograničenja
Aplikacija mora biti instalirana na Windos 7 opercijskom sustavu ili na nekoj od novijih verzija s 32-bitnoj arhitekturi.
Aplikacija neće raditi na nekim od ostalih operacijskim sustavima.
### 2.5 Pretpostavke i ovisnosti
Aplikacija je usko vezana na udaljenu bazu podataka, toga je internetska veza potrebna za funkcioniranje aplikacije. 

## 3. Specifični zahtjevi

### 3.1 Zahtjevi performansi
Ako su osnovne zahtjeve, probleme s performansom ne bi smjelo biti. Jedino može biti problem računalo na kojem je instaliran ima problema s povezivanjem na internet. 
### 3.2 Logički zahtjevi nad bazom podataka

Era model je prikazan dalje u dokumentu
### 3.3 Ograničenja dizajna
Aplikacija eAPW je orijentirana prema korisničkom iskustvu. Sve je jasno i intuitivno za prosječnog korisnika. 
### 3.4 Obilježja aplikacije
* Pouzdanost - Finalna developerska verzija programa je detaljno testirana. U testu su pronađene greške i one su brzo ispravljene. Za prdukcijsku verziju, instaliranu u praksi nema dovoljno podataka da budemo sigurni. Potrebno je testirati aplikaciju u la lokaciji gdje se misli koristiti. 
* Dostupnost - Aplikacija je funkcionalna samo ako je internetska veza dostupna ili baza na serveru nije dostupna. Inače nema problema s dostupnošću.
* Sigurnost - Može doći do zlouporabe položaja ili korištenja tuđih podataka u praksi. Važno je naglasiti da svaki zaposlenik pod svakim uvjetom mora držati svoje podatke u tajnosti. Svaki zaposlenik mora biti odgovoran za svoje podatke. U slučaju primjčene nepravilnosti u korištenju korisničkih podataka, potrebno je kontaktirati administratora.
* Održavanje - Ne postoji velika potreba za održavanjem. Aplikacija je planirana da ne zahtjeva veće održavanje. 
* Pokretnost - Aplikacija radi na Windows 7 verzijama operacijskih sustava i verzijama poslije nje. Aplikacija mora biti konfigurirana prije instalacije. Aplikaciju mora instalirati tome ovlaštena osoba.

***

# Opis dizajna sustava
## Use case dijagram
**Autor**: Aleksandar Kapitan

Use case dijagram pokazuje kako u našem sustavu imamo tri aktera. To su zaposlenik, vođa nabave i administrator.
Diagram aktivnosti podijelili smo na 3 dijela po akterima. Prvi je use case za zaposlenika prikazan dolje. Svaki zaposlenik mora proći kroz prijavu s podacima koju mu je dodijelio administrator te nakon toga dolazi do glavne forme. Na glavnoj formi korisnik ima mogućnost raditi sve funkcionalnosti specificirane u zahtjevima. Korisnik sa glavne forme može doći na evidenciju računa, evidenciju rezervacija, provjeru stanja na skladištu i na pregled izvještaja. 
U evidenciji računa može napraviti novi maloprodajni/veleprodajni račun, prikaz pojedinog računa i brisanje računa. U formama za kreiranje novih računa može dodavati stavke na račun, a u formi za izdavanje veleprodajnog računa ima i mogućnost pregleda tvrtki i njihovo ažuriranje i dodavanje.
* Use case - Zaposlenik
***
![Use case - Zaposlenik](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/Use%20Case%20Diagram.jpg?raw=true)
* Use case - Vođa nabave

Vođa nabave nasljeđuje sve karakteristike korisnika. No uz sve karakteristike zaposlenika ima mogućnost pregleda evidencije narudžbi. Evidenciji narudžbi pristupa preko glavne forme kojoj zaposlenik nema pristupa. U njoj može pregledavati narudžbe, kreiranje novih narudžbi i obavljati primanje narudžbi u kojoj ispunjava dostavu u skladište.
![Use case - Vođa nabave](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/Vo%C4%91a%20nabave.jpg?raw=true)
***

* Use case - Administrator

Administrator ima sve karakteristike kao i vođa nabave koji ima sve karakteristike kao i zaposlenik. iz glavne forme ima izbor da odabere upravljanje zaposlenicima gdje može dodavati i ažurirati zaposlenike, ali i brisati iste. Administrator ima ulogu odobravanja plana nabave koju je kreirao vođa nabave.

***

![Use case - Administrator](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/Administrator.jpg?raw=true)


### ERA dijagram
**Autor**: Aleksandar Kapitan


![ERA](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/ERA.png?raw=true)
## Dijagram klasa
**Autor**: Aleksandar Kapitan

Na prikazu dijagrama klasa prikazane su sve klase korištene za izradu aplikacije eAPW. Razrađeni su svi dijelovi specificirani u zahtjevima aplikacije.

![Class diagram sve](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/Class%20Diagram2.jpg?raw=true)
### Dijagram klasa - prodaja
**Autor**: Aleksandar Kapitan

![Class diagram Izdavanje racuna](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/Class%20Diagram%20-%20Izdavanje%20ra%C4%8Duna.jpg?raw=true)

### Dijagram klasa - Rezervacija
**Autor**: Aleksandar Kapitan

![Class diagram Rezervacija](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/Class%20diagram%20-%20Rezervacija.jpg?raw=true)

### Dijagram klasa - Izvještaji
**Autor**: Aleksandar Kapitan

![Class diagram Izvještaji](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/Class%20diagram%20-%20Izvjestaji.jpg?raw=true)

## Dijagram aktivnosti - Izdavanje računa
**Autor**: Aleksandar Kapitan

![Dijagram aktivnosti izdavanje računa](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/Evidencija%20ra%C4%8Duna.jpg?raw=true)

## Dijagram aktivnosti - Rezervacija
**Autor**: Aleksandar Kapitan

![Dijagram aktivnosti Rezervacija](https://github.com/foivz/r17074i/blob/master/Datoteke/Slike_Tehnicka_Dokumentacija/Rezervacija.jpg?raw=true)