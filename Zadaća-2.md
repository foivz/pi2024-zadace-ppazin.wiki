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
![DSUnos](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/fe957f21-c8fc-4023-893c-f652d7d02be4)

U odabran slučaj korištenja uključena su dva sudionika - vlasnik i RateYourPlate. Okidač slučaja korištenja je vlasnik pa početni čvor pripada u njegovu domenu odgovornosti. Vlasnik otvara formu za unos podataka te odabire željeni datum unosa menija. Sustav potom prikazuje formu za unos dnevnog menija odabranog datuma. Vlasnik potom unosi podatke za meni jedan te odabire gumb unesi. Sustav preuzima podatke vezane uz unesen meni te vrši provjeru ispravnosti istih. Ukoliko podatci nisu ispravni u varijablu IspravanUnos bilježi se bool vrijednost false koju sustav vraća u formu unosa. Forma potom šalje poruku o neispravnosti unesenih podataka i ti podatci se ne spremaju u repozitorij. Ukoliko su podatci ispravni sustav stvara novi dnevni meni sa unesenim podatcima vezanim uz isti. Unose se podatci za tri dnevna menija. Nakon unosa u repozitorij varijabla IspravnostUnosa vraća vrijednost True te potom forma šalje poruku o uspješnom unosu, a u repozitoriju su pohranjene informacije o unesenom dnevnom meniju za određen datum.
### 2.2.4. Dijagram aktivnosti - Unos stavki menija
![DAUnos](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/215d5286-f924-4797-9d23-e7e175108eb4)

### 2.2.5. Dijagram klasa - Unos stavki menija
![DKUnos](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/c6375dbc-cf5f-42e5-87be-31c46e48db71)

## 2.3. Specifikacija slučaja korištenja - Prikaz rezultata ocjenjivanja narudžbi
### 2.3.1. Detaljna specifikacija - Prikaz rezultata ocjenjivanja narudžbi
Kratki opis | Zaposlenicima u restoranu omogućen je prikaz evaluacije dnevnih menija.<br/>
Sudionici | Vlasnik, zaposlenici<br/>
Okidači | Vlasnik ili zaposlenik pristupa prikazu evaluacije dnevnih menija<br/>
Stanje sustava nakon uspješnoj izvršenja | Prikazani su rezultati ocjenjivanja menija<br/>
Iznimke | Nema niti jednog ocjenjenog menija<br/>
Standardni proces | (1) Vlasnik ili zaposlenik pristupa prikazu evaluacije dnevnih menija <br/> (2) Sustav provjerava postoje li ocijenjeni meniji <br/>
(3) Sustav prikazuje rezultate ocjenjivanja menija <br/>
Alternativni procesi | (1-2) kao i standarsni proces <br/>
(3) Sustav javlja da niti jedan meni nije ocjenjen <br/>
### 2.3.2. Skice ekrana uključenih - Prikaz rezultata ocjenjivanja narudžbi
![SkicaRecenzija1](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/33b5fbc4-9630-49f1-8609-f5e97794f2d4)
![SkicaRecenzija2](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/4db24846-f0a0-400c-91e9-42b6ace4df49)

### 2.3.3. Dijagram slijeda - Prikaz rezultata ocjenjivanja narudžbi
![DSRecenzija](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/189d259d-cda6-452e-b5a2-dbb94bc5d625)

### 2.3.4. Dijagram aktivnosti - Prikaz rezultata ocjenjivanja narudžbi
![DARecenzija](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/48461657-d1bd-4075-8ff7-3f22b4ddcad7)

### 2.3.5. Dijagram klasa - Prikaz rezultata ocjenjivanja narudžbi
![DKRecenzije](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/defd5717-bd08-4d6f-b48c-152abc096d73)

## 2.4. Kompletan dijagram klasa
![CD0Svepng](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/98801ae8-4ba5-466c-b957-07dc924bcced)

## 2.5. Kompletan model podataka (ERA dijagram)
![ERsve](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/703d1cc5-a0a2-463a-88ca-63278a5031be)
