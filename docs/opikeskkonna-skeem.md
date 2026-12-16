# Õpetajate Sild – õpikeskkonna skeem

## 1. Õpikeskkonna tehniline ülesehitus

```mermaid
flowchart TD
    A["Arina – alustav lasteaiaõpetaja"] --> C
    B["Katrin – mentor"] --> C

    C["Õpetajate Sild – kasutajaliides"]

    C --> D["Õpimoodulid"]
    C --> E["Enesekontrollitestid"]
    C --> F["Õppetegevuse kava"]
    C --> G["Mentori tagasiside"]
    C --> H["Refleksioon"]
    C --> I["Kogemuste jagamine"]
    C --> J["Saavutusmärgid"]

    C --- K["HTML – veebilehe struktuur"]
    C --- L["CSS – kujundus"]
    C --- M["JavaScript – funktsionaalsus"]

    M <--> N["localStorage – andmete salvestamine"]

    O["GitHub – versioonihaldus"] --> P["GitHub Pages"]
    P --> C

    classDef user fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef platform fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef function fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef technology fill:#FEF3C7,stroke:#D97706,color:#78350F

    class A,B user
    class C platform
    class D,E,F,G,H,I,J function
    class K,L,M,N,O,P technology
```

Õpetajate Sild ühendab alustava lasteaiaõpetaja ja mentori tegevused ühes digitaalses õpikeskkonna prototüübis.

Õpikeskkonna kasutajaliides võimaldab läbida õpimooduleid, sooritada teste, koostada õppetegevuste kavasid, anda ja saada tagasisidet, reflekteerida ning koguda virtuaalseid saavutusmärke.

## 2. Õpikeskkonna kavandamise ja arendamise protsess

```mermaid
flowchart TD
    A["Kasutajate vajaduste analüüs"]
    A --> B["Persoonad ja kasutusstsenaariumid"]
    B --> C["Figma – kasutajaliidese kavandamine"]
    C --> D["HTML – veebilehe struktuur"]
    C --> E["CSS – visuaalne kujundus"]
    C --> F["JavaScript – interaktiivsus ja tööloogika"]

    D --> G["GitHub – projektifailid ja versioonihaldus"]
    E --> G
    F --> G

    G --> H["GitHub Pages – prototüübi avaldamine"]
    H --> I["Õpetajate Sild – toimiv prototüüp"]
    I --> J["Kasutajakatse"]
    J --> K["Tagasiside ja analüüs"]
    K --> L["Prototüübi täiendamine"]
    L --> G

    M["GitHub Issues – tööülesanded"] --> N["GitHub Projects – Kanban-tahvel"]
    N -.-> G

    classDef planning fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef development fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef publishing fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef testing fill:#FEF3C7,stroke:#D97706,color:#78350F

    class A,B,C planning
    class D,E,F,G,M,N development
    class H,I publishing
    class J,K,L testing
```

Arendusprotsess algab kasutajate vajaduste analüüsist ja kasutajaliidese kavandamisest.

Figma toetab visuaalse lahenduse kavandamist. HTML-i, CSS-i ja JavaScripti abil luuakse interaktiivne veebipõhine prototüüp.

GitHub võimaldab hallata projektifaile, dokumentatsiooni ja muudatuste ajalugu. GitHub Issues ja Projects toetavad meeskonnatöö korraldamist.

Kasutajakatse ja tagasiside põhjal kavandatakse prototüübi edasised täiendused.

## 3. Õpetaja ja mentori kasutajateekonna skeem

```mermaid
flowchart TD
    A["Arina avab õpikeskkonna"]
    A --> B["Koostab õppetegevuse kava"]
    B --> C["Saadab kava mentorile"]
    C --> D["Katrin tutvub tegevuskavaga"]
    D --> E["Katrin annab tagasisidet"]
    E --> F["Arina tutvub tagasisidega"]
    F --> G{"Kas tegevuskava vajab täiendamist?"}

    G -->|Jah| H["Arina täiendab tegevuskava"]
    H --> C

    G -->|Ei| I["Arina reflekteerib oma õppimist"]
    I --> J["Professionaalne areng"]

    classDef teacher fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef mentor fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D

    class A,B,C,F,H teacher
    class D,E mentor
    class G decision
    class I,J result
```

Kasutajateekonna skeem kirjeldab alustava lasteaiaõpetaja ja mentori koostöö loogilist järjestust.

Mentori tagasiside võimaldab õpetajal oma tegevuskava täiendada. Vajaduse korral korratakse tagasisidestamise protsessi.

Skeem visualiseerib algoritmilist mõtlemist, tegevuste järjestust, tingimuslikku otsustamist ja korduvat tagasisideprotsessi.

## 4. Kasutatud vahendid ja tehnoloogiad

| Vahend või tehnoloogia | Kasutus projektis |
|---|---|
| Figma | Kasutajaliidese kavandamine ja visuaalse prototüübi loomine |
| HTML | Veebilehe struktuuri ja sisu loomine |
| CSS | Kasutajaliidese visuaalne kujundamine |
| JavaScript | Interaktiivsus, rakenduse tööloogika ja kasutajate tegevused |
| localStorage | Andmete lokaalne salvestamine veebibrauseris |
| GitHub | Projektifailide haldamine, dokumenteerimine ja versioonihaldus |
| GitHub Pages | Veebipõhise prototüübi avaldamine |
| GitHub Issues | Tööülesannete kirjeldamine ja vastutajate määramine |
| GitHub Projects | Projektitöö planeerimine ja Kanban-tahvli kasutamine |
| Markdown | Projekti dokumentatsiooni koostamine |
| Mermaid | Tehniliste skeemide ja kasutajateekonna visualiseerimine |

## 5. Seos informaatika didaktikaga

Õpikeskkonna kavandamine ja arendamine võimaldab rakendada järgmisi informaatikaga seotud teadmisi ja oskusi:

- algoritmiline ja arvutuslik mõtlemine;
- probleemide lahendamine;
- ülesannete dekomponeerimine;
- digitaalse süsteemi modelleerimine;
- kasutajakeskne disain;
- veebitehnoloogiate rakendamine;
- programmeerimisloogika mõistmine;
- andmete salvestamise põhimõtete mõistmine;
- tarkvara testimine ja täiendamine;
- versioonihaldus;
- digitaalne koostöö ja projektijuhtimine;
- andmekaitse ja digiturvalisus.

Projekti kaudu seostatakse informaatikaalased teadmised praktilise ja pedagoogiliselt põhjendatud digitaalse lahenduse loomisega.

## 6. Prototüübi tehnilised piirangud

- Rollivahetus Arina ja Katrini vahel toimub samas veebibrauseris.
- Andmed salvestatakse brauseri localStorage'i.
- Prototüüp ei sisalda serveripoolset andmebaasi.
- Prototüübis puudub tegelik kasutajate autentimine.
- Reaalajas mitme kasutaja koostöö ei ole realiseeritud.
- Prototüübis kasutatakse ainult näidisandmeid.
- Tegelike laste ja õpetajate isikuandmete sisestamine ei ole lubatud.

## 7. Edasised arendusvõimalused

- Kasutajate autentimise ja individuaalsete kontode loomine.
- Serveripoolse andmebaasi kasutuselevõtt.
- Õpetaja ja mentori vahelise tegeliku veebipõhise koostöö võimaldamine.
- Kasutajaliidese täiendamine kasutajakatsete põhjal.
- Ligipääsetavuse parandamine.
- Andmekaitse ja digiturvalisuse lahenduste täiendamine.

## 8. Kokkuvõte

Õpetajate Sild ühendab pedagoogilised eesmärgid, kasutajakeskse disaini, veebitehnoloogiad ja digitaalse projektijuhtimise.

Õpikeskkonna skeemid aitavad mõista süsteemi tehnilist ülesehitust, kasutatud vahendite omavahelisi seoseid, arendusprotsessi ning kasutajate tegevuste algoritmilist järjestust.
