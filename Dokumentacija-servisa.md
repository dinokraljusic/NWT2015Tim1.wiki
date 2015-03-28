# Korisnici

http://nwt1.ddns.net:3000/api/users/ - URI

POST http://nwt1.ddns.net:3000/api/users/ dodavanje novog korisnika. Potrebni parametri email, password, password_confirmation, name, lastname, username. Primjer:  

_{"user": {_
  _"email" : "test@test.ba", "password":"password1234", "password_confirmation" : "password1234", "name":"Test", "lastname":"Testic", "username":"test"}}_

GET http://nwt1.ddns.net:3000/api/users/{id} prikaz korisnika sa zadanim id-om

PUT http://nwt1.ddns.net:3000/api/users/{id} update korisnika sa zadanim id-om (isti parametri kao i za CREATE)

DELETE http://nwt1.ddns.net:3000/api/users/{id} brisanje korisnika sa zadanim id-om


# Restorani

http://nwt1.ddns.net:3000/api/restaurant/ - URI

POST http://nwt1.ddns.net:3000/api/restaurant/ dodavanje novog restorana. Potrebni parametri name, address, user_id.

GET http://nwt1.ddns.net:3000/api/restaurant/{id} prikaz korisnika sa zadanim id-om

PUT http://nwt1.ddns.net:3000/api/restaurant/{id} update korisnika sa zadanim id-om (isti parametri kao i za CREATE)

DELETE http://nwt1.ddns.net:3000/api/restaurant/{id} brisanje restoranasa zadanim id-om

# Role

http://nwt1.ddns.net:3000/api/role/   - URI

POST http://nwt1.ddns.net:3000/api/role/ dodavanje nove role. Potrebni parametri name.

GET http://nwt1.ddns.net:3000/api/role/{id} prikaz role sa zadanim id-om

PUT http://nwt1.ddns.net:3000/api/role/{id} update role sa zadanim id-om (isti parametri kao i za CREATE)

DELETE http://nwt1.ddns.net:3000/api/role/{id} brisanje role sa zadanim id-om

# Rezervacije

http://nwt1.ddns.net:3000/api/reservation   - URI

POST http://nwt1.ddns.net:3000/api/reservation dodavanje nove rezervacije. Potrebni parametri num, restaurant_id, user_id  (num - broj osoba)

GET http://nwt1.ddns.net:3000/api/reservation/{id} prikaz rezervacije sa zadanim id-om

PUT http://nwt1.ddns.net:3000/api/reservation/{id} update rezervacije sa zadanim id-om

DELETE http://nwt1.ddns.net:3000/api/reservation/{id} brisanje rezervacije sa zadanim id-om

# Ocjene

http://nwt1.ddns.net:3000/api/rating  - URI 

POST http://nwt1.ddns.net:3000/api/rating  dodavanje nove ocjene. Potrebni parametri user_id, restaurant_id, rate

GET http://nwt1.ddns.net:3000/api/rating/{id} prikaz ocjene sa zadanim id-om