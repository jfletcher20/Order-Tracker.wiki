# Specifikacija softverskih zahtjeva za _Order Tracker_  
_Softver za provedbu nabave tehničke opreme na fakultetu_  
  
**Kolegij:** Programsko inženjerstvo  
**Akademska godina:** 2021/2022  
**Autor:** Joshua Lee Fletcher  
**Datum:** Ožujak 2022. godine  
  
# 1. UVOD  
## 1.1. Svrha
Ovaj dokument služi za specifikaciju softverskih zahtjeva za softver namijenjen vođenju evidencije o procesu nabave i stvaranje zahtjeva za narudžbom opreme unutar Fakulteta organizacije i informatike, specifično za nabavu opreme u sklopu projekata u kojima sudjeluju zaposlenici fakulteta (koji su ujedno i naručitelji softvera). Specifikacija zahtjeva je izrađena na bazi dokumenta s korisničkim zahtjevima koju je dostavila uprava fakulteta. 
 
Dokument je namijenjen projektnom menadžeru na kojemu leži odgovornost nadgledanja procesa izrade softvera, dizajnerima i programerima koji će izraditi sučelje i programsko rješenje za problem te naposlijetku testerima koji će ustvrditi potpunost i valjanost softvera uzimajući u obzir prethodno spomenute korisničke zahtjeve. Također je namijenjen naručiteljima softvera, i služi kao ugovor između naručitelja – uprava fakulteta – i izvođača – kompanija koja izrađuje softversko rješenje.  

Struktura dokumenta se temelji na predlošku definiranom u dokumentu _IEEE 830-1998 Recommended Practice for Software Requirements Specifications_.  

## 1.2. Opseg  
Zaposlenici FOI-a sudjeluju u brojnim projektima godišnje. Iz budžeta tih projekata nabavljaju opremu koja im je potrebna za provedbu tih projekata, no osim iz projektnog budžeta opremu je moguće nabaviti i korištenjem drugih izvora (vidi Slika 1). Neovisno o razlozima nabave opreme i izvoru financiranja, zaposlenik treba podnijeti zahtjev za nabavu ispunjavanjem i ispisom Excel obrasca kako bi započeo proces nabave.
 
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/Mogu%C4%87i%20izvori%20financiranja.png)  

**Slika 1** Mogući izvori financiranja  
  
Prije početka realizacije nabave, zahtjev treba biti odobren na više razina. Prvo mora dobiti službeno odobrenje od strane voditelja projekta (ako se nabavlja iz budžeta projekta). Potom treba voditeljica računovodstva provjeriti raspoloživost financija te daje svoje odobrenje, pritom unosi i oznaku klase dokumenta i urudžbeni broj. Smatra se da je započeta realizacija nabave kada na kraju i prodekanica za poslovanje da svoje odobrenje (donese odluku o zahtjevu).  
Nabava je realizirana kada narudžba stigne na fakultet i kada se preuzme od strane CIP zaposlenika. Zaposlenik koji je naručio opremu dobiva obavijest od CIP-a da ju može preuzeti i prilikom preuzimanja potpisuje da je preuzeo opremu koju je naručio.  
  
Traži se izrada softvera koji bi zamijenio postojeći Excel obrazac i fizički prijenos dokumenata. Pomoću softvera, svaki zaposlenik treba moći podnijeti novi zahtjev za nabavu, vidjeti popis postojećih zahtjeva i status u kojem se zahtjev trenutno nalazi. Pri svakoj promjeni statusa zahtjeva (npr. odobren od strane računovodstva, ili oprema pristigla), o promjeni je potrebno obavijestiti zaposlenika (naručitelja opreme) putem e-pošte. Zaposlenik koji je voditelj projekta bi trebao vidjeti popis zahtjeva koji čekaju njegovo odobrenje, te ih moći odobriti ili odbiti. Voditeljica računovodstva i prodekanica za poslovanje bi trebale također vidjeti zahtjeve koje čekaju njihovo odobrenje, te bi ih trebale moći odobriti ili odbiti (u slučaju gdje je zahtjev odbijen obavezno je upisati i razloge odbijanja zahtjeva, na svim razinama). Zaposlenici CIP-a trebaju vidjeti sve zahtjeve koje je odobrila prodekanica i kada naručena oprema stigne na fakultet, trebaju naznačiti da je oprema stigla. Kao rezultat toga automatski postaje vidljivo u softveru samom zaposleniku koji je naručio opremu da je oprema stigla. Prilikom preuzimanja narudžbe, zaposlenici CIP-a označavaju da je oprema preuzeta od strane naručitelja.  
  
