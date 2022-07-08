# 2. Specifikacija dizajna programskog proizvoda  
## 2.1. Opis slučajeva korištenja  
Order Tracker sadrži funkcionalne zahtjeve prema specifikaciji softverskih zahtjeva čije se korištenje može lakše vizualizirati dijagramom.  
\
![Order Tracker funkcionalni zahtjevi Use-Case dijagram](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/UC_Order-Tracker-FZ.jpg)  
**Slika 1** Dijagram slučajeva korištenja svih funkcionalnih zahtjeva  
\
Dijagramom se jasno mogu uočiti veze između različitih razina ovlasti (raznih "actor"-a) i slučajeva korištenja (slučajevi korištenja su zapravo prethodno spomenuti funkcionalni zahtjevi).
Konkretniji opis ovih slučajeva korištenja slijedi. Redoslijed opisa slučajeva korištenja je određeno prema redoslijedu pojavljivanja u dijagramu.  
\
*Opis slučaja korištenja Prijavljivanje korisnika (FZ-1)*  
Naziv | Opis 
----- | ----
Naziv | Prijavljivanje korisnika 
Kratki opis | Sustav će omogućiti pristup samo autentificiranim korisnicima. 
Sudionici | Zaposlenik
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik pokušava pristupiti sustavu.
Preduvjet za uspješno izvršenje | Unos ispravnih korisničkih podataka za korisničko ime i lozinku.
Stanje sustava nakon uspješnog izvršenja | Zaposlenik ima uvid u sve zahtjeve koje je stvorio i daljnje funkcionalnosti za upravljanje zahtjevima. 
Iznimke | Unos krivih podataka (lozinka ili korisničko ime su netočne). 
Stanje sustava nakon pojave iznimke | Uz upozorenje da je određeni podatak nevaljan traži se ponovna prijava. 
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik traži pristup sustavu (otvara aplikaciju), (2) Zaposlenik unese korisničke podatke
Alternativni procesi (odstupanja od standardnog procesa) | Nije primjenjivo.  
  
*Opis slučaja korištenja Pregledavanje zahtjeva (FZ-5)*  
Naziv | Opis 
----- | ----
Naziv | Pregledavanje zahtjeva
Kratki opis | Sustav će omogućiti pregled svih zahtjeva za nabavu koje je stvorio korisnik.
Sudionici | Zaposlenik
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik traži pregled zahtjeva.
Preduvjet za uspješno izvršenje | Zaposlenik je prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | Zaposlenik vidi prikaz svih zahtjeva koje je stvorio.
Iznimke | Nije primjenjivo.
Stanje sustava nakon pojave iznimke | Nije primjenjivo.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik traži prikaz svih zahtjeva, (2) Sustav prikazuje zahtjeve koje je zaposlenik stvorio.
Alternativni procesi (odstupanja od standardnog procesa) | Nije primjenjivo.  
  
*Opis slučaja korištenja Filtriranje zahtjeva (FZ-6)*  
Naziv | Opis 
----- | ----  
Naziv | Filtriranje zahtjeva
Kratki opis | Sustav će omogućiti pregled zahtjeva za nabavu prema fazi odobrenja odnosno statusu zahtjeva.
Sudionici | Zaposlenik
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik otvara opciju za filtriranje zahtjeva.
Preduvjet za uspješno izvršenje | Zaposlenik je prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | Zaposlenik ima uvid u zahtjeve prema odabranom kriteriju za filtriranje zahtjeva.
Iznimke | Nije primjenjivo.
Stanje sustava nakon pojave iznimke | Nije primjenjivo.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik odabire kriterij za filtriranje zahtjeva, (2) Sustav dohvaća sve zahtjeve koje je stvorio zaposlenik, (3) Sustav pretražuje zahtjeve za one koje zadovoljavaju kriterij filtriranja zahtjeva, (4) Sustav stvara popis svih zahtjeva koji zadovoljavaju kriterij filtriranja zahtjeva (5) Sustav prikazuje popis zahtjeva koji zadovoljavaju kriterij filtriranja zahtjeva
Alternativni procesi (odstupanja od standardnog procesa) | Nije primjenjivo.
  
