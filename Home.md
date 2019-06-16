ASP projekat dokumantacija
Tema i opis:
API je namenjen video igricama, moze se implementirati na veci deo restorana. Projekat sadrzi dve aplikacije API i Web aplikaciju, koja predstavlja admin panel na kojoj se vrse CRUD operacije nad entititetima koje obicni korisnici ne mogu da menjanju. API predstavlja skup endpointa preko kojih korisnik API-a moze da se registruje, loguje koje je omoguceno pomocu JWT tokena , uplacuje novac u svoj novcanik , lista svoje transakcije(uplata novca, i sve cene narudzbina), proverava stanje svog racuna, posalje mail admin-u. Za korisnika je takodje omogucena korpa u koju dodaje jela, kao i mogucnost da azurira kolicinu artikala koju zeli da kupi. Korisnik takodje moze da update-uje svoje podatke putem API-a.

Dodatna uputstva
Rute
Za rutu Dish obican korisnik moze samo da izlista sva jela, odnosno samo api/dish , dok ostali endpoint-i su dostupni samo adminu. Rute koje ne ahtevaju slanje nikakvih parametara , znaci da se operacija radi preko id-a koji se sadrzi u tokenu

FakeData
Nakon pokretanja migracija, pokrenuti konzulnu aplikaciju FakeData(Applications/FakeData) koja ce popuniti tabele podacima i kreirati naloge sa kojima mozete da vrsite testiranja( admin i korisnik)

Autorizacija preko swagger-a
Kada se dobije token nakon logovanja, nije dovoljno samo njega nalepiti u Authorize, vec prvo napisati rec Bearer

Primer: Bearer jdnfsisdbfldshbafkbdfhbsadfuibdsakljvbsdakjbndoasufhaiuhbfjsdfdfsfgg

Parametri za Mail
Unesite svoje parametre u API/appsettings.json

Parametri za logovanje
1.Admin email: admin@admin.com password : admin

2.User email: korisnik@korisnik.com password : korisnik

Update
Prilikom updetovanja obrisati sve parametre koji se ne updete-uju i poslati samo one koje zelite da promenite.

Dijagram baze - kliknite na link