Uprava će periodično zahtijevati od CIP-a izradu izvješća s prikazom vremena trajanja nabave (tj. od trenutka podnošenja zahtjeva od strane zaposlenika, do pristizanja opreme na fakultet). Također, uprava će od CIP-a zatražiti i izvještaj s podacima o broju podnesenih zahtjeva po izvoru financiranja.
Uzimajući u obzir opisani problem i sustav, predlaže se izrada sasvim novog softverskog rješenja koje će nositi ime Order Tracker. Order Tracker bi zamijenio postojeći način stvaranja zahtjeva i značajno olakšao pregled podataka i generiranje izvještaja te praćenje statusa narudžbi i ubrzao proces odobravanja istih.  

## 1.3. Definicije, akronimi i skraćenice  
* **CIP** - Centar za informatičku podršku (fakulteta)  
* **FOI** - Fakultet organizacije i informatike  
  
## 1.4. Reference  
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841  

## 1.5. Struktura dokumenta  
U **poglavlju 2** se obradi detaljniji opis Order Tracker-a. Softver se opiše sa različitih perspektiva i opisuje se interakcija korisnika i samog sustava te interakcija s drugim tehnologijama vezanih uz isto. Nakon toga se u formaliziranom i sažetom obliku opisuju glavne funkcionalnosti koje će imati Order Tracker, kao i osobine krajnjih korisnika programa i dodatni uvjeti koji mogu imati utjecaj na proces razvoja softvera. 
 
U **poglavlju 3** specificirani su funkcionalni zahtjevi za Order Tracker na jednoj osnovnoj razini koja je dovoljna za početak rada programera i dizajnera s osmišljavanjem i implementacijom vlastitih rješenja i početak rada testera s osmišljavanjem testnih slučajeva.  

U **poglavlju 4** definiraju se nefunkcionalni zahtjevi za Order Tracker koje programeri i dizajneri trebaju uzeti u obzir prilikom osmišljavanja dizajna, arhitekture i implementacije tehnologije.  

U **poglavlju 5** vizualiziraju se interakcije korisnika s Order Tracker-om na način da se skiciraju prikazi grafičkog korisničkog sučelja (GUI) za različite zaslone. Skice ne predstavljaju završnu odluku o dizajnu sučelja Order Tracker-a.  

# 2. OPĆENITI OPIS  
## 2.1. Perspektiva proizvoda  
Order Tracker je zamišljen kao samostalni (engl. standalone) sustav koji bi u potpunosti zamijenio postojeći sustav narudžbe na FOI-u, a interakcije s drugim vanjskim sustavima nisu predviđene.  

Bazu podataka o zahtjevima bi bila na serveru kako bi joj krajnji korisnici preko aplikacije sa vlastitih računala (client-side) mogli pristupiti i ažurirati. Predviđena je i mogućnost uvoza prethodno stvorenih zahtjeva staroga sustava u bazu podataka Order Tracker-a.  

Implementacija komunikacijskih ili hardverskih tehnologija nije predviđena obzirom da za to već postoje alternativni programi dostupnih operacijskom sustavu za koju se izrađuje softver.  

## 2.2. Funkcije proizvoda  
Od Order Tracker-a budući korisnici mogu očekivati sljedeće funkcije:  
* Unos novih zahtjeva.  
* Pregled svih zahtjeva.  
* Sortiranje zahtjeva prema kriteriju.  
* Filtriranje zahtjeva prema kriteriju.  
* Mogućnost ovlaštenih računa za odobrenje zahtjeva na njihovoj razini.  
* Kreiranje izvještaja s prikazom vremena trajanja nabave.  
* Kreiranje izvještaja s podacima o broju podnesenih zahtjeva po izvoru financiranja.  
* Pregled statistika o vremenu trajanja različitih faza kroz koje zahtjev prolazi.  

## 2.3. Karakteristike korisnika  
Korisnici softvera Order Tracker su zaposlenici na FOI-u koji naručuju opremu te zaposlenici zaslužni za određivanje dostupnosti financija i članovi uprave zaslužni za odobrenje zahtjeva. Obzirom na različite uloge, moguće je raspoznati pet različitih korisničkih uloga.  