*Opis slučaja korištenja Pregledavanje samo onih zahtjeva koji su relevantni za korisnika (FZ-7)*  
Naziv | Opis 
----- | ----  
Naziv | Pregledavanje samo onih zahtjeva koji su relevantni za korisnika
Kratki opis | Sustav će omogućiti samo pregled onih zahtjeva i funkcija koji su relevantni za ulogu korisničkog računa koji je prijavljen.
Sudionici | Zaposlenik
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik traži pregled zahtjeva.
Preduvjet za uspješno izvršenje | Zaposlenik je prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | Zaposlenik vidi prikaz svih zahtjeva koje je stvorio ili koje čekaju na njegovo odobrenje te funkcije relevantnih za to.
Iznimke | Zaposlenik ima samo najnižu razinu ovlasti.
Stanje sustava nakon pojave iznimke | Sustav prikazuje samo one zahtjeve koje je stvorio zaposlenik prema (FZ-5) i ne prikazuje dodatne funkcionalnosti za više razine uloga.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik traži prikaz svih zahtjeva, (2) Sustav prikazuje zahtjeve koje je zaposlenik stvorio. (3) Sustav prikazuje zahtjeve koje čekaju njegovo odobrenje.
Alternativni procesi (odstupanja od standardnog procesa) | Nije primjenjivo.
  
