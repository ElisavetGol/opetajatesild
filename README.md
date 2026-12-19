# Õpetajate Sild

## Projekti kirjeldus

Õpetajate Sild on interaktiivne digitaalne õpikeskkonna prototüüp, mis on mõeldud alustavatele lasteaiaõpetajatele ja nende mentoritele. Õpikeskkond toetab õpetaja professionaalset arengut, õppetegevuste kavandamist, koostööd mentoriga ja eneserefleksiooni.

## Probleem

Alustavad lasteaiaõpetajad vajavad igapäevatöös tuge, praktilisi soovitusi ja tagasisidet. Õppetegevuste kavandamisel võib neil tekkida ebakindlus ning vajadus kogenud õpetaja juhendamise järele.

## Projekti eesmärk

Projekti eesmärk on luua kasutajasõbralik digitaalne õpikeskkond, mis toetab alustava lasteaiaõpetaja professionaalset arengut ning soodustab õpetaja ja mentori vahelist koostööd.

## Sihtrühm

- Alustavad lasteaiaõpetajad.
- Mentorid ja kogenud lasteaiaõpetajad.

## Õpikeskkonna funktsionaalsus

- Õpimoodulite läbimine.
- Enesekontrollitestide sooritamine.
- Õppetegevuse kava koostamine.
- Õppetegevuse kava saatmine mentorile.
- Mentori tagasiside saamine.
- Tegevuskava täiendamine tagasiside põhjal.
- Eneserefleksioon.
- Kogemuste jagamine.
- Virtuaalsete saavutusmärkide kogumine.

## Persoonad

### Arina – alustav lasteaiaõpetaja

Vajab praktilist tuge, õppematerjale ja mentori tagasisidet õppetegevuste kavandamisel.

### Katrin – mentor

Toetab alustavat õpetajat, jagab oma kogemusi, annab tagasisidet ning esitab suunavaid küsimusi.

Täpsem kirjeldus: [Persoonad](docs/persoonad.md).

## Kasutusstsenaarium

Arina koostab sügisteemalise õppetegevuse kava 4–5-aastastele lastele ja saadab selle mentor Katrinile. Katrin tutvub kavaga ning annab tagasisidet. Arina täiendab oma tegevuskava saadud soovituste põhjal ja saadab selle uuesti mentorile.

Täpsem kirjeldus: [Kasutusstsenaariumid](docs/stsenaariumid.md).

## Saavutusmärgid

Õpikeskkonnas kasutatakse mängustamise elemente õppimise ja professionaalse arengu toetamiseks.

Menüüs „Minu märgid” saavad Arina ja Katrin teenida virtuaalseid saavutusmärke.

- Arina saab märke õpimoodulite testide, mentori poole pöördumise, paranduste, refleksiooni ja kogemuste jagamise eest.
- Katrin saab märke tagasisidevoorude, suunavate küsimuste ja kogemuste jagamise eest.
- Uus tagasisidevoor arvestatakse juhul, kui Arina saadab muudetud tegevuskava mentorile uuesti.

## Projekti oodatav tulemus

Toimiv interaktiivne õpikeskkonna prototüüp, mis demonstreerib alustava lasteaiaõpetaja ja mentori koostööd ning toetab õpetaja professionaalset arengut.

## Projektimeeskond

- Jelizaveta Golubeva
- Kristina Lotogoltseva
- Roman Kin

Meeskonnaliikmete tööülesanded ja vastutusalad dokumenteeritakse GitHub Issues ja GitHub Projects keskkonnas.

## Projekti etapid

1. Probleemi ja sihtrühma määratlemine.
2. Persoonade koostamine.
3. Kasutusstsenaariumide koostamine.
4. Õpikeskkonna kavandamine.
5. Prototüübi loomine ja avaldamine.
6. Kasutajakatse läbiviimine.
7. Prototüübi täiendamine tagasiside põhjal.
8. Dokumenteerimine ja refleksioon.
9. Projekti esitlemine.

Täpsem tööplaan: [Projekti ajakava](docs/ajakava.md).

## Seos informaatika didaktikaga

Projekt ühendab pedagoogilised eesmärgid informaatikaalaste teadmiste ja oskustega.

Projekti käigus rakendatakse järgmisi põhimõtteid:

- Algoritmiline mõtlemine ja kasutajate tegevuste loogilise järjestuse kavandamine.
- Probleemide analüüsimine ja lahenduste väljatöötamine.
- Digitaalse õpikeskkonna modelleerimine.
- Kasutajaliidese ja kasutajakogemuse kavandamine.
- Veebitehnoloogiate kasutamine.
- Andmete salvestamise põhimõtete mõistmine.
- Tarkvara funktsionaalsuse ja kasutatavuse testimine.
- Digiturvalisuse ja andmekaitse põhimõtete arvestamine.
- Versioonihaldus ja digitaalne koostöö.
- Prototüübi iteratiivne arendamine kasutajate tagasiside põhjal.

