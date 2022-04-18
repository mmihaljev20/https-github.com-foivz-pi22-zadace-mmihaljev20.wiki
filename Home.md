<h1 align='center'>Specifikacija softverskih zahtjeva za evidentiranje tehničke opreme i licenci u vlasništvu fakulteta
</h1>

# 1. Uvod

## 1.1. Svrha
Specificirati zahtjeve softvera  za evidentiranje tehničke opreme i licenci u vlasništvu fakulteta.
Dokument je namijenjen za čitati i razumijeti  programerima, testerima, softverskim arhitektima (studentima) i naručiteljima (nastavnicima kolegija).

## 1.2. Opseg
Rješenje se bavi na zahtjev fakulteta.
Upotrebljavati će se softversko rješenje u kontekstu evidencije opreme.
Naziv softverskog rješenja koji će se u ostatku dokumenta upotrebljavati je "Novo softversko rješenje za evidenciju opreme".
Radi se o potpuno novom softverskom rješenju.
Softver će raditi: evidenciju zaprimljene tehničke opreme, podaci o opremi, rezervacija opreme.
Softver neće bilježiti moguću oštećenu opremu pri povratku posudbe.
Prednosti softvera: brža evidencija posuđene tehničke opreme i osobe koja ju je posudila, rezervacija, kontrolirani unos podataka i izvještaji…


## 1.3. Definicije,akronimi i skracenice
Način korištenja opreme ( misli se na razlog posudbe ).

## 1.4. Reference
IEEE Recommended Practice for Software Requirements Specifications.
Specifikacija zahtjeva fakulteta.

## 1.5. Struktura dokumenta
U drugom poglavlju se nalazi sadržaj budućeg softverskog rješenja…
U trećem poglavlju unosimo funkcionalne zahtjeve…
U četvrtom poglavlju upisujemo nefunkcionalne zahtjeve.
U petom poglavlju se nalazi skica sučelja softvera.

# 2. OPĆENITI OPIS

## 2.1. Perspektiva prozvoda
Ovo softversko rješenje je potpuno samostalno rješenje.
Ima interakciju i povezanost sa Moodle sustavom.
Nema izravne interakcije sa hardverom ili komunikacijskim uređajima.

## 2.2. Funkcije proizvoda
Ograničavanje pristupa evidenciji.
Evidentiranje i unos jedinstvenog identifikatora zaprimljene opreme i osobe odgovorne za nabavu te opreme.
Pregledavanje registra opreme te način korištenja.
Rezervacija opreme.
Evidencija posudbe.
Pregled statističkih podataka.
Slanje notifikacija o opremi.
Pregled i zapis izvora financiranja.

## 2.3. Karakteristike korisnika
Zaposlenici fakulteta (Nastavnici) – svi nastavnici imaju istu razinu dozvola.
Studenti – samo odobrenjem fakulteta ili nastavnika su u mogućnosti korištenju.

## 2.4. Ogranicenja
Treba voditi računa o GDPR odrednicama.
Izvođač je obavezan koristiti vodopadni model u razvoju softvera.

# 3. FUNKCIONALNI ZAHTJEVI
| *Identifikator* | FZ-1 |
| --- | --- |
| *Zahtjev* | Sustav će omogućiti ograničavanje pristupa evidenciji |
| *Obrazlozenje* | Sustav radi sa važnim podacima stoga treba omogućiti pristup samo ovlaštenim osobama na upotrebu (čitanje/uređivanje/korištenje) |
| *Nacin provjere* | Pokušaj pristupa sustavu sa odgovarajućim korisničkim podacima rezultira uspjehu pristupa, pokušaj pristupa sa neodgovarajućim korisničkim pristupom rezultira neuspjehu |
| *Prioritet[1-5]* | 1 |
| *Izvor* | Zaposlenici fakulteta |

| *Identifikator* | FZ-2 |
| --- | --- |
| *Zahtjev* | Sustav će omogućiti evidenciju zaprimljene opreme, unos podataka i pregled osobe odgovorne za nabavu te opreme |
| *Obrazlozenje* | Evidentiranje i unos jedinstvenog identifikatora zaprimljene opreme i osobe odgovorne za nabavu te opreme |
| *Nacin provjere* | Ručno upisani podaci opreme trebaju biti trajno pohranjeni u bazu podataka i dostupni na uvid isto kao i odgovorna osoba |
| *Prioritet[1-5]* | 2 |
| *Izvor* | Zaposlenici fakulteta |

