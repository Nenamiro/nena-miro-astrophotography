# Nena & Miro Astrophotography

## 1. Svrha projekta

Zajednička astrofotografska web-stranica Nene i Mire, namijenjena predstavljanju vlastitih fotografija, tehničkih podataka o snimanju i autorskih članaka o astronomskim objektima. Dugoročno je moguće dodati iskustva sa snimanja, vlastitu domenu i prodaju fotografskih printeva.

**Javna adresa:** https://nenamiro.github.io/nena-miro-astrophotography/  
**GitHub repozitorij:** https://github.com/nenamiro/nena-miro-astrophotography  
**Hosting:** GitHub Pages  
**Tehnologija:** statički HTML, CSS i JavaScript; bez baze podataka.

## 2. Vizualni identitet i načela

- Naziv uvijek prikazivati kao **Nena & Miro Astrophotography**.
- Tamna, elegantna fotografska galerija sa srebrnoplavim naglascima i diskretnim efektima.
- Fotografije su u prvom planu; bez agresivnih animacija ili nepotrebnih ukrasa.
- Potpuno prilagodljiv prikaz na računalu i mobitelu, uključujući iPhone 13, bez horizontalnog pomicanja.
- Hrvatski i engleski jezik (HR/EN). Odabir jezika treba ostati zapamćen pri prelasku između stranica.
- Ne mijenjati odobreni izgled ili postojeće funkcionalnosti bez izričitog zahtjeva.

## 3. Postojeća struktura i funkcionalnosti

Stanje prema posljednjem pripremljenom paketu, označenom **v7** (naziv paketa, ne nužno Git tag):

- `index.html`: početna stranica s fotografijom Rho Ophiuchi i gumbima **Istraži galeriju / Explore the Gallery** i **Pročitaj članke / Read Articles**.
- `style.css`: tamna tema, responzivni raspored i mobilne prilagodbe.
- `script.js`: filtriranje galerije, otvaranje detalja i HR/EN prebacivanje; odabir jezika sprema se u `localStorage`.
- `articles.html`: popis članaka s odjeljcima **Astronomski objekti / Celestial Objects** i **Naša iskustva / Our Experiences**.
- `articles/sh2-155.html`: dvojezični članak o maglici Špilja, s fotografijom koju je moguće povećati klikom.
- `images/`: web-verzije fotografija.
- Kontakt obrazac je **demonstracijski**: provjerava unos, ali **ne šalje poruke**.

**Kategorije galerije:**

1. Maglice / Nebulae
2. Galaksije / Galaxies
3. Skupovi / Clusters
4. Pejzaži / Landscape
5. Tragovi zvijezda / Startrails

## 4. Objavljeni objekti i materijali

### Rho Ophiuchi

- Stalna naslovna fotografija i stavka kategorije Maglice.
- Teleskop: William Optics RedCat 51
- Kamera: ZWO ASI2600 MC Duo
- Montaža: SkyWatcher NEQ6 Pro
- Ekspozicije: 146 × 180 s
- Integracija: 7 h 18 min (7,3 sata)
- Web-datoteka u projektu: `images/rho-ophiuchi.jpg`

### Sh2-155, maglica Špilja / Cave Nebula

- Fotografija u kategoriji Maglice; članak na hrvatskom i engleskom.
- Optika: SkyWatcher ED80 ED APO s 0,80× reduktorom
- Kamera: ZWO ASI 1600MM-Pro
- Montaža: Skywatcher NEQ6 Pro
- Vođenje: 9×50 Skywatcher finder-guider; QHYCCD QHY5L-IIc
- Softver: SGPro, PixInsight 1.8 Ripley, Adobe Photoshop CC2017
- Datumi snimanja: 19., 20., 22., 23. i 25. srpnja, 22. kolovoza i 19. rujna 2020.
- Ekspozicije: Blue 119 × 120 s; Green 60 × 120 s na −20 °C i 30 × 120 s na −21 °C; Hα 7 nm 83 × 180 s; Red 120 × 120 s; Luminance 206 × 120 s. Izvorni podaci sadrže i gain, temperaturu i binning za svaku seriju.
- Navedena integracija: 22 sata.
- Web-datoteka: `images/sh2-155.jpg`
- Članak: `articles/sh2-155.html`
- Izvorni hrvatski članak dostavljen je kao Word dokument `sh2155.docx`; **originalni Word dokument čuvati zasebno**, jer ne mora biti u GitHub repozitoriju.
- Fotografija se može naknadno zamijeniti verzijom s potpisom.

## 5. Planirane nadogradnje (još nisu implementirane)

### Galerija

