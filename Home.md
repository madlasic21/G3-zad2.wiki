|Rbr.| Naziv poglavalja| Upute
|----|-----------------|-------
|2.|Općeniti opis|
|2.1.|Perspektiva proizvoda| Softversko rješenje treba omogućiti nastavnicima lakše ocjenjivanje studenta. Softversko rješenje nije samostalno, već ovisi o bazi podataka iz studomata koje automatski nastavniku izrađuje novu bazu podataka studenta koje treba ocijeniti u zadanom semestru. Nakon što nastavnik ocijeni studenta na studomatu se treba automatski ažurirati prolaz studentu te zbrajanje ECTS-a i omogućavanje daljnjih upisa u svom akademskom putu.
|2.2|Funkcije proizvoda| Pristup vanjskoj bazi podataka, ograničiti pristup uvidu ocjena i evidencije studenta, omogućiti promjenu podataka, mora postojati prijava u sustav za svakog nastavnika, prijedlog ocjene, evidentiranje bodova, kreiranje liste studenta sa zabranom potpisa
|2.3|Karakteristike korisnika|Korisnici našek softverskog rješenja će biti nastavnici/profesori, studenti i administrator. Profesori će koristiti aplikaciju za lakši pristup bodova od studenta te zaključivanje ocijene na kraju kolegija. Studenti koriste aplikaciju za pregled ocijena. Administrator služi aplikaciju kako bi mogao upravljati svim podacima između studenta i nastavnika.
|2.4.|Ograničenja|Ograničenja na koja možemo naići su najviše vezana za sigurnost podataka. U analizi problema znamo da su ovi podaci privatni za svakog studenta i osijetljivi, s toga ih treba prilagoditi sa GDRP-om. Također, sustav treba bit prilagođen drugim sustavima kao što su ELF na kojem studenti prate svoje kolegije, te Studomat na kojem se nalaze svi dosadašnji predmeti i ocijene(i razno). Softversko rješenje mora biti stabilno i moramo ga prilagoriti različitim hardverima(pametni telefoni, laptopi, tableti i sl.)
|2.5.|Pretpostavke i ovisnost| Pretpostavke i otvorena pitanja koja možemo očekivati s obzirom na novo softversko rješenje su: "Kako će biti osigurani podaci?", "Kako prepoznati ovlaštene korisnike?", "Može li se riješenje izmijeniti?" i sl. U slučaju promjene zakona moramo biti spremni na izmjenu softverskog rješenja.
|2.6.|Ostalo| Bitne preformanse softverskog rješenja je da ima dobru zaštitu podataka jer su podaci privatni i osijeljivi, te treba bit omogućen obrađivati puno podataka.
|3|Funkcionalni zahtjevi|Prvi funkcionalni zahtjev je registracija studenta koji mora omogućiti nastavnicima registraciju studenata za kolegij Programsko inženjerstvo, omogućiti brzi skupni unos studenata u sustav, za svakog studenta, sustav treba pohraniti osnovne informacije kao što su ime, prezime, broj indeksa, kontakt informacije i slično te samo nastavnici trebaju imati pristup ovoj funkciji. Drugi funkcionalni zahtjev je evidencija bodova koji mora omogućivati nastavnicima unos i evidentiranje bodova koje studenti ostvaruju po definiranim elementima praćenja, svaki unos bodova mora imati informaciju o tome koji je nastavnik unio bodove, nastavnici trebaju moći definirati elemente praćenja i bodovnu skalu, samo nastavnici trebaju imati pristup ovoj funkciji. Sljedeći funkcionalni zahtjev je prikaz detaljnih rezultata praćenja koji će omogućiti nastavnicima pregled svih detaljnih rezultata praćenja za sve studente koji su ostvarili pravo na potpis i informacije o detaljnim rezultatima praćenja trebaju biti dostupne samo nastavnicima. Sljedeće je definiranje modela praćenja koji će omogućiti nastavnicima da definiraju modele praćenja i uvjete koje studenti moraju ostvariti, nastavnici trebaju moći promijeniti modele praćenja tijekom semestra, samo nastavnici trebaju imati pristup ovoj funkciji. Peti funkcionalni zahtjev je generiranje prijedloga ocjene na temelju ostvarenih bodova i bodovne skale, sustav treba generirati prijedlog ocjene za studenta, nastavnik sam unosi ocjenu koju smatra ispravnom, samo nastavnici trebaju imati pristup ovoj funkciji. Šesti funkcionalni zahtjev je evidencija zabrane potpisa: omogućiti nastavnicima pregled popisa studenata koji nisu ostvarili uvjete za potpis, popis studenata bez uvjeta za potpis mora biti dostupan samo nastavnicima. Zadnji funkcionalni zahtjev je ograničenje pristupa u kojem  sustav mora ograničiti pristup evidenciji bodova, popisu studenata i detaljnim rezultatima praćenja samo na nastavnike, studenti i ostali korisnici ne smiju imati pristup ovim funkcijama, administratorski pristup smije imati samo administrator.

