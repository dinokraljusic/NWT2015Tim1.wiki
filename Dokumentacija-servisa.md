# Korisnici

http://localhost:3000/api/users/ - URI

POST http://localhost:3000/api/users/ dodavanje novog korisnika potrebni parametri email, password, password_confirmation, name, lastname, username. Primjer:  

_{"user": {_
  _"email" : "test@test.ba", "password":"password1234", "password_confirmation" : "password1234", "name":"Test", "lastname":"Testic", "username":"test" _
_}}_

GET http://localhost:3000/api/users/[id] prikaz korisnika sa zadanim id-om

PUT http://localhost:3000/api/users/[id] update korisnika sa zadanim id-om (isti parametri kao i za CREATE)

DELETE http://localhost:3000/api/users/[id] brisanje korisnika sa zadanim id-om


# Restorani

http://127.0.0.1:3000//api/restaurant/ - URI

POST http://127.0.0.1:3000//api/restaurant/ dodavanje novog korisnika potrebni parametri email, password, password_confirmation, name, lastname, username. Primjer:  


GET http:/127.0.0.1:3000/api/restaurant/[id] prikaz korisnika sa zadanim id-om

PUT http://127.0.0.1:3000/api/restaurant/[id] update korisnika sa zadanim id-om (isti parametri kao i za CREATE)

DELETE http://127.0.0.1:3000/api/restaurant/[id] brisanje korisnika sa zadanim id-om