- Zasebna stranica `gallery.html` sa svim fotografijama, manjim thumbnailovima i filtriranjem.
- Na početnoj stranici prikazivati **šest nasumično odabranih fotografija** pri svakom novom otvaranju stranice, po mogućnosti iz različitih kategorija.
- Ne rotirati fotografije automatski dok ih posjetitelj gleda.
- Rho Ophiuchi ostaje stalna naslovna fotografija.
- Gumb **Otvori cijelu galeriju / View Full Gallery** vodi na zasebnu galeriju.
- Odvojene optimizirane verzije za thumbnail i veliki prikaz; originale ne objavljivati na GitHubu.

### Članci

- Postupno dodavati postojeće autorske članke o fotografiranim objektima.
- Sačuvati hrvatski izvornik i pripremiti kvalitetan engleski prijevod koji poštuje autorski stil.
- Fotografije i članke međusobno povezati u oba smjera.
- Kasnije dodati članke o iskustvima, opremi, snimanju i obradi.

### Autorska prava

- Dvojezična copyright obavijest u podnožju svih stranica i posebna stranica o dopuštenjima za korištenje fotografija.
- Razmotriti blokiranje desnog klika **samo na fotografijama** kao odvraćanje, ne kao stvarnu tehničku zaštitu.
- Čuvati originalne fotografije izvan javnog repozitorija. Web-kopije mogu imati diskretan potpis.
- Pravni tekst prije konačne objave provjeriti prema primjenjivim propisima.

### Ostalo

- Stvarno slanje poruka putem kontakt obrasca, uz zaštitu od neželjene pošte i odgovarajuće informacije o privatnosti.
- Vlastita domena povezana s GitHub Pagesom.
- Moguća buduća prodaja fotografskih printeva, uz zasebno rješenje za narudžbe i plaćanje; GitHub Pages nije sustav za obradu plaćanja.

## 6. Način suradnje i verzioniranje

1. Miro šalje fotografije, tehničke podatke i, ako postoji, Word članak **jedan objekt po jedan**.
2. Svaki objekt zasebno se priprema i pregledava; ne mijenjati fotografsku obradu ili boje bez zahtjeva.
3. Nakon približno **3–5 objekata** pripremiti jednu skupnu nadogradnju i ZIP za GitHub.
4. Svaka nadogradnja dobiva novi broj verzije i kratak popis promjena (`CHANGELOG.md` može se dodati naknadno).
5. Prije objave sačuvati prethodni ZIP; preporučeno je označiti objavljene verzije Git tagovima, ali **ne pretpostavljati da su tagovi već izrađeni**.
6. Provjeriti desktop i mobilni prikaz, poveznice, fotografije, galeriju, članke i HR/EN prije objave.
7. Na GitHub učitavati **raspakirane** datoteke uz očuvanje putanja, a ne ZIP kao zamjenu za stranicu.
8. Miro je početnik u programiranju i želi razumljiva objašnjenja uz praktične korake, bez pretpostavljanja prethodnog znanja.

## 7. Upute budućem AI asistentu

- Najprije prouči ovaj dokument i **stvarni sadržaj repozitorija**; repozitorij je mjerodavan za trenutačno implementirano stanje.
- Razlikuj **postojeće**, **planirano** i **predloženo**. Ne predstavljaj planirane funkcije kao gotove.
- Sačuvaj postojeći dizajn i odobrene funkcije. Radi minimalne, ciljane izmjene.
- Sačuvaj autorske tekstove na hrvatskom; engleski prijevod neka bude zaseban i pregledan.
- Ne izmišljaj tehničke podatke snimanja ili astronomskih objekata.
- Ne objavljuj originalne datoteke pune rezolucije, osobne podatke, tajne ili API ključeve.
- Nakon promjena navedi točno koje datoteke treba zamijeniti na GitHubu i pripremi ZIP kada je moguće.
- Ako postoji neslaganje između ovog dokumenta i aktualnih datoteka, objasni razliku prije izmjene.

## 8. Sigurnosne kopije i kontinuitet

- Redovito preuzimati **Code → Download ZIP** s GitHuba i spremati ga na privatno računalo ili osobnu pohranu.
- Zasebno čuvati originalne fotografije, Word članke, izvore potpisa, podatke o snimanju i prethodne ZIP verzije.
- Ovaj `PROJECT.md` držati u korijenu repozitorija i ažurirati nakon većih dogovora.
- Ako se promijeni Copilot ili AI račun, novom asistentu predati ZIP repozitorija i ovaj dokument te zatražiti analizu prije daljnjeg razvoja.

---

**Status:** Projekt je u aktivnom razvoju. Ovaj dokument opisuje dogovoreno stanje i plan, a ne jamči da su sve planirane funkcionalnosti implementirane.