*Opis slučaja korištenja Stvaranje zahtjeva (FZ-4)*  
Naziv | Opis 
----- | ----  
Naziv | Stvaranje zahtjeva
Kratki opis | Sustav će omogućiti ručni unos novih zahtjeva za nabavu.
Sudionici | Zaposlenik
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik pokušava stvoriti novi zahtjev.
Preduvjet za uspješno izvršenje | Zaposlenik je prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | U sustavu je pohranjen novi zahtjev za nabavu.
Iznimke | Zaposlenik poništi trenutačni novi zahtjev.
Stanje sustava nakon pojave iznimke | U sustavu nije pohranjen novi zahtjev za nabavu i baza podataka ostaje ista.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik traži stvaranje novoga zahtjeva, (2) Sustav prikaže obrazac za stvaranje novoga zahtjeva, (3) Zaposlenik ispuni podatke o zahtjevu, (4) Zaposlenik sprema zahtjev za nabavu, (5) Sustav provjerava da su sva obavezna polja ispunjena, (6) Sustav pohranjuje novi zahtjev u bazu podataka.
Alternativni procesi (odstupanja od standardnog procesa) | A (1-5) Kao i standardni proces, (6') Sustav traži od korisnika ispunjavanje polja koja nisu ili koja su krivo popunjena, (7') Zaposlenik ispuni odgovarajuća polja pravilno, (8') Zaposlenik sprema zahtjev za nabavu. B (1-3) Kao i standardni proces, (4') Zaposlenik poništi trenutačni novi zahtjev, (5') Sustav poništava zahtjev.
  
*Opis slučaja korištenja Stvaranje zahtjeva pomoću postojećih datoteka (FZ-3)*  
Naziv | Opis 
----- | ----  
Naziv | Stvaranje zahtjeva pomoću postojećih datoteka
Kratki opis | Sustav će omogućiti uvoz podataka o postojećim zahtjevima za nabavu.
Sudionici | Zaposlenik
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik odabire opciju za uvoz podataka o postojećim zahtjevima za nabavu iz datoteka.
Preduvjet za uspješno izvršenje | Zaposlenik je prijavljen u sustav i datoteke koje odabire moraju biti odgovarajućeg formata.
Stanje sustava nakon uspješnog izvršenja | Unešeni su novi zahtjevi u sustav.
Iznimke | Datoteka je krivog formata ili oštećena.
Stanje sustava nakon pojave iznimke | Sustav preskače datoteku koja je krivoga formata ili oštećena.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik traži unos novih zahtjeva prema postojećim datotekama, (2) Sustav traži odabir odgovarajućih datoteka, (3) Sustav provjerava format datoteke iz popisa, (4) Sustav uklanja datoteke koje nisu odgovarajućeg formata, (5) Sustav otvara datoteku iz popisa, (6) Sustav uvozi podatke iz datoteke, (7) Sustav prikazuje zahtjev koji je stvoren s opcijom za ažuriranje podataka, (8) Sustav sprema zahtjev, (9) Sustav ponavlja korake (5-8) do kraja popisa.
Alternativni procesi (odstupanja od standardnog procesa) | (1-7) Kao i standardni proces, (8') Sustav ne sprema zahtjev, (9) Kao i standardni proces
  
*Opis slučaja korištenja Ažuriranje statusa i razine odobrenja zahtjeva (FZ-2)*  
Naziv | Opis 
----- | ----  
Naziv | Ažuriranje statusa i razine odobrenja zahtjeva
Kratki opis | Sustav će omogućiti ažuriranje statusa zahtjeva i razine odobrenja zahtjeva ovlaštenim korisnicima.
Sudionici | Zaposlenik CIP-a
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik CIP-a pristupa opciji za ažuriranje statusa zahtjeva.
Preduvjet za uspješno izvršenje | Zaposlenik CIP-a je prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | Sustav je ažurirao status zahtjeva.
Iznimke | Nije primjenjivo.
Stanje sustava nakon pojave iznimke | Nije primjenjivo.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik CIP-a pristupa zahtjevu, (2) Zaposlenik CIP-a ažurira status zahtjeva, (3) Zaposlenik CIP-a potvrđuje promjenu, (4) Sustav pohranjuje informacije o ažuriranju statusa zahtjeva.
Alternativni procesi (odstupanja od standardnog procesa) | Nije primjenjivo.  
  
*Opis slučaja korištenja Kreiranje izvještaja s prikazom vremena trajanja nabave (FZ-8)*  
Naziv | Opis 
----- | ----  
Naziv | Kreiranje izvještaja s prikazom vremena trajanja nabave
Kratki opis | Sustav će omogućiti kreiranje izvještaja s prikazom vremena trajanja nabave.
Sudionici | Zaposlenik CIP-a
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik CIP-a odabire opciju stvaranja izvještaja s prikazom vremena trajanja nabave
Preduvjet za uspješno izvršenje | Zaposlenik CIP-a je uspješno prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | Sustav je uspješno stvorio izvještaj.
Iznimke | Nije primjenjivo.
Stanje sustava nakon pojave iznimke | Nije primjenjivo.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik CIP-a pristupa izborniku za stvaranje izvještaja, (2) Zaposlenik CIP-a odabire izvještaj s prikazom vremena trajanja nabave, (3) Zaposlenik CIP-a određuje naziv i mjesto za pohranjivanje izvještaja, (4) Sustav stvara izvještaj.
Alternativni procesi (odstupanja od standardnog procesa) | Nije primjenjivo.
  
*Opis slučaja korištenja Kreiranje izvještaja s podacima o broju podnesenih zahtjeva po izvoru financiranja (FZ-9)*  
Naziv | Opis 
----- | ----  
Naziv | Kreiranje izvještaja s podacima o broju podnesenih zahtjeva po izvoru financiranja
Kratki opis | Sustav će omogućiti kreiranje izvještaja s podacima o broju podnesenih zahtjeva po izvoru financiranja.
Sudionici | Zaposlenik CIP-a
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik CIP-a odabire opciju stvaranja izvještaja s podacima o broju podnesenih zahtjeva po izvoru financiranja
Preduvjet za uspješno izvršenje | Zaposlenik CIP-a je uspješno prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | Sustav je uspješno stvorio izvještaj.
Iznimke | Nije primjenjivo.
Stanje sustava nakon pojave iznimke | Nije primjenjivo.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik CIP-a pristupa izborniku za stvaranje izvještaja, (2) Zaposlenik CIP-a odabire izvještaj s podacima o broju podnesenih zahtjeva po izvoru financiranja, (3) Zaposlenik CIP-a određuje naziv i mjesto za pohranjivanje izvještaja, (4) Sustav stvara izvještaj.
Alternativni procesi (odstupanja od standardnog procesa) | Nije primjenjivo.
  
*Opis slučaja korištenja Pregledavanje statistika o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanje nabave (FZ-10)*  
Naziv | Opis 
----- | ----  
Naziv | Pregledavanje statistika o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanje nabave
Kratki opis | Sustav će omogućiti pregled statistika o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanja nabave.
Sudionici | Zaposlenik CIP-a
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik CIP-a odabire opciju pregleda statistike o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanja nabave.
Preduvjet za uspješno izvršenje | Zaposlenik CIP-a je uspješno prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | Sustav prikazuje popis izračuna statistike o vremenu potrebnog fazu odobrenja zahtjeva ili vrijeme trajanja nabave po zahtjevu za koje je prijavljeni korisnik odgovoran.
Iznimke | Nije primjenjivo.
Stanje sustava nakon pojave iznimke | Nije primjenjivo.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik CIP-a odabire opciju pregleda statistike, (2) Zaposlenik CIP-a u izborniku odabire opciju pregleda statistike o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanja nabave, (3) Sustav prikazuje vrijeme potrebno za odobrenje faza ili nabave za koji je korisnik osobno odgovoran, (4) Sustav dodatno izračunava prema tom popisu prosječno vrijeme za fazu odobrenja zahtjeva ili za vrijeme trajanja nabave, (5) Sustav prikazuje samo prosječna vremena za korisnika koji je prijavljen u sustav..
Alternativni procesi (odstupanja od standardnog procesa) | Nije primjenjivo.
  
*Opis slučaja korištenja Pregledavanje statistika o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanje nabave (FZ-11)*  
Naziv | Opis 
----- | ----  
Naziv | Pregledavanje statistika o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanje nabave
Kratki opis | Sustav će omogućiti pregled statistika o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanja nabave.
Sudionici | Zaposlenik CIP-a
Okidač (događaj koji pokreće slučaj korištenja) | Zaposlenik CIP-a odabire opciju pregleda statistike o vremenu provedenog u aplikaciji prema ulozi korisnika i korisničkom računu.
Preduvjet za uspješno izvršenje | Zaposlenik CIP-a je uspješno prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | Sustav prikazuje izračun vlastite statistike o vremenu provedenog u aplikaciji prema ulozi korisnika i korisničkom računu samo za određenog korisnika, a za voditeljicu računovodstva prikazuje se statistika kao zbroj vremena svih računa prema ulozi i korisničkom računu.
Iznimke | Nije primjenjivo.
Stanje sustava nakon pojave iznimke | Nije primjenjivo.
Standardni proces (pojedinačni koraci koje treba poduzeti) | (1) Zaposlenik CIP-a odabire opciju pregleda statistike, (2) Zaposlenik CIP-a u izborniku odabire opciju pregleda statistike o vremenu provedenog u aplikaciji prema ulozi korisnika i korisničkom računu., (3) Sustav prikazuje vrijeme provedeno u aplikaciji za korisnika, (4) Sustav dodatno izračunava vrijeme za sve korisnike njihove razine uloge, (5) Sustav prikazuje podatak o prosječnom vremenu provedenog u aplikaciji za korisnike te razine uloge.
Alternativni procesi (odstupanja od standardnog procesa) | (1-5) Kao i standardni proces, (5') Sustav potvrđuje da se radi o korisničkom računu uloge voditeljice računovodstva, (6') Sustav prikazuje detaljnu statistiku kao popis vremena provedenog u aplikaciji za svaku posebnu ulogu i za svakog korisnika.
  
## 2.2. Specifikacija slučaja korištenja Stvaranje zahtjeva  
### 2.2.1. Detaljna specifikacija Stvaranje zahtjeva  
#### 2.2.1.1. Naziv  
_UC-4. Stvaranje zahtjeva_  
#### 2.2.1.2. Opis  
Zaposlenik stvara novi zahtjev za nabavu kada treba nabaviti opremu za neki projekt.  
#### 2.2.1.3. Scenariji  
Scenarij _Stvori zahtjev_:  
1. Zaposlenik traži stvaranje novog zahtjeva  
2. Sustav prikazuje <u>formu za unos podataka o zahtjevu</u>  
3. Zaposlenik unosi <u>podatke o predmetu</u>  
4. Sustav prikazuje <u>poruku o uspješnome stvaranju zahtjeva</u>  

Iznimke:  
a. Zaposlenik odustaje od stvaranja zahtjeva:  
b. Nisu popunjeni obavezni podaci: sustav prikazuje <u>poruku o nepopunjenim obaveznim poljima</u> i vraća se na <u>formu za unos podataka o zahtjevu</u> s već popunjenim podacima i označi obavezna polja koja nisu popunjena  
#### 2.2.1.4. Dodatni zahtjevi i poslovna pravila  
* Status zahtjeva može vidjeti zaposlenik, ali ju ne može mijenjati ako nije za to ovlašten  
#### 2.2.1.5. Preduvjeti  
* Korisnik je prijavljen na sustav kao zaposlenik  
#### 2.2.1.6. Rezultirajuća stanja  
* Stvaranjem zahtjeva za nabavu sustav evidentira u upisniku radnji slijedeće podatke:  
a) Šifru zahtjeva  
b) Stvoritelja zahtjeva  
c) Datum i vrijeme stvaranja zahtjeva  
d) Status zahtjeva „Čeka odobrenje od voditelja projekta“  
#### 2.2.1.7. Poruke u aplikaciji  
**Poruka o uspješnome stvaranju zahtjeva**  
"Zahtjev pod šifrom <u>šifra predmeta</u> je uspješno spremljen u sustav."  
\
**Poruka o nepopunjenim obaveznim poljima**  
„Niste popunili obavezno polje xxx“  
xxx – oznaka polja  
  