| *Identifikator* | FZ-3 |
| --- | --- |
| *Zahtjev* | Sustav će omogućiti pregledavanje registra opreme |
| *Obrazlozenje* | Sustav će omogućiti pregledavanje registra opreme (slobodne i trenutno zauzete) i razlog posudbe te opreme |
| *Nacin provjere* | Već prije uneseni podaci opreme i bilješke moraju biti mogući na uvid  |
| *Prioritet[1-5]* | 3 |
| *Izvor* | Zaposlenici fakulteta |

| *Identifikator* | FZ-4 |
| --- | --- |
| *Zahtjev* | Sustav će omogućiti rezervirati opremu |
| *Obrazlozenje* | Sustav će omogućiti rezervaciju opreme za određeno razdoblje  |
| *Nacin provjere* | Ispravna i omogućena rezervacija određene opreme |
| *Prioritet[1-5]* | 4 |
| *Izvor* | Zaposlenici fakulteta |

| *Identifikator* | FZ-5 |
| --- | --- |
| *Zahtjev* | Sustav će omogućiti evidenciju posudbe |
| *Obrazlozenje* | Sustav će omogućiti detaljnu evidenciju slobodne i zauzete opreme . |
| *Nacin provjere* | Prethodno pohranjeni podaci u bazi podataka moraju biti dostupni na uvid |
| *Prioritet[1-5]* | 3 |
| *Izvor* | Zaposlenici fakulteta|

| *Identifikator* | FZ-6 |
| --- | --- |
| *Zahtjev* | Sustav će omogućiti pregled statističkih podataka  |
| *Obrazlozenje* | Pregled statističkih podataka o količini upotrebljivosti pojedine opreme |
| *Nacin provjere* | Ispravnost grafova na temelju prije unesenih podataka |
| *Prioritet[1-5]* | 3 |
| *Izvor* | Zaposlenici fakulteta |

| *Identifikator* | FZ-7 |
| --- | --- |
| *Zahtjev* | Sustav će omogućiti slanje notifikacija o opremi |
| *Obrazlozenje* | Vrlo malen broj zaposlenika je svjesna da oprema postoji, stoga će sustav omogućiti slanje obavijesti korisnicima o postojećoj opremi |
| *Nacin provjere* | Pokušaj slanje poruke korisnicima (zaposlenicima fakulteta) |
| *Prioritet[1-5]* | 4 |
| *Izvor* | Zaposlenici fakulteta |

| *Identifikator* | FZ-8 |
| --- | --- |
| *Zahtjev* | Sustav će omogućiti pregled lokacije posuđene opreme |
| *Obrazlozenje* | U slučaju hitnog povratka opreme ili pronalaženja te određene opreme, sustav će omogućiti pregled lokacije kabineta, laboratorija ili dvorane u kojoj se ta oprema nalazi  |
| *Nacin provjere* | Ručno upisani podaci lokacija opreme trebaju biti trajno pohranjeni u bazu podataka i dostupni na uvid |
| *Prioritet[1-5]* | 3 |
| *Izvor* | Zaposlenici fakulteta |

## 3.1. Dinamika realizacije zahtjeva(engl. Apportioning of requirements)
U inicijalnu verziju softvera ulaze funkcionalni zahtjevi FZ-1, FZ-2, FZ-3, FZ-5, FZ-7.

# 4. NEFUNKCIONALNI ZAHTJEVI

## 4.1. Izgled softvera
NFZ1 - Koristi se formalan i korporativan stil 
NFZ2 - Koriste se crna slova na bijelu podlogu i crvena boja za datume povratka opreme

## 4.2. Performanse softvera
NFZ3 – Sustav će omogućiti istovremeno korištenje barem 10 korisnika 

## 4.3. Izvodenje softvera i okruzenje
NFZ4 – Sustav treba raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom

## 4.4. Sigurnost i privatnost
NFZ5 - Sustav će raditi s podatcima u skladu odredbama GDPR-a

## 4.5. Ostalo
Nema dodatnih nefunkcionalnih zahtjeva

# 5. SKICE ZASLONA

## 5.1. Log in zaslon
![2022_03_21 17_54 Office Lens](https://user-images.githubusercontent.com/100624173/163885274-2366c575-34d1-46de-a7c0-517c3082cd7d.jpg)

## 5.2. Zaslon za rezervaciju opreme
![2022_03_21 17_55 Office Lens](https://user-images.githubusercontent.com/100624173/163885314-f75052ed-93f4-4f23-aa51-f374640e63dc.jpg)

## 5.3. Zaslon za evidenciju opreme
![2022_03_21 17_56 Office Lens](https://user-images.githubusercontent.com/100624173/163885338-139abecd-ce91-4629-80c6-1f81b3cc7c9e.jpg)

