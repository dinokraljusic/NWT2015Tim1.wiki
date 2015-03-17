# MODULI
## Sistemski modul
Sistemski modul uključuje:
 1. Bazu podataka sa admin pravima za upravljanje
 2. Korisnike sa mogućnošću registracije i postavljanja svoje ponude na site,
 3. Admin korisnike koji upravljaju stranicom,
 4. Guest korisnike koji koriste usluge stranice. 

##   Registracija i login 
Guest korisnik prilikom rezervacije ili narudžbe jela mora da izvrši registraciju. Podaci obavezni za unos su:
  1. Ime
  2. Prezime
  3. Email
  4. Adresa
  5. Telefon
  6. Username
  7. Password
Nakon što se korisnik uspješno registruje, sistem će automatski poslati email poruku na njegovu email adresu. Kako bi aktivirao svoj korisnički nalog, korisnik mora kliknuti na link koju mu je proslijeđen.

##  Admin modul
Admin korisnik ima sva prava upravljanja aplikacijom i bazom podataka. Ovaj modul ima sljedeće karakteristike:
  1. Omogućavanje prijave korisnika na sistem
  2. Ukoliko se radi o novom korisniku koji do sada nije koristio aplikaciju potrebno je omogućiti njegovu     registraciju
  
##  Korisnički modul
Korisnik sistema ima sljedeće mogućnosti:
   1. Prijava na sistem
   2. Registracija
   3. Pregled restorana
   4. Pretraga restorana
   5. Uvid u restorane sa najvećom ocjenom
   6. Ocjenjivanje restorana
   7. Pregled menija
   8. Online rezervacija stolova
   9. Dodavanje vlastitog restorana 

##  Feed modul
Svi korisnici imaju pristup feedu na naslovnoj strani koji prikazuje slijedeće:
  1. Top restorani (sa najvišom ocjenom)
  2. Top jela (sa najvišom ocjenom)

##  Online rezervacije
  1. Logirani korisnici će imati mogućnost rezervisanja stolova.
  2. Korisnik će imati uvid u raspoloživi broj stolova za rezervisanje, te unosi broj osoba i vrijeme.
  3. U slučaju da korisnik unese veći broj od maksimalno raspoloživih mjesta za sjedenje, treba izbaciti određeno upozorenje. 
  4. Nakon uspješne rezervacije ispisat će se poruka.

##  Pretraga
Modul za pretraživanje je dostupan svim korisnicima. Pretraga se može izvršavati po sljedećim stavkama:
  1. Naziv restorana (puni naziv ili ključne riječi)
  2. Naziv jela (puni naziv ili ključne riječi)
  3. Lokacija restorana 
  4. Po visini ocjene

##  Modul za glasanje
Modul za glasanje je omogućen isključivo za logirane korisnike, i pruža im slijedeće:
  1. Ocjenjivanje restorana ili jela sa ocjenom u rasponu 1-5
  2. Poništavanje li editovanje date ocjene

Ne registrovani korisnici će moći vidjeti prosječnu ocjenu koja se odnosi na restoran ili jelo.

