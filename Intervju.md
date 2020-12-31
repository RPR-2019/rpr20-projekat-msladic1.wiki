Pitanja za razvoj Aplikacije za upravljanje nastavnim materijalima

Na samom početku ako možete da ukratko objasnite koja je osnovna namjena Vaše aplikacije i šta otprilike očekujete da budete u mogućnosti raditi sa finalnim proizvodom? 

Sada možemo preći na neka konkretnija pitanja.

1.	Ko su planirani korisnici vaše aplikacije (pretpostavka studenti i profesori)?
2.	Da li studentima i profesorima treba omogućiti različita prava pristupa aplikaciji (tj. da studenti mogu samo pregledati i downloadovati nastavne 
        materijale, a profesori ih i objavljivati)?
3.	Da li treba da postoji administrator aplikacije koji nije ni učenik ni profesor i koji ima sva prava pristupa?
4.	Šta sve trebaju sadržavati informacije prilikom registracije korisnika?
5.	Da li je dovoljno da se nakon registracije login obavlja samo pomoću Username i Password?
6.	Da li se login informacije studenata i profesora trebaju u nečemu razlikovati?
7.	Da li je potrebno omogućiti pregledanje nastavnih materijala bez logina (prijavite se kao gost)?
8.	Prilikom pokretanja aplikacije da li želite da na početku prvo bude vidljiv login formular ( u slučaju da je login obavezan) ili želite da bude 
        npr. lista mogućih ciklusa, smjerova i semestara sa linkovima na stranicu koja sadrži predmete tog semestra?
9.	Da li je potrebno omogućiti da profesor „zaključa“ predmet za studente koji nisu logovani ili koji ne pohađaju taj kurs?
10.	U slučaju da je odgovor na prethodno pitanje DA, da li treba omogućiti da se student upiše na kurs, ako profesor to od njega zahtjeva?
11.	Koji sve formati dokumenata trebaju biti podržani (.txt, .pdf, .docx, .ppt, .zip, .rar...)?
12.	Da li registrovani korisnici trebaju imati mogućnost  da postave sliku, tj. avatar za svoj account?
13.	Da li korisnik treba imati mogućnost da otvori pregled na svoj account i po potrebi izmjeni neke informacije? Također da li je potrebno omogućiti promjenu lozinke (u slučaju da se ista zaboravi ili neki drugi razlog)?
14.	U slučaju da je prethodni odgovor DA, da li student prilikom otvaranja pregleda svog accounta treba da ima mogućnost da vidi pretmete na koje je 
        upisan i ako da da li treba omogućiti da pristupi tom predmetu sa te stranice putem nekog linka? Da li profesor koji gleda svoj profil treba da 
        ima mogućnost da vidi studente i broj studenata na predmetu koji predaje i pristupi profilu određenog studenta putem linka?
15.	Da li želite da postoji neka vrsta oglasne ploče i ako da na koji način bi trebala da funkcioniše, tj. šta bi trebalo da se na njoj objavljuje?
16.	Da li želite da prilikom registracije i kasnije logina korisnik dobija informacije o ispravnosti svojih podataka? Ako da da li to treba dok 
        korisnik unosi podatke ili nakon što unese podatke da se obavijesti da format određenog podatka nije korektan?
17.	Da li se nastavni materijali razvrstavaju po predmetima, zatim predmeti po semestrima i smjerovima, a zatim semestri ciklusima studija?
18.	Da li profesor treba imati mogućnost uklanjanja nastavnih materijala ili sakrivanja nastavnih materijala (tako da budu vidljivi njemu, ali ne i 
        studentima i ostalim korisnicima)?
19.	Da li treba omogućiti pretragu, tj. traženje željenih predmeta i pristup stranici tog predmeta?
20.	Da li profesor treba imati mogućnost uređivanja stranice predmeta npr. napisati neku napomenu uz objavljene materijale?
21.	Da li treba implementirati back to top dugme, kada korisnik odskrola prema dole ili dođe do dna stranice?
22.	Da li aplikacija treba biti podržana i na engleskom jeziku?
23.	Da li se početna strana aplikacije treba razlikovati u slučaju da je korisnik logovan i kako?
24.	Da li treba implementirati home button koji će korisnika vratiti na početnu stranicu aplikacije sa npr. stranice nekog predmeta?
25.	Da li imate neki željeni izgled pozadine?
26.	Da li treba podržati light mode i dark mode?
27.	Da li želite na početnoj stranici da bude postavljen neki željeni logo (ako takav postoji)?
28.	Da li početna stranica treba da ima neki meni (i da li imate neku preferiranu poziciju) i da li meni početne stranice i stranice predmeta treba 
        da sadrži različite informacije?
