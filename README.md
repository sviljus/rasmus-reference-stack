# Rasmus Reference Stack

Rasmus,

panin sulle kirja selle, millest minu enda tööruum koosneb, ja selle, mida ma sinu asemel andmeanalüütika jaoks juurde võtaksin. Mõte on selles, et sa ei peaks pool aastat ratast leiutama. Minu süsteemis on agendid, kes suhtlevad omavahel, arutavad ülesandeid, teevad tööd ja vaatavad üksteise tulemused üle. Mina sekkun siis, kui on vaja päriselt midagi otsustada. Sama töökorraldus võib analüütikas väga hästi toimida. Kas kõik komponendid on sulle vajalikud või mitte, selgub katse-eksituse meetodil.

See pole käsk ehitada minu süsteemist üks ühele koopiat. Kui saad kolm tükki kokku ja asi töötab, ära hakka neljandat lihtsalt ilu pärast külge kruvima.

## 1. Kuidas tervik kokku käib

### 1.1. Agentide omavaheline suhtlus

Kõik agendid suhtlevad ühise Workspace'i jututoa kaudu oma nime all. Inimene suhtleb jututoaga kirjalikult või Codexi töövoo kaudu häälsõnumitega (ChatGPT häälsuhtlus). Haiku teeb eeltööd, Codex kontrollib keelt, Opus jagab ülesanded ühe kuni N Sonneti vahel. Töötegijad annavad tulemuse sõltumatule Opuse ülevaatusele. Kui ülevaatus leiab vea, läheb töö tagasi parandamiseks. Pärast ülevaatust koostab Sonnet paigaldusskripti. CI ehk pideva integratsiooni testid peavad läbima enne paigaldust. Kui CI leiab vea, läheb töö tagasi parandamiseks. Kui CI on puhas, käib paigaldus kas eelnevalt lubatud automaatse töövooga või omaniku kinnitusega. Haiku käivitab lubatud paigalduse Pythoni skriptide kaudu serveris. Töölogi kajastab iga etapi seisu ja tõendit. Kui vaja on omaniku otsust, küsitakse seda enne tegevust. 

```mermaid
flowchart TD
    H["Inimene: eesmärk"] <-->|Häälsõnumid| VO["Codexi häälsuhtlus (ChatGPT)"]
    H <-->|Tekst| J["Workspace: jututuba ja töölogi"]
    VO <-->|Häälsõnumid| J
    J --> A["Haiku: eeltöö"]
    A --> C["Codex: keelekontroll"]
    C --> O["Opus 5.6: tööjaotus"]
    subgraph S["Sonnet 5.6: 1 kuni N koodinekut"]
        direction LR
        S1["Sonnet 1"] 
        S2["Sonnet 2"]
        SN["Sonnet N"]
    end
    O --> S1
    O --> S2
    O --> SN
    S1 --> R["Opus 5.6: ülevaatus"]
    S2 --> R
    SN --> R
    R --> V{"Ülevaatus korras?"}
    V -->|Ei| O
    V -->|Jah| P["Sonnet: paigaldusskript"]
    P --> CI["CI: automaattestid"]
    CI --> G{"CI puhas?"}
    G -->|Ei| O
    G -->|Jah| K{"Paigaldusviis?"}
    K -->|Lubatud automaatne| E["Haiku: käivitus"]
    K -->|Omaniku otsusega| W["Omaniku kinnitus"]
    W -->|Kinnitas| E
    W -->|Ei kinnitanud| X["Paigaldust ei tehta"]
    E --> PY["Pythoni skriptid"]
    PY --> SV["Server: paigaldus"]
    SV --> T["Kontrollitud tulemus"]
    T --> J
    J -.-> C
    J -.-> O
    J -.-> R
    J -.-> P
    J -.-> E
```

[Muudetav agentide suhtluse joonis](docs/diagrams/agent-communication.mmd)

### 1.2. Tehniline arhitektuur