Na najnižoj razini imamo zaposlenika koji samo može stvarati zahtjev, na drugoj razini su zaposlenici CIP-a koji ažuriraju status zahtjeva i nadgledavaju njihovo ispunjavanje, na trećoj razini je voditelj/ica projekta zbog koje se traži zahtjev – voditelj/ica projekta samo mora odobriti ili odbiti zahtjev (obavezno pisati razlog zašto je odbio zahtjev), na četvrtoj razini je vodiiteljica računovodstva koja isto samo mora odobriti ili odbiti zahtjev, te na petoj prodekanica za poslovanje koja ima istu ulogu i koja predstavlja zadnji korak odobrenja zahtjeva.  

Prijava će biti potrebna za pregled podataka aplikacije zbog sigurnosti te kako bi se moglo prepoznati osobu koja trenutno koristi aplikaciju i automatski će se moći vidjeti i digitalni potpis osobe. Svi zaposlenici posjeduju naprednu razinu informatičke pismenosti.  

## 2.4. Ograničenja  
Obzirom da se radi o poslovnom procesu nabave za projekte na fakultetu, podaci moraju biti sakriveni od neovlaštenih osoba. Osim sigurnosnih ograničenja te ograničenje operacijskog sustava, drugih ograničenja nema pošto sustav ne surađuje s drugim programima ili sustavima. Hardverske potrebe softvera zadovoljavati će većina današnjih i budućih računala. Naručitelj softvera (uprava) nije postavila dodatna ograničenja u domeni tehnike, metode ili alata pomoću kojih se softver može izraditi, ali se od izvođača očekuje da će Order Tracker biti u skladu s dobrim praksama struke i na vrijeme izrađen.  

## 2.5. Pretpostavke i ovisnosti
Ne očekuju se značajne izmjene u odabranoj tehnologiji do mjere da bi izazvale promjene na razini softverskih zahtjeva izraženih u ovom dokumentu.  

## 2.6. Ostalo  
Order Tracker će mjeriti vrijeme potrebnog za izradu zahtjeva i štopati će vrijeme za svaku individualnu fazu odobrenja zahtjeva te će mjeriti vrijeme između konačnog odobrenja zahtjeva i vrijeme kada CIP zaposlenik naznači da je stigla oprema. Dostupnost statistike o vremenu provedenog u aplikaciji prema ulozi korisnika je funkcija vrlo niskog prioriteta.  