|Identifikator|FZ-01
|-------------|-----
|Zahtjev| Sustav će omogućiti korisnicima da se prijave na platformu putem svojih računa uz provjeru ispravnosti korisničkih podataka.
|Obrazloženje| Ovaj zahtjev je potreban kako bi se osigurala sigurnost i privatnost korisničkih podataka, te omogućila personalizirana korisnička iskustva.
|Način provjere| Provjera autentičnosti korisničkog računa putem e-mail adrese ili telefonskog broja.
|Prioritet| 1
|Izvor/Porijeklo| Korisnički zahtjev

|Identifikator|FZ-02
|-------------|-----
|Zahtjev| Sustav će omogućiti korisnicima da pretražuju i pregledavaju dostupne tečajeve i materijale na platformi.
|Obrazloženje| Ovaj zahtjev je potreban kako bi se korisnicima omogućio pregled dostupnih tečajeva i njihovih detalja, te lakše pronalaženje odgovarajućih tečajeva.
|Način provjere| Provjera je li korisniku omogućeno pregledavanje svih dostupnih tečajeva i materijala.
|Prioritet| 2
|Izvor/Porijeklo| Korisnički zahtjev

|Identifikator|FZ-03
|-------------|-----
|Zahtjev| Sustav će omogućiti korisnicima da se upišu na tečajeve putem platforme.
|Obrazloženje| Ovaj zahtjev je potreban kako bi se korisnicima omogućio jednostavan i brz proces upisa na željene tečajeve.
|Način provjere| Provjera je li korisnicima omogućeno upisivanje na željene tečajeve bez problema.
|Prioritet| 2
|Izvor/Porijeklo| Korisnički zahtjev

|Identifikator|FZ-04
|-------------|-----
|Zahtjev| Sustav će omogućiti korisnicima da prate svoj napredak u tečajevima i pregledavaju njihove rezultate.
|Obrazloženje| Ovaj zahtjev je potreban kako bi se korisnicima omogućilo praćenje vlastitog napretka i ocjena, te poboljšanje korisničkog iskustva.
|Način provjere| Provjera je li korisnicima omogućeno pregledavanje njihovog napretka i rezultata u tečajevima.
|Prioritet| 3
|Izvor/Porijeklo| Korisnički zahtjev

|Identifikator|FZ-05
|-------------|-----
|Zahtjev| Sustav će generirati prijedlog ocjene za studenta na temelju ostvarenih bodova i bodovne skale. Nastavnik će imati mogućnost unosa ocjene koju smatra ispravnom. Samo nastavnici će imati pristup ovoj funkciji.
|Obrazloženje| Funkcija je potrebna kako bi se omogućilo automatsko generiranje prijedloga ocjene na temelju unesenih bodova i definirane bodovne skale. Nastavniku se omogućuje ručni unos ocjene ako smatra da automatski generirana ocjena nije točna.
|Način provjere| Nastavnik će ručno provjeriti prijedlog ocjene za nekoliko različitih slučajeva te provjeriti je li ocjena ispravno generirana. Testni scenarij bi mogao uključivati studente s različitim brojem ostvarenih bodova i različitim bodovnim skalama.
|Prioritet| 2
|Izvor/Porijeklo|  Korisnički zahtjev


|Identifikator|FZ-06
|-------------|-----
|Zahtjev| Sustav će omogućiti nastavnicima pregled popisa studenata koji nisu ostvarili uvjete za potpis. Popis studenata bez uvjeta za potpis bit će dostupan samo nastavnicima.
|Obrazloženje| Funkcija je potrebna kako bi se omogućilo lakše i učinkovitije praćenje studenata koji nisu ostvarili uvjete za potpis. Nastavnicima se omogućuje pregled popisa kako bi mogli donijeti odluke o daljnjem radu sa studentima.
|Način provjere| Testni scenarij bi mogao uključivati provjeru ispravnosti popisa bez uvjeta za potpis za nekoliko različitih kolegija i različitih nastavnika.
|Prioritet| 3
|Izvor/Porijeklo|  Korisnički zahtjev

|Identifikator|FZ-07
|-------------|-----
|Zahtjev| Sustav treba ograničiti pristup evidenciji bodova, popisu studenata i detaljnim rezultatima praćenja samo na nastavnike. Studenti i ostali korisnici ne smiju imati pristup ovim funkcijama. Administratorski pristup smije imati samo administrator.
|Obrazloženje| Ograničenje pristupa ovim funkcijama je važno za zaštitu privatnosti podataka studenata i održavanje integriteta akademskog procesa. Samo nastavnici trebaju imati pristup informacijama o bodovima, popisu studenata i detaljnim rezultatima praćenja.
|Način provjere| Provjera će se provesti pregledom sustava kako bi se utvrdilo da li su svi korisnici do kojih ne bi trebali imati pristup ovoj informaciji ograničeni u svojem pristupu.
|Prioritet| 1 
|Izvor/Porijeklo| Korisnički zahtjev