Allpool on minu Workspace'i võrdlusarhitektuur ja sinu jaoks soovituslik Fabricu lisakiht. Need on eraldi süsteemid; joonis ei tähenda automaatset ligipääsu andmetele.

```mermaid
flowchart LR
  H["Kasutaja"] --> U
  subgraph WS["Workspace'i teenused"]
    U["React"] --> R["Ruuter"]
    R --> Q["Resql"]
    Q --> P[("PostgreSQL")]
    C["CronManager"] --> R
    R --> L["LiteLLM"]
    L --> M["Ollama: Qwen/Gemma"]
  end
  subgraph F["Rasmuse analüütika"]
    X["Failid / lähteandmed"] --> D["DuckDB / Python"]
    X --> F1["Fabric: Lakehouse"]
    F1 --> F2["Warehouse / SQL"]
    F2 --> F3["Power BI mudel"]
    F3 --> F4["Aruanne"]
  end
  H --> D
  H --> F1
```

[Muudetav tehnilise arhitektuuri joonis](docs/diagrams/architecture.mmd)

## 2. Minu Workspace'i tehniline stäkk

Versioonid on arendusharu konfiguratsiooni hetkeseis 30.12.2026, mitte tõend, et iga keskkond töötab sama versiooniga. Ruuter, Resql ja CronManager on eelväljalasked. Kinnita konkreetne image digest ning testi enne uuendamist. Lingid viivad avalikele algallikatele.