# 3. SPECIFIČNI FUNKCIONALNI ZAHTJEVI
Identifikator | Zahtjev | Obrazloženje | Način provjere | Prioritet [1-5] | Izvor/Porijeklo 
------------  | ------- | ------------ | -------------- | --------------- | ---------------
FZ-1 | Sustav će omogućiti pristup samo autentificiranim korisnicima. | Budući da se radi o internim poslovnim procesima organizacije, važno je ove informacije dopustiti na pregled samo određenim osobama. | Pokušaj prijave s nepostojećim računom će ustvrditi ako sustav dopušta bilo kojem korisničkom imenu i lozinku da uđe u sustav, ili samo autentificiranim korisnicima. | 1 | Uprava Fakulteta organizacije i informatike.
FZ-2 | Sustav će omogućiti ažuriranje statusa zahtjeva i razine odobrenja zahtjeva ovlaštenim korisnicima. | Svaki zahtjev za nabavu treba biti odobren na više razine, čime se mijenja status zahtjeva. Nakon krajnjeg odobrenja zahtjeva, zahtjev je primljen i počinje proces realizacije narudžbe. Bez mogućnosti odobrenja zahtjeva ne može se uspostaviti narudžba opreme. Također je ova funkcija temelj za obavještavanje naručitelja da je stigla oprema koju su naručili. | Davanje odobrenja ili odbijanje zahtjeva (s napisanim razlogom zašto), općenito promjena statusa zahtjeva treba biti vidljivo u sustavu. | 1 | Uprava Fakulteta organizacije i informatike.
FZ-3 | Sustav će omogućiti uvoz podataka o postojećim zahtjevima za nabavu. | Mogućnost uvoza podataka bi značajno olakšao unos već postojećih zahtjeva izvan Order Tracker-a. | Usporedba nakon uvoza datoteke ako su podaci zahtjeva stvorenog u sustavu isti kao oni u datoteci. | 3 | Uprava Fakulteta organizacije i informatike.
FZ-4 | Sustav će omogućiti ručni unos novih zahtjeva za nabavu. | Korisnici svih razina moraju moći stvoriti novi zahtjev za nabavu opreme u bilo kojem trenutku. | Novi zahtjev mora biti vidljiv u sustavu svim korisnicima. | 1 | Uprava Fakulteta organizacije i informatike.
FZ-5 | Sustav će omogućiti pregled svih zahtjeva za nabavu koje je stvorio korisnik. | Korisnici trebaju u svakome trenutku imati uvid u status i popis svojih zahtjeva. | Podaci o svim zahtjevima koje je stvorio individualni korisnik trebaju biti vidljivi u sustavu za taj korisnik. | 1 | Uprava Fakulteta organizacije i informatike.
FZ-6 | Sustav će omogućiti pregled zahtjeva za nabavu prema fazi odobrenja odnosno statusu zahtjeva. | Dok se čeka na opremu, onaj tko ju je naručio treba znati ako zahtjev još čeka odobrenje, ako je oprema već na putu ili ako je već stigla. Zaposlenicima CIP-a je potrebno znati ako je oprema stigla kako bi obavijestili naručitelja opreme i kako bi mogli naznačiti da je oprema primljena. | Ako filter prema statusu zahtjeva prikazuje samo zahtjeve koje imaju taj status onda je zahtjev ispunjen. | 4 | Uprava Fakulteta organizacije i informatike.
FZ-7 | Sustav će omogućiti samo pregled onih zahtjeva i funkcija koji su relevantni za ulogu korisničkog računa koji je prijavljen. | Osobama s računima čija je uloga manja ne smiju biti dostupne opcije uloge koju on nema. Osobama viših razina ovlasti trebaju biti dostupni zahtjevi koji čekaju njihovo odobrenje ili odbijanje. | Zahtjevi i opcije koji su relevantni samo ulozi prijavljenog korisničkog računa trebaju biti vidljivi korisniku. Ako korisnički račun niže razine ovlasti može vidjeti podatke ili pristupiti funkcijama koje bi trebale biti dostupne samo osobama viših razina ovlasti, onda zahtjev nije pravilno implementiran. | 4 | Uprava Fakulteta organizacije i informatike.
FZ-8 | Sustav će omogućiti kreiranje izvještaja s prikazom vremena trajanja nabave. | Važno je poznavati vrijeme trajanja nabave određenih oprema kako bi se moglo ustvrditi postojanje problema u lancu nabave ili nedostajanje opreme nakon dugog perioda. | Usporedba vremena trajanja nabave zahtjeva nabave u sustavu s rezultatima u izvještaju treba rezultirati jednakošću u podacima istih. | 3 | Uprava Fakulteta organizacije i informatike.
FZ-9 | Sustav će omogućiti kreiranje izvještaja s podacima o broju podnesenih zahtjeva po izvoru financiranja. | Važno je znati koji su izvori financiranja češće korišteni od drugih kako bi se znalo gdje treba ulagati sljedeće investicije i financije. | Usporedba broja podnesenih zahtjeva po izvoru financiranja u sustavu s rezultatima u izvještaju. | 3 | Uprava Fakulteta organizacije i informatike.
FZ-10 | Sustav će omogućiti pregled statistika o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanja nabave. | Statistika o vremenu potrebnog za svaku individualnu fazu odobrenja zahtjeva te trajanje nabave će dati uvid u procese koji usporavaju cjelokupni poslovni proces. | Mjerit će se vrijeme potrebnog za stvaranje zahtjeva i za druge faze statusa zahtjeva koristeći štopericu ili vođenjem bilješki o vremenima odobrenja zahtjeva, te će se stvoriti izvještaj – ako se vremena podudaraju sa štopericom onda je zahtjev uspješno implementiran. | 4 | Uprava Fakulteta organizacije i informatike.
FZ-11 | Sustav će omogućiti pregled statistika o vremenu provedenog u aplikaciji prema ulozi korisnika i korisničkom računu. | Statistika o vremenu provedenom unutar Order Tracker-a će značajno pomoći u analizi o isplativosti investicije. Analiza na razini korisničkih računa može dati uvid u tome tko se bolje snalazi softverskim rješenjem i omogućiti će praćenje njihovog napretka u vještini korištenja ovog softvera. | U sustav će biti ulogiran samo jedan korisnik koji će provjeriti statistiku dva puta, u vremenskom razmaku od pet minuta. Ako nakon pet minuta, vrijednost količine vremena provedenog u aplikaciji u kategoriju njihove korisničke uloge poraste za pet  minuta onda će se ustvrditi da je zahtjev uspješno implementiran nakon što se ista provjera odradi i za ostale uloge. | 5 | Uprava Fakulteta organizacije i informatike.
  
## 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)  
U prvim iteracijama softvera samo će se realizirati zahtjevi s najvećim prioritetima:  
* **FZ-1** – Sustav će omogućiti pristup samo autentificiranim korisnicima.  
* **FZ-2** – Sustav će omogućiti ažuriranje statusa zahtjeva i razine odobrenja zahtjeva ovlaštenim korisnicima.  
* **FZ-4** – Sustav će omogućiti ručni unos novih zahtjeva za nabavu.  
* **FZ-5** – Sustav će omogućiti pregled svih zahtjeva za nabavu koje je stvorio korisnik.