## Tehniline ülesehitus

| Vahend või tehnoloogia | Kasutus projektis |
|---|---|
| Figma | Õpikeskkonna ja kasutajaliidese kavandamine |
| HTML | Veebilehe struktuuri loomine |
| CSS | Veebilehe kujundamine |
| JavaScript | Interaktiivsuse ja funktsionaalsuse loomine |
| localStorage | Andmete lokaalne salvestamine veebibrauseris |
| GitHub | Versioonihaldus, failide haldamine ja dokumenteerimine |
| GitHub Pages | Prototüübi avaldamine |
| GitHub Issues | Tööülesannete kirjeldamine ja haldamine |
| GitHub Projects | Projektitöö kavandamine ja Kanban-tahvel |
| Markdown | Projekti dokumentatsiooni koostamine |
| Mermaid | Õpikeskkonna struktuuri ja kasutajate tegevuste visualiseerimine |

### Prototüübi põhifailid

- `index.html` – veebilehe põhistruktuur.
- `style.css` – kujundus ja kasutajaliides.
- `script.js` – õpimoodulid, testid, tegevuskava, tagasiside, refleksioon ja saavutusmärgid.
- `README.md` – projekti üldkirjeldus ja dokumentatsiooni lingid.
- `docs/` – projekti dokumentatsioon.

Täpsem tehniline kirjeldus: [Õpikeskkonna skeem](docs/opikeskkonna-skeem.md).

## Prototüübi testimine ja arendamine

Prototüübi testimise eesmärk on hinnata õpikeskkonna funktsionaalsust, kasutatavust ja kasutajaliidese arusaadavust.

Testimise käigus kontrollitakse:

- Veebilehe navigatsiooni.
- Õpimoodulite ja testide toimimist.
- Õppetegevuse kava koostamist.
- Tegevuskava saatmist mentorile.
- Mentori tagasiside andmist ja kuvamist.
- Kasutajarollide vahetamist.
- Andmete salvestamist veebibrauseris.
- Saavutusmärkide toimimist.

Kasutajakatse käigus kogutakse tagasisidet ning selle põhjal kavandatakse prototüübi täiendused. Tehtud muudatused dokumenteeritakse GitHubis.

Testimise plaan ja tulemused: [Testimise dokumentatsioon](docs/testimine.md).

## Prototüübi piirangud

- Rollivahetus Arina ja Katrini vahel toimub samas veebibrauseris.
- Andmed salvestatakse brauseri localStorage’i, mitte serverisse.
- Prototüüp ei sisalda autentimist, andmebaasi ega reaalajas mitme kasutaja koostööd.
- Videote ja teadusartiklite juures kasutatakse näidiskohti.
- Saavutusmärgid on prototüübi näidislahendus.
- Prototüübis ei kasutata laste ega õpetajate tegelikke isikuandmeid.

## Projekti dokumentatsioon ja lingid

### Prototüüp ja projektihaldus

- [Õpetajate Sild – õpikeskkonna prototüüp](https://elisavetgol.github.io/opetajatesild/)
- Figma prototüüp – link lisamisel.
- [GitHubi repositoorium](https://github.com/ElisavetGol/opetajatesild)
- [GitHub Issues](https://github.com/ElisavetGol/opetajatesild/issues)
- Kanban-tahvel – link lisamisel.

### Projekti dokumentatsioon

| Dokument | Sisu |
|---|---|
| [Projekti kirjeldus](docs/projekti-kirjeldus.md) | Projekti taust, probleem, eesmärgid ja sihtrühm |
| [Persoonad](docs/persoonad.md) | Kasutajate kirjeldused ja vajadused |
| [Kasutusstsenaariumid](docs/stsenaariumid.md) | Kasutajate tegevused õpikeskkonnas |
| [Projekti ajakava](docs/ajakava.md) | Projekti etapid ja tööplaan |
| [Õpikeskkonna skeem](docs/opikeskkonna-skeem.md) | Õpikeskkonna struktuur ja tehnoloogilised seosed |
| [Testimise dokumentatsioon](docs/testimine.md) | Testimise plaan ja tulemused |

### Projekti tulemused

- Kasutajakatse tulemused – lisatakse pärast testimist.
- Prototüübi täiendused – dokumenteeritakse pärast testimist.
- Õpitulemuste maatriks – koostamisel.
- Projekti retrospektiiv – lisatakse projekti lõpus.

## Kokkuvõte

Õpetajate Sild ühendab pedagoogilise lähenemise ja digitaalsed tehnoloogiad, et toetada alustavate lasteaiaõpetajate professionaalset arengut. Projekt võimaldab rakendada õpikeskkonna kavandamise, veebiarenduse, algoritmilise mõtlemise, testimise ja digitaalse koostöö põhimõtteid praktilise prototüübi loomisel.
