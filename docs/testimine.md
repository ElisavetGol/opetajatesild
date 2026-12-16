# Õpetajate Sild – prototüübi testimine

## 1. Testimise eesmärk

Testimise eesmärk on hinnata Õpetajate Silla prototüübi funktsionaalsust, kasutatavust, kasutajaliidese arusaadavust ning andmete salvestamise korrektsust.

Testimise käigus selgitatakse välja võimalikud probleemid ja kavandatakse nende põhjal prototüübi täiendused.

## 2. Testimise meetodid

- Funktsionaalsuse testimine.
- Kasutajaliidese ja navigatsiooni testimine.
- Kasutajakatse teise rühma esindajaga.
- Andmete salvestamise kontrollimine.
- Kordustestimine pärast muudatuste tegemist.

## 3. Testimiskeskkond

- Prototüüp: Õpetajate Sild.
- Platvorm: GitHub Pages.
- Tehnoloogiad: HTML, CSS ja JavaScript.
- Andmete salvestamine: localStorage.
- Veebibrauser: täpsustamisel.
- Kasutatav seade: täpsustamisel.
- Testimise kuupäev: täpsustamisel.

## 4. Funktsionaalsuse testimise plaan

| ID | Testitav funktsioon | Oodatav tulemus | Tegelik tulemus | Staatus |
|---|---|---|---|---|
| T01 | Veebilehe avamine | Õpikeskkond avaneb korrektselt | Täitmisel | Testimata |
| T02 | Menüüs navigeerimine | Kõik vajalikud vaated avanevad | Täitmisel | Testimata |
| T03 | Kasutajarolli vahetamine | Arina ja Katrini vaated vahetuvad | Täitmisel | Testimata |
| T04 | Õpimooduli avamine | Õppesisu kuvatakse korrektselt | Täitmisel | Testimata |
| T05 | Enesekontrollitesti sooritamine | Testi tulemus kuvatakse | Täitmisel | Testimata |
| T06 | Tegevuskava koostamine | Sisestatud andmed salvestatakse | Täitmisel | Testimata |
| T07 | Tegevuskava mentorile saatmine | Kava kuvatakse mentori vaates | Täitmisel | Testimata |
| T08 | Mentori tagasiside | Tagasiside salvestatakse | Täitmisel | Testimata |
| T09 | Tagasiside vaatamine | Arina näeb mentori kommentaari | Täitmisel | Testimata |
| T10 | Tegevuskava täiendamine | Muudetud kava saab uuesti saata | Täitmisel | Testimata |
| T11 | Refleksiooni salvestamine | Refleksioon salvestatakse | Täitmisel | Testimata |
| T12 | Saavutusmärkide süsteem | Tingimuste täitmisel kuvatakse märk | Täitmisel | Testimata |
| T13 | Veebilehe värskendamine | Salvestatud andmed säilivad | Täitmisel | Testimata |
| T14 | Kasutajaliidese kohanduvus | Leht on eri ekraanisuurustel kasutatav | Täitmisel | Testimata |

## 5. Kasutajakatse stsenaarium

### Testülesanne

Kasutaja peab läbima alustava lasteaiaõpetaja ja mentori koostöö stsenaariumi.

1. Avada õpikeskkond.
2. Valida Arina kasutajaroll.
3. Koostada sügisteemaline õppetegevuse kava 4–5-aastastele lastele.
4. Saata tegevuskava mentorile.
5. Vahetada kasutajaroll Katrini vastu.
6. Avada saadetud tegevuskava.
7. Lisada mentori tagasiside.
8. Vahetada kasutajaroll tagasi Arina vastu.
9. Leida mentori tagasiside.
10. Täiendada tegevuskava.
11. Saata muudetud tegevuskava uuesti mentorile.

### Kasutajakatse edukuse kriteeriumid

- Kasutaja saab ülesandest aru.
- Kasutaja leiab vajalikud funktsioonid.
- Kasutaja suudab vahetada kasutajarolle.
- Kasutaja leiab mentori tagasiside.
- Kasutaja suudab tegevuskava täiendada.
- Peamine kasutusstsenaarium on läbitav.

## 6. Kasutajale esitatavad küsimused

1. Kas õpikeskkonnas oli lihtne navigeerida?
2. Kas kasutajarollide vahetamine oli arusaadav?
3. Kas õppetegevuse kava koostamine oli mugav?
4. Kas mentori tagasiside leidmine oli lihtne?
5. Millised tegevused tekitasid raskusi?
6. Mida võiks kasutajaliideses muuta või täiendada?
7. Milliseid funktsioone oleks veel vaja?

## 7. Kasutajakatse tulemused

Kasutajakatse viiakse läbi teise rühma esindajaga.

| Näitaja | Tulemus |
|---|---|
| Testimise kuupäev | Täitmisel |
| Testija anonüümne tähis | Täitmisel |
| Ülesande täitmise aeg | Täitmisel |
| Iseseisvalt läbitud tegevused | Täitmisel |
| Vajalikud abistavad juhised | Täitmisel |
| Tuvastatud probleemid | Täitmisel |
| Kasutaja soovitused | Täitmisel |

## 8. Tuvastatud probleemid ja arendusotsused

| Probleem või tähelepanek | Kavandatud lahendus | Vastutaja | Staatus |
|---|---|---|---|
| Täidetakse pärast testimist | Täitmisel | Täpsustamisel | Planeeritud |

## 9. Prototüübi täiendamine

Kasutajakatse tulemuste põhjal tehakse vähemalt üks põhjendatud muudatus prototüübis.

Dokumenteeritakse:

- kasutaja tähelepanek;
- tuvastatud probleem;
- valitud lahendus ja selle põhjendus;
- muudetud fail või funktsioon;
- GitHubi muudatuse link;
- kordustestimise tulemus.

## 10. Andmekaitse ja digiturvalisus

Testimise ajal kasutatakse ainult näidisandmeid.

Prototüübi andmed salvestatakse veebibrauseri localStorage'i. Tegelike laste ja õpetajate isikuandmeid ei sisestata.

Testimise tulemused dokumenteeritakse anonüümselt.

## 11. Seos informaatika didaktikaga

Testimise käigus rakendatakse järgmisi informaatikaalaseid oskusi:

- testimisjuhtumite koostamine;
- tarkvara funktsionaalsuse kontrollimine;
- vigade tuvastamine ja analüüsimine;
- kasutajaliidese hindamine;
- algoritmiliste tegevuste kontrollimine;
- andmete salvestamise analüüs;
- probleemilahendus;
- iteratiivne tarkvaraarendus;
- versioonihaldus ja dokumenteerimine.

## 12. Kokkuvõte

Testimise lõppkokkuvõte koostatakse pärast funktsionaalsuse testimist, kasutajakatse läbiviimist, prototüübi täiendamist ja kordustestimist.
