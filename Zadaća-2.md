# 2. Specifikacija dizajna programskog proizvoda RateYourPlate
Sustav će omogućiti unos stavki menija samo vlasnicima restorana.
Sustav će omogućiti izradu izvještaja popisa jela koje su studenti ocijenili.
## 2.1. Opis slučajeva korištenja
![UseCase](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/b603a7eb-bbe0-4111-a1c3-0b54fcda1ac6)

Unutar prikazanog dijagrama slučaja korištenja nalaze se svi prioritetni zahtjevi koji su planirani u početnoj verziji aplikacije. Između "Unos podataka za priajvu studenata" i "Odabiranje jednog menija" imamo vezu `<<include>>` jer se odabiranje jednog menija može provesti samo ukoliko je student prethodno prijavljen u sustav. Također između "Odabiranje jednog menija" i "Ocjenjivanje narudžbe" postoji veza `<<include>>` jer student ne može ocijeniti narudžbu ako nije odabrao i naručio meni. "Ocjenjivanje narudžbe" opisano je s tri funkcionalna zahtjeva koji definiraju ograničenja i uvjete vezane uz ocjenjivanje. Nadalje postoji veza `<<include>>` između "Ocjenjivanje narudžbe" i "Prikazivanje rezultata ocjenjivanja" iz razloga što se prikazivanje rezultata ocjenjivanja ne može izvesti ako narudžbe prethodno nisu ocjenjivane. Naposlijetku postoji veza `<<include>>` između "Unos podataka za prijavu zaposlenika" i "Unos stavki menija" jer vlasnik restorana ima pristup unosu podataka tek nakon što se prijavi u sustav.
## 2.2. Specifikacija slučaja korištenja - Unos stavki menija
### 2.2.1. Detaljna specifikacija - Unos stavki menija
Kratki opis | Vlasnici studentskog restorana trebaju moći samostalno unositi nove podatke o stavkama dnevnih menija te definirati cijene istih.<br/>
Sudionici | Vlasnik<br/>
Okidači | Vlasnik pristupa formi za unos podataka o dnevnim menijima<br/>
Preduvjet | Vlasnik je prijavljen u sustav<br/>
Stanje sustava nakon uspješnoj izvršenja | Podatci su pohranjeni i vidljivi u aplikaciji<br/>
Iznimke | Unos nedozvoljenih znakova<br/>
Standardni proces | (1) Vlasnik pristupa formi za unos podataka o dnevnim menijima <br/> (2) Sustav prikazuje formu za unos podataka <br/>
(3) Vlasnik unosi podatke o dnevnim menijima <br/>
(4) Sustav preuzima unesene podatke <br/>
(5) Sustav provjerava ispravnost unesenih podataka <br/>
(6) Podatci su pohranjeni i vidljivi u sustavu <br/>
(7) Sustav šalje poruku o uspješnosti unosa <br/>
Alternativni procesi | (1-5) kao i standarsni proces <br/>
(6) Podatci nisu pohranjeni <br/>
(7) Sustav šalje poruku o neispravnom unosu<br/>
### 2.2.2. Skice ekrana uključenih - Unos stavki menija
![SkicaUnos1](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/89823bca-98d4-4a4e-83b4-08fd9394f617)
![SkicaUnos](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/c2151f0e-07e6-4ab7-b4ae-45ecec17060b)

### 2.2.3. Dijagram slijeda - Unos stavki menija
### 2.2.4. Dijagram aktivnosti - Unos stavki menija
### 2.2.5. Dijagram klasa - Unos stavki menija
## 2.3. Specifikacija slučaja korištenja - Prikaz rezultata ocjenjivanja narudžbi
### 2.3.1. Detaljna specifikacija - Prikaz rezultata ocjenjivanja narudžbi
### 2.3.2. Skice ekrana uključenih - Prikaz rezultata ocjenjivanja narudžbi
### 2.3.3. Dijagram slijeda - Prikaz rezultata ocjenjivanja narudžbi
### 2.3.4. Dijagram aktivnosti - Prikaz rezultata ocjenjivanja narudžbi
### 2.3.5. Dijagram klasa - Prikaz rezultata ocjenjivanja narudžbi
## 2.4. Kompletan dijagram klasa
## 2.5. Kompletan model podataka (ERA dijagram)