### 2.2.2. Skice ekrana uključenih u Stvaranje zahtjeva  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.3.Skica%20zaslona%20za%20stvaranje%20novog%20ili%20a%C5%BEuriranje%20postoje%C4%87eg%20zahtjeva.png)  
**Skica 1** Forma za unos podataka o zahtjevu  
\
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.4.Skica%20zaslona%20za%20stvaranje%20nove%20ili%20a%C5%BEuriranje%20postoje%C4%87e%20ponude%20za%20zahtjev.png)  
**Skica 2** Forma za unos podataka o ponudi za zahtjev  
  
Dodatno pojašnjenje: Kod forme za unos podataka o zahtjevu, moguće je minimizirati i ponovno otvoriti sekcije (vidljivo po "-" na kraju svake sekcije podataka) te je također moguće stvoriti više "Ponuda" za zahtjev odabirom opcije "+" koje je također moguće dodatno uređivati ili ukloniti.  
### 2.2.3. Dijagram slijeda Stvaranje zahtjeva  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/SD-Dizajn_Stvaranje-zahtjeva.jpg)  
**Slika 2** Dijagram slijeda na razini dizajna za slučaj korištenja Stvaranje zahtjeva  
  
### 2.2.4. Dijagram aktivnosti Stvaranje zahtjeva  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/AD-Srednja_Stvaranje-zahtjeva.jpg)  
**Slika 3** Dijagram aktivnosti srednje razine za slučaj korištenja Stvaranje zahtjeva  
  