29.	Da li korisnik treba da ima mogućnost prelaska sa svoje naslovne strane na naslovnu stranu aplikacije?
30.	U slučaju da su u prethodnim pitanjima izostavljene neke bitne funkcionalnosti koje želite da budu implementirane, molim Vas da ih navedete i 
        opišete.

Nadam se uspješnoj saradnji i da ćete biti zadovoljni finalnim proizvodom.


**Odgovori**:

1. Da, korisnici aplikacije su studenti i profesori.
2. Da, studenti samo imaju pravo pregleda materijala koji su im dostupni. Profesori su ti koji mogu kreirati nove materijale, uređivati ili brisati stare, upisivati studente na predmet i sl.
3. Da, administrator ima sve privilegije nad sistemom, kao i kreiranje/brisanje predmeta i sl.
4. Prilikom registracije studenta, potrebno je unijeti osnovne informacije poput imena, prezimena, JMBG, roditelja, datum rođenja, prethodno školovanje, broj index-a i sl. Prilikom registracije nastavnika, potrebno je također unijeti ime, prezime, JMBG, datum rođenja, titulu i sl. Osim ovih osnovnih informacija, potrebno je unijeti korisničko ime, email i lozinku koju korisnik želi da koristi. Potrebno je ponuditi i generisano korisničko ime u formatu: <prvo slovo imena><prezime><redni broj ukoliko postoje korisnici s jednakim prethodnim poljima>
5. Da, nakon registracije se korisnik prijavljuje pomoću korisničkog imena i lozinke.
6. Ne, login informacije studenta i profesora se ne razlikuju. Oba imaju korisničko ime i lozinku kojom se prijavljuju.
7. Ne, osoba mora biti prijavljena da bi ikako pristupila aplikaciji.
8. Pošto je login obavezan, to je prvo što se prikaže kada se aplikacija pokrene.
9. Pošto je login obavezan i profesor ili administrator vrše upis studenata, nema potrebe za zaključavanjem predmeta.
10. Prethodno odgovoreno. Profesor ili administrator su ti koji upisuju studente na kurseve, tako da ne treba podržati samostalan upis.
11. Svi koje ste naveli su dovoljni.
12. Da, potrebno je da mogu odabrati sliku ili sa svog računara ili neku sa interneta pomoću linka.
13. Moguće je promijeniti samo određene lične informacije koje nisu kritične, tipa korisničkog imena koje je jedinstveno i nepromjenjivo. Promjenu lozinke je moguće vršiti samo ukoliko je korisnik već prijavljen, ali ne postoji mogućnost za reset lozinke.
14. Da, potrebno je da korisnik nakon prijave ima prikazan nešto slično dashboard-u, na kojem može vidjeti neke informacije o sebi i informacije o predmetima. U slučaju profesora su to predmeti za koje je zadužen, a u slučaju studenta su to predmeti na koje je upisan. Trebalo bi omogućiti da klikom na neku od tih stavki, korisnik može otići na pregled tog predmeta.
15. Oglasna ploča bi bila korisna, pa bi se na dashboardu studenta mogle ispisati posljednje objave, a na posebnoj stranici da mogu pregledati i starije objave. Profesori ili administrator bi mogli kreirati te kratke obavijesti.
16. Da, potrebno je prikazati grešku ukoliko polje nije validnog formata, a greška se može prikazati tek na promjenu polja, ali nije greška ni prilikom pisanja izbaciti grešku.
17. Da.
18. Da.
19. Da.
20. Da, svaka objava profesora može da ima kratki opis i opcionalno neku datoteku prikačenu uz tu objavu.
22. Da.
23. Već smo ranije rekli da korisnik mora biti prijavljen, a rekli smo i da se dashboard studenta i profesora razlikuju.
24. Bilo bi zgodno, ali nije nužno.
25. Ne baš. Dizajn se ostavlja vama na procjenu šta bi bilo najugodnije korisnicima.
26. Nije nužno, ali ukoliko smatrate da možete i da će doprinijeti korisničkom iskustu, možete. Samo nemojte da oduzme fokus od bitnijih stvari.
27. Nije nužno.
28. Potrebno je da aplikacija ima meni sa nekim čestim funkcionalnostima i neka bude jednak meni kroz čitavu aplikaciju.
29. Ustanovili smo da je nakon prijave dashboard ono što korisnik vidi prvo, tako da je to početna strana korisnika, ali bi bilo korisno da može preći sa stranice predmeta na svoj dashboard.
30. Poprilično ste detaljno postavili pitanja, a nadam se da su odgovori dovoljni da imate bolju ideju o aplikaciji.