U sljedećim verzijama plan će biti realizirati ostale zahtjeve:  
* **FZ-3** – Sustav će omogućiti uvoz podataka o postojećim zahtjevima za nabavu.  
* **FZ-6** – Sustav će omogućiti pregled zahtjeva za nabavu prema fazi odobrenja odnosno statusu zahtjeva.  
* **FZ-7** – Sustav će omogućiti samo pregled onih zahtjeva i funkcija koji su relevantni za ulogu korisničkog računa koji je prijavljen.  
* **FZ-8** – Sustav će omogućiti kreiranje izvještaja s prikazom vremena trajanja nabave.  
* **FZ-9** – Sustav će omogućiti kreiranje izvještaja s podacima o broju podnesenih zahtjeva po izvoru financiranja.  
* **FZ-10** – Sustav će omogućiti pregled statistika o vremenu potrebnog za svaku fazu odobrenja zahtjeva i za vrijeme trajanja nabave.  
* **FZ-11** – Sustav će omogućiti pregled statistika o vremenu provedenog u aplikaciji prema ulozi korisnika i korisničkom računu.  

# 4. NEFUNKCIONALNI ZAHTJEVI  
## 4.1. Izgled softvera  
**NFZ-1** - Sustav će interakciju s korisnikom provoditi pomoću grafičkih sučelja  
**NFZ-2** - Sustav će pratiti formalan/korporativni stil grafičkog sučelja sukladno s grafičkom temom FOI  

## 4.2. Upotrebljivost softvera  
**NFZ-3** - Sustav će dati upozorenja kod odustajanja od stvaranja ili ažuriranja zahtjeva  
**NFZ-4** - Sustav će dati upozorenja kod odustajanja od stvaranja izvještaja  
**NFZ-5** - Sustav će dati upozorenje kada korisnik pokušava izbrisati stavak  

## 4.3. Performanse softvera  
**NFZ-6** - Sustav će biti dostupan 24 sata na dan, 365 dana u godini  
**NFZ-7** - Sustav će osigurati mogućnost simultanog korištenja minimalno 3 korisnika  
**NFZ-8** - Sustav neće dopustiti više korisnika da istovremeno ažuriraju podatke zahtjeva  

## 4.4. Izvođenje softvera i okruženje  
**NFZ-9** - Sustav će raditi za Windows 10 operacijski sustav  

## 4.5. Sigurnost i privatnost  
**NFZ-10** - Sustav će pružiti mogućnost odjave korisnika  

## 4.6. Ostalo  
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.  

# 5. SKICE ZASLONA  
## 5.1. Skica zaslona za prijavu u aplikaciju  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.1.Skica%20zaslona%20za%20prijavu%20u%20aplikaciju.png)
## 5.2. Skica zaslona za pregled zahtjeva  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.2.Skica%20zaslona%20za%20pregled%20zahtjeva.png)
## 5.3. Skica zaslona za stvaranje novog ili ažuriranje postojećeg zahtjeva
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.3.Skica%20zaslona%20za%20stvaranje%20novog%20ili%20a%C5%BEuriranje%20postoje%C4%87eg%20zahtjeva.png)
## 5.4. Skica zaslona za stvaranje nove ili ažuriranje postojeće ponude za zahtjev  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.4.Skica%20zaslona%20za%20stvaranje%20nove%20ili%20a%C5%BEuriranje%20postoje%C4%87e%20ponude%20za%20zahtjev.png)
## 5.5. Skica zaslona za generiranje izvještaja  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.5.Skica%20zaslona%20za%20generiranje%20izvje%C5%A1taja.png)
## 5.6. Skica zaslona za generiranje izvještaja o vremenu trajanja nabave zahtjeva  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.6.Skica%20zaslona%20za%20generiranje%20izvje%C5%A1taja%20o%20vremenu%20trajanja%20nabave%20zahtjeva.png)
## 5.7. Skica zaslona za generiranje izvještaja o broju podnesenih zahtjeva po izvoru financiranja  
![](https://github.com/foivz/pi22-zadace-jfletcher20/blob/master/Documentation/5.7.Skica%20zaslona%20za%20generiranje%20izvje%C5%A1taja%20o%20broju%20podnesenih%20zahtjeva%20po%20izvoru%20financiranja.png)