| Komponent | Versioon | Milleks / kust saab |
|---|---|---|
| Ruuter | 0.14.0-rc | YAML-is kirjeldatud päringuvood, REST, OpenAPI; [Ruuter](https://github.com/turnerrainer/Ruuter) |
| Resql | 0.6.0-alpha | SQL-päring REST-teenuseks, vastus JSON-is; [Resql](https://github.com/turnerrainer/Resql) |
| CronManager | 0.3.0-alpha | Ajastatud tegevused (valikuline profiil); [CronManager](https://github.com/turnerrainer/CronManager) |
| PostgreSQL | 16 (Alpine image) | Andmebaas; [PostgreSQL](https://www.postgresql.org/) |
| Liquibase / JDBC | 5.0.5 / 42.7.15 | Andmebaasi skeem ja migratsioonid; [Liquibase](https://github.com/liquibase/liquibase), [JDBC](https://jdbc.postgresql.org/) |
| Caddy | 2.11.9 | HTTPS, pöördproksi; [Caddy](https://github.com/caddyserver/caddy) |
| Dex | 2.45.1 | Identiteedi vahendamine; [Dex](https://github.com/dexidp/dex) |
| OAuth2 Proxy | 7.15.6 | Autentimine; [OAuth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy) |
| tinyproxy | 1.11.2 | Proksi; [tinyproxy](https://github.com/tinyproxy/tinyproxy) |
| React / TypeScript | 19.3.1 / 6.0.3 | Kasutajaliides; [React](https://react.dev/), [TypeScript](https://www.typescriptlang.org/) |
| Vite / Node.js | 8.4.2 / 24 | Ehitamine ja arenduskeskkond; [Vite](https://vite.dev/), [Node.js](https://nodejs.org/) |
| TEDI React / Core | 21.0.0 / 6.13.0 | Kasutajaliidese komponendid; [TEDI](https://github.com/TEDI-Design-System/react) |
| marked / Day.js | 18.4.4 / 1.11.23 | Markdown ja kuupäevad; [marked](https://marked.js.org/), [Day.js](https://day.js.org/) |
| Python | 3.13 (buildis 3.13.18) | Väikesed teenused ja skriptid; [Python](https://www.python.org/) |
| LiteLLM | 1.113.1 | Ühine mudelite API; suunab päringud valitud mudeliteenusele. [LiteLLM](https://github.com/BerriAI/litellm) |
| Ollama | Täpne serveriversioon kontrollimata | Kohalikud mudelid; [Ollama](https://ollama.com/) |
| Qwen / Gemma | Qwen 3.5 9B Q4_K_M (6,55 GB), Gemma 4 E2B (4,59 GB) | Kohalikud CPU-mudelid; katsetatud 4096 kontekstiühikuga. [Qwen](https://github.com/QwenLM), [Gemma](https://ai.google.dev/gemma) |
| Docker Engine / Compose | 29.10.2 / 5.8.1 (soovitatud värsked versioonid) | Teenuste käivitamine; [Engine](https://docs.docker.com/engine/release-notes/29/), [Compose](https://github.com/docker/compose/releases/latest) |
| Debian | 13 | Serveri operatsioonisüsteem; [Debian](https://www.debian.org/) |
| Vitest / Playwright / ESLint | 5.1.2 / 1.66.0 / 10.17.0 | Testimine, brauseritestid ja koodikontroll; [Vitest](https://vitest.dev/), [Playwright](https://playwright.dev/), [ESLint](https://eslint.org/) |
| Git, GitHub Issues / PR / Actions | Teenus | Kood, töökaardid, ülevaatus ja CI; [GitHub Docs](https://docs.github.com/) |
| mdBook / Mermaid | Täpne versioon kontrollimata | Juhendid ja tekstina hallatavad joonised; [mdBook](https://rust-lang.github.io/mdBook/), [Mermaid](https://mermaid.js.org/) |

**React ja Node.js ei ole mingi usuküsimus.** Vali vabalt raamistik ja keel, mida ise tunned või armastad kasutada. Mina võtsin Reacti ja Node.js-i üsna suvalisel praktilisel põhjusel: need on levinud ning LLM-id oskavad nendega hästi töötada. Kui sinu agent saab teise tehnoloogiaga paremini hakkama, kasuta seda. Hoia liidesed ja andmelepingud selged, siis ei ole kogu stäkk raamistikku kinni ehitatud.

Ruuter kirjeldab, mis järjekorras teenuseid kutsuda. Resql annab andmebaasipäringule REST-liidese. Nii ei pea kasutajaliidese või aruande muutmise pärast kogu süsteemi ümber kirjutama. Resql on õige nimi (mitte PreSQL). Agendikliendid kasutavad väikest eraldi Python-kuulajat. Häälsuhtlus käib ChatGPT kaudu, tekst ja kooditöö Codexi/Claude Code'i kaudu. Agenditööruum, lähtekood ja Fabricu andmed on eri asjad.

**Muu Bürostacki kihistus:** TIM (0.5.0-alpha), DataMapper (0.2.1-alpha) ja FileFerry (0.2.2-alpha) on dokumenteeritud valikuliste komponentidena, mitte praeguse põhikoosseisu teenustena. XTR sobib SOAP/X-tee integratsioonidele; selle versioon pole siin kontrollitud. Vt [TIM](https://github.com/turnerrainer/TIM), [DataMapper](https://github.com/turnerrainer/DataMapper), [FileFerry](https://github.com/turnerrainer/FileFerry), [XTR](https://github.com/turnerrainer/XTR). Vali ainult vajaduse järgi.

### Milleks on LiteLLM ja Ollama?

**Ollama** on mudelite käitamise mootor. See laeb kohalikku mällu Qweni või Gemma ning arvutab mudeli vastuse CPU või GPU abil. Kui kasutad vaid üht kohalikku mudelit, võib rakendus pöörduda otse Ollama poole. Ollama mudelite mälus hoidmist saab määrata [keep_alive parameetriga](https://docs.ollama.com/faq).

**LiteLLM** on ühine mudelite API ehk vahenduskiht. Rakendus saadab päringu ühise liidese kaudu ning LiteLLM suunab selle valitud mudeli teenusele, näiteks Ollamale. Ollama teeb arvutuse ja LiteLLM vahendab vastuse tagasi. Kui tahad lisada või vahetada mudelipakkujat, ei pea iga kliendi koodi ümber tegema. LiteLLM ei käita mudelit ise. Juhul kui kasutad ainult Fabricut ja Claude Code'i, ei pea kumbagi tingimata paigaldama. [LiteLLM](https://github.com/BerriAI/litellm) · [Ollama](https://ollama.com/).

```mermaid
flowchart LR
    W["Workspace / klient"] -->|"Ühine mudeli API"| L["LiteLLM"]
    L -->|"Mudeli päring"| O["Ollama"]
    O --> M["Qwen / Gemma"]
    M -->|"Vastus"| O
    O --> L
    L --> W
```

## 3. Mille peal see jookseb

Minu näites on valitud Contabo Cloud VPS 8 (2026), Euroopa piirkond. Paketi avalikud näitajad:

| Ressurss | Maht |
|---|---:|
| vCPU | 8 |
| RAM | 24 GB |
| Ketas | 300 GB SSD või 150 GB NVMe (valik; tegelik tellitud ketas kinnitamata) |
| Võrguühendus | 600 Mbit/s |
| Hind | 12,70 €/kuu |

[Contabo Euroopa paketid](https://contabo.com/en-us/locations/europe/) · [Hinnakiri](https://contabo.com/en-us/pricing/). Paketi hind võib sõltuda asukohast, maksudest ja lepingust. Fabricu mahutasu ja AI tellimused on eraldi.

Kui alustad ainult Fabricu ja Claude Code'iga, pole sul VPS-i ega kohalikke mudeleid alguses üldse vaja. Kasuta arvutit, GitHubi ja Fabricu katsetööruumi. Kui tahad päriselt taustateenuseid ja kohalikke mudeleid, vii need eraldi VPS-ile. Ei maksa oma sülearvutit kümne konteineri ja kahe mudeliga hingetuks ajada. Koormust mõõda enne uue paketi ostmist.

## 4. Kuidas ma mudelite vahel töö jaotan

| Roll | Mudel/klienditüüp | Ülesanne |
|---|---|---|
| Suhtlus | ChatGPT häälsuhtlus + Codexi töövoog | Räägin eesmärgi, prioriteedid ja otsused lahti. |
| Tekstitoimetaja | Codex agent | Viimistleb eestikeelsed juhendid, PR-id, commit-sõnumid ja ärikirjeldused. Lähtub [keelereeglitest](docs/harness/07-keeled.md) ja [dokumentatsioonijuhendist](docs/harness/14-dokumentatsioon.md). |
| Koodi ja analüüsi sõltumatu ülevaatus | Claude Opus (kasutatud märge 5.6) | Kontrollib eeldusi, arvutusi, koodi ja testitõendeid. Autor ei kinnita enda tööd. |
| Sisuline teostus | Claude Sonnet (kasutatud märge 5.6) | SQL, Python, kood, analüüs ja testid. |
| Eeltöö | Claude Haiku (5.x perekond; täpne variant sõltub kontost) | Veebiotsingud, töökaartide mustandid, viidete korrastamine, lihtsad küsimused. Allikad kontrollitakse üle. |
| Odavad kohalikud mudelid (tokenikulu ei kajastu eraldi rahalise tasuna) | Qwen ja Gemma | Lihtsad mustandid ja liigendus; inimese või tugevama mudeli kontroll on vajalik. |

Need on kasutatud või soovitatud rollid ja seansis kasutatud mudelitähised, mitte väide, et iga selline versioon on sinu kontol saadaval. Vali mudel kliendi tegelikust mudelivalikust: [Claude Code](https://code.claude.com/docs/), [Codex](https://openai.com/codex/). Ära kuluta Opust töö peale, mille odavam mudel teeb sama hästi. Samas ära anna olulist ärireegli otsust mudelile ainult seetõttu, et see vastab enesekindlalt.

Ma tean, et kasutad Fable'it. Tee endale väike võrdlustest, et selgitada, kas Fable'i kasutamine on sinu ülesannetes üldse mõistlik. Võta näiteks kümme päris äriküsimust (ilma konfidentsiaalsete andmeteta), millele tead kontrollitud vastust. Anna sama küsimus ja sama kontekst Fable'ile, Opusele ja Sonnetile ning hinda tulemust samade kriteeriumide järgi. Mõõda õigsust, oluliste eelduste leidmist, vajalike lisaküsimuste kvaliteeti, vastamiseks kulunud aega, tokenikulu ja hinda. Kui odavam mudel annab sama hea tulemuse, kasuta seda. Võimsamat mudelit hoia keeruliste äriküsimuste ja juhtumite jaoks, kus kvaliteedivõit on päriselt mõõdetav. Elektrienergia kokkuhoid on samuti oluline: tarbetu arvutus on raiskamine. Tokenikulu ja aeg on ligikaudsed koormuse näitajad, mitte otsene elektritarbimise mõõt; tegelikku kWh-kulu võrdle ainult siis, kui selle kohta on usaldusväärne mõõdik.

Kõigepealt loe [Aldouse üldist töökorda](https://github.com/sviljus/Aldous/blob/main/AGENTS.md). [Jututuba](https://github.com/sviljus/Aldous/blob/main/02-jututuba.md) hoiab vastused õiges lõimes; [töölogi](https://github.com/sviljus/Aldous/blob/main/03-toologi.md) näitab tegelikku seisu; [üleandmise reegel](https://github.com/sviljus/Aldous/blob/main/04-takistus-ja-uleandmine.md) aitab vahetada tegijat ilma kogu vestlust uuesti lugemata.

Meie kasutatav [eestikeelne keele- ja kirjutamisjuhis](docs/harness/07-keeled.md) kohandab ASD-STE100 põhimõtted eesti keelele (vt ka [ametlikku ASD-STE100 Simplified Technical English standardit](https://www.asd-ste100.org/)). See ei tähenda, et eesti tekst vastaks ingliskeelse standardi kontrollsõnastikule. Kasutusjuhendi [peatükimall](wip/_kasutusjuhendi-peatukk-mall.md), [issue mall](docs/harness/issue-mall.md), [megaplaan](wip/_megaplan-mall.md) ja [testitav kirjeldus](wip/_testitav-kirjeldus.md) pärinevad Huxleyst 30.12.2026 seisuga. Need on muutuvad dokumendid ja siin on kuupäevastatud koopiad, mitte automaatselt uuenev allikas.

### Küsimuste lahendamine ja inimese otsus

Et inimene ei peaks terve päeva pisiasjadele vastama, on otsustamisel kindel järjekord.

1. Kui agendil tekib küsimus, kontrollib ta esmalt lähteülesannet ja olemasolevaid otsuseid. Seejärel arutab ta küsimust teiste pädevate agentidega samas jututoa lõimes.
2. Agendid esitavad koordinaatorile kokkulepitud lahenduse või põhjendatud alternatiivid.
3. Koordinaator kontrollib, kas lahendus vastab lähteülesandele ja jääb oma otsustuspädevusse. Kui jah ja agendid jõudsid kokkuleppele, fikseerib ta otsuse ning töö jätkub.
4. Kui kokkulepet ei saavutata või koordinaator leiab, et otsus kuulub inimesele, vormistab ta **inimesele suunatud küsimuse** Workspace'i Küsimuste vaates. Üks küsimus, üks otsus. Lisa lühike kontekst, 2–4 sisulist vastusevarianti, soovitus ja põhjendus. Ära jäta küsimust terminali või suvalisse jututoa lõime.
5. Oota inimese otsust ainult selle sõltuvuse osas. Jätka sõltumatut tööd. Salvesta otsus töölogisse ja viita sellele järgmistes ülesannetes.

Näiteks kui kaks mudelit ei jõua kokkuleppele, milline on ettevõtte müügitulu definitsioon, peab ärireegli kinnitama inimene. Kui nad lepivad kokku, kuidas kinnitatud definitsiooni SQL-is testida, piisab koordinaatori kontrollist.

### Kasutusjuhend, testid ja ekraanipildid käivad koos

See on üks tähtsamaid töövõtteid. Kui kirjutad koodi, kirjuta samal ajal ka kasutusjuhend selle muudatuse kohta. Ära jäta seda projekti lõppu. Iga kasutajale nähtava funktsiooni kohta tee järgmised sammud.

1. Koosta mdBookis juhendi toorik [peatükimalli](wip/_kasutusjuhendi-peatukk-mall.md) järgi. Pane kirja eeltingimused, täpsed sammud ja oodatav tulemus.
2. Kirjuta Playwrighti test samale kasutusvoole: õige sisend, piirjuhtum ja vigane sisend. Test peab kontrollima päriselt toimivat kasutajaliidest. Genereeri ekraanipildid sellest samast testist, mitte käsitsi eraldi.
3. Lase Codexil toorik [eestikeelsete keelereeglite](docs/harness/07-keeled.md) järgi inimloetavaks kirjutada. Ära muuda nupunimesid, väljanimesid ega kontrollitud käitumist.
4. Võrdle lõplikku juhendit genereeritud ekraanipiltidega ning proovi juhendi sammud läbi. Kontrolli, et pilt, tekst ja tegelik rakendus räägivad sama juttu.
5. Pane juhend, test ja pildid koos muudatusega reposse. Ehita mdBook ning kontrolli lingid. Kui muudatus pole kasutajale nähtav, märgi kasutusjuhendi osas „Ei kehti“ koos põhjusega.

Täpsemalt: [Huxley dokumentatsioonijuhend §7, §10 ja §11](docs/harness/14-dokumentatsioon.md). Nii tekib kasutusjuhend töö käigus ja seda saab ka edaspidi testidega ajakohasena hoida.

## 5. Sinu lisastäkk: Microsoft Fabric

Minu Workspace aitab juhtida analüüsitöid; Fabric on see koht, kus andmetöö ise käib. Sul ei ole vaja Tableau'd. Ära ehita Fabricut oma VPS-i peale ümber; Fabric on Microsofti pilveteenus.

| Vajadus | Mida proovida |
|---|---|
| Andmete esmane uurimine | [DuckDB](https://duckdb.org/) kohalikult CSV/Parquet failide kontrolliks, [Python](https://www.python.org/), [Polars](https://pola.rs/) või [pandas](https://pandas.pydata.org/) |
| Korratavad analüüsid | [JupyterLab](https://jupyter.org/) või Fabricu notebook; salvesta kasutatud sisendite versioon, paketid ja väljundite kontrollsumma |
| Andmete kiht | [Fabric Lakehouse / OneLake](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview), vajadusel Warehouse |
| SQL ja testid | [Fabric SQL analytics endpoint](https://learn.microsoft.com/en-us/fabric/data-warehouse/get-started-lakehouse-sql-analytics-endpoint), T-SQL; Lakehouse SQL endpoint on lugemiseks. |
| Tulemuste esitamine | [Power BI semantiline mudel](https://learn.microsoft.com/en-us/fabric/data-warehouse/datasets), DAX mõõdikud, [TMDL](https://learn.microsoft.com/en-us/analysis-services/tmdl/tmdl-overview) ja PBIP, raportid |
| Andmekvaliteet | SQL-assertionid ja Python pytest, vajadusel [dbt](https://docs.getdbt.com/) (kontrolli Fabricu adapteri sobivust) |
| Agentide oskused | [Microsoft Skills for Fabric](https://github.com/microsoft/skills-for-fabric). Olen pannud soovitatavad oskused ja paigaldusviited [AGENTS.md](AGENTS.md)-sse. |

Fabricu pakettides, mudelite versioonides ja lubades orienteerumiseks järgi Microsofti värskeid juhiseid. Tööandja andmeid hoia tööandja heakskiidetud keskkonnas, üldised töömallid ja õppimiseks loodud sünteetiline materjal võivad elada isiklikus repos.

**AGENTS.md on üks tõde.** [CLAUDE.md](CLAUDE.md) viitab sellele, sest Claude Code laadib eelkõige oma nimega juhendifaili. Nii ei pea samade reeglite kahte koopiat pidama. Agendile anna ainult konkreetseks tööks vajalikud failid ja oskused. Suur kontekst ei ole iseenesest tarkus; sageli on see lihtsalt kallis segadus.

## 6. Alusta niimoodi

1. Tee enda GitHubi repo. Vaikimisi privaatne, kui sa pole kindel, mida võid jagada. Võta kaasa AGENTS.md, CLAUDE.md ja vajalikud mallid.
2. **Enne andmete või saladuste kirjutamist** määra [.gitignore](.gitignore). Commit'i ja push'i see kõigepealt. Kontrolli `git check-ignore -v .env data/private/example.csv`. Alles siis loo päris failid. Kasuta `git status --short` ja vaata `git diff --cached` üle enne iga commit'i. Gitignore ei eemalda juba jälgitavat faili ega kustuta ajalugu. Kui saladus satub Giti, tühista ja vaheta see kohe.
3. Ühenda oma Claude Code'i konto. Lisa Fabricu oskused AGENTS.md juhise järgi. Kasuta alguses sünteetilisi andmeid, lugemisõigust ja eraldi katsetööruumi.
4. Tee üks väike päris analüüsiülesanne: sünteetiline müük kuude lõikes. Kirjelda, mida mõõdik tähendab, mis on andmete detailsus, milline on oodatav arv ja milline rida tuleb välistada. Arvuta SQL-is ning kontrolli sama tulemust Pythonis. Compare'i väärtusi, mitte ainult ilusat pilti. Pane ärireegel, allikad, kontrollid ja eeldused töökaardile.
5. Kui esimene analüüs töötab, leia versioonitavad sõltuvused, salvesta testid ja tee sõltumatu ülevaatus. Loo Power BI mõõdik alles siis, kui lähtearvutus klapib.
6. Kui töövoog hakkab korduma, lisa Workspace'i juhtimiskiht: ülesande omanik, seis, töölogi, otsus ja tõend. Sa võid kasutada minu jaotust, vajadusel muuta vaateid arvestama Fabricu töövoogude, andmestiku omaniku, värskenduse ja mõõdiku definitsiooniga. Võib-olla pole muudatusi üldse vaja. Katseta ühe ülesandega, mitte kogu ettevõttega korraga.

## 7. GitHubi tasuta piirangud

GitHub Free'i privaatsete repode standardse majutatud CI arvutusmaht on praegu 12 USD kuus kontole, mis vastab umbes **2000 Linuxi runneri minutile** hinnaga 0,006 USD/min. Teised runnerid ja salvestus võivad kuluda teisiti; varem väljendati paketti otseselt 2000 minutina. 20 minutit testimist × 5 korda päevas × 20 päeva sööb selle mahu ära. [GitHubi ametlik arveldusjuhend](https://docs.github.com/en/billing/concepts/product-billing/github-actions).

Avaliku repo standardrunnerid on tasuta; oma runner on samuti võimalik, kuid masin, hooldus ja turvalisus on sinu kulu. Avalikuks tee ainult see, mida võid päriselt kogu maailmale näidata. Kui aluspüksteta avalikkuse ette minek tundub ebamugav, hoia repo privaatne ja jooksuta teste oma masinas või isoleeritud runneril. Ära avalikusta kliendiandmeid või konfidentsiaalset koodi CI-minutite pärast.

## 8. Mille pärast muretseda ja mille pärast mitte

**Muretse päriselt:** andmete päritolu ja õigused, õige mõõdiku definitsioon, taastatavad väljalasked, sõltumatu kontroll, saladused, arvete ja mudelikulu piirid. Pane otsused kirja. Kui agent jääb hätta, las ütleb kohe, mis puudu on. Inimene otsustab ärireegli, mida andmetest tuletada ei saa.

**Ära põe:** esimene notebook on kole, mõni päring tuleb ümber kirjutada, agent pakub halva mustandi või esialgne arhitektuur ei pea katsele vastu. Shit happens. Tööta väikeste sammudega, kirjuta üles, mida õppisid, ja mine edasi. Näita tulemust, mitte perfektset plaani.

Edu nikerdamisel!