### 2.2.5. Dijagram klasa Stvaranje zahtjeva  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/CD_Stvaranje-zahtjeva.jpg)  
**Slika 4** Dijagram klasa za slučaj korištenja Stvaranje zahtjeva  

## 2.3. Specifikacija slučaja korištenja Stvaranje zahtjeva pomoću postojećih datoteka  
### 2.3.1. Detaljna specifikacija Stvaranje zahtjeva pomoću postojećih datoteka  
#### 2.2.1.1. Naziv  
_UC-4. Stvaranje zahtjeva pomoću postojećih datoteka_  
#### 2.2.1.2. Opis  
Zaposlenik stvara novi zahtjev za nabavu kada treba nabaviti opremu za neki projekt.  
#### 2.2.1.3. Scenariji  
Scenarij _Uvoz podataka_:  
1. Zaposlenik traži stvaranje novog zahtjeva  
2. Zaposlenik traži uvoz podataka iz postojećeg dokumenta
2. Sustav prikazuje <u>file explorer</u>  
3. Zaposlenik odabire <u>listu datoteka</u> (lista datoteka se sastoji od jedne datoteke ili više)  
4. Sustav prikazuje ispunjenu <u>formu za unos podataka o zahtjevu</u> (ovaj se korak i sljedeći koraci ponavljaju za svaku datoteku iz liste)
6. Zaposlenik ažurira podatke po potrebi
5. Zaposlenik potvrđuje da su ispravno unešeni podaci
6. Sustav prikazuje <u>poruku o uspješnome stvaranju zahtjeva</u>  

Iznimke:  
a. Zaposlenik odustaje od stvaranja zahtjeva:  
b. Nisu popunjeni obavezni podaci: sustav prikazuje <u>poruku o nepopunjenim obaveznim poljima</u> i vraća se na <u>formu za unos podataka o zahtjevu</u> s već popunjenim podacima i označi obavezna polja koja nisu popunjena  
c. Datoteka je krivog formata ili oštećena: sustav sprema naziv i putanje datoteke te na kraju prikazuje <u>poruku s listom neispravnih dokumenata</u>
#### 2.2.1.4. Dodatni zahtjevi i poslovna pravila  
* Status zahtjeva može vidjeti zaposlenik, ali ju ne može mijenjati ako nije za to ovlašten  
#### 2.2.1.5. Preduvjeti  
* Korisnik je prijavljen na sustav kao zaposlenik  
#### 2.2.1.6. Rezultirajuća stanja  
* Stvaranjem zahtjeva za nabavu sustav evidentira u upisniku radnji slijedeće podatke:  
a) Šifru zahtjeva  
b) Stvoritelja zahtjeva prema originalnoj datoteci  
c) Datum i vrijeme stvaranja zahtjeva prema originalnoj datoteci  
d) Status zahtjeva prema originalnoj datoteci  
#### 2.2.1.7. Poruke u aplikaciji  
**Poruka o uspješnome stvaranju zahtjeva**  
"Zahtjev pod šifrom <u>šifra predmeta</u> je uspješno spremljen u sustav."  
\
**Poruka o nepopunjenim obaveznim poljima**  
"Niste popunili obavezno polje xxx"  
xxx – oznaka polja  
\
**Poruka s listom neispravnih dokumenata**  
"Datoteka yyyA.y koja se nalazi na putanji zzz/www/xxx/vvv/yyyA.y je oštećena ili krivoga formata.  
Datoteka yyyA.y koja se nalazi na lokaciji (...)"  
yyyA.y - oznaka naziva dokumenta s ekstenzijom  
zzz/www/xxx/vvv/yyyA.y - oznaka putanja do datoteke  
  
### 2.3.2. Skice ekrana uključenih u Stvaranje zahtjeva pomoću postojećih datoteka  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.3.Skica%20zaslona%20za%20stvaranje%20novog%20ili%20a%C5%BEuriranje%20postoje%C4%87eg%20zahtjeva.png)  
**Skica 1** Forma za unos podataka o zahtjevu  
\
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.4.Skica%20zaslona%20za%20stvaranje%20nove%20ili%20a%C5%BEuriranje%20postoje%C4%87e%20ponude%20za%20zahtjev.png)  
**Skica 2** Forma za unos podataka o ponudi za zahtjev  
\
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/Skica-zaslona-za-uvoz-datoteka.PNG)  
**Skica 3** Forma za odabir liste datoteka za uvoz podataka o zahtjevu  
### 2.3.3. Dijagram slijeda Stvaranje zahtjeva pomoću postojećih datoteka  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/SD-Dizajn_Stvaranje-zahtjeva-prema-datotekama.jpg)  
**Slika 5** Dijagram slijeda na razini dizajna za slučaj korištenja Stvaranje zahtjeva pomoću postojećih datoteka  
### 2.3.4. Dijagram aktivnosti Stvaranje zahtjeva pomoću postojećih datoteka  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/AD-Srednja_Stvaranje-zahtjeva-prema-datotekama.jpg)  
**Slika 6** Dijagram aktivnosti srednje razine za slučaj korištenja Stvaranje zahtjeva pomoću postojećih datoteka  
### 2.3.5. Dijagram klasa Stvaranje zahtjeva pomoću postojećih datoteka  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/CD_Stvaranje-zahtjeva-prema-datotekama.jpg)  
**Slika 7** Dijagram klasa za slučaj korištenja Stvaranje zahtjeva pomoću postojećih datoteka  
## 2.4. Kompletan dijagram klasa za obrađene slučajeve korištenja  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/CD_Stvaranje-zahtjeva-prema-datotekama.jpg)  
**Slika 8** Kompletan dijagram klasa za slučajeve korištenja Stvaranje zahtjeva i Stvaranje zahtjeva pomoću postojećih datoteka  
## 2.5. Kompletan model podataka (ERA dijagram)  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/ERA-Model_Stvaranje_zahtjeva_i_stvaranje_zahtjeva_prema_datotekama.jpg)  
**Slika 9** Kompletan ERA model podataka za slučajeve korištenja Stvaranje zahtjeva i Stvaranje zahtjeva pomoću postojećih datoteka  