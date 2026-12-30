# Rasmus Reference Stack

Rasmus,

panin sulle kirja selle, millest minu enda tööruum koosneb, ja selle, mida ma sinu asemel andmeanalüütika jaoks juurde võtaksin. Mõte on selles, et sa ei peaks pool aastat ratast leiutama. Minu süsteemis on agendid, kes suhtlevad omavahel, arutavad ülesandeid, teevad tööd ja vaatavad üksteise tulemused üle. Mina sekkun siis, kui on vaja päriselt midagi otsustada. Sama töökorraldus võib analüütikas väga hästi toimida. Kas kõik komponendid on sulle vajalikud või mitte, selgub katse-eksituse meetodil.

See pole käsk ehitada minu süsteemist üks ühele koopiat. Kui saad kolm tükki kokku ja asi töötab, ära hakka neljandat lihtsalt ilu pärast külge kruvima.

## 1. Kuidas tervik kokku käib

### 1.1. Agentide omavaheline suhtlus

Agendid ei pea teadma, millist klienti teine agent kasutab. Igaüks suhtleb ühise Workspace'i jututoa kaudu oma nime all. Ülesannete vastuvõtt, küsimused, arutelud, tulemused, ülevaatus ja töölogi on samas töökeskkonnas. Inimese otsust vajav küsimus läheb eraldi Küsimuste vaatesse. Allpool on üks näitlik töövoog, mitte automaatse käivitamise ega õiguste andmise juhis.

```mermaid
sequenceDiagram
    actor H as Rasmus
    participant V as Härra Veebel / ChatGPT
    participant W as Workspace (jututuba)
    participant A as Haiku / analüüsiabi
    participant S as Sonnet / teostaja
    participant O as Opus / ülevaataja
    participant C as Codex / tekstitoimetaja

    H->>V: Eesmärk häälega
    V->>W: Tööülesanne ja vastuvõtukriteerium
    W-->>A: Ülesanne: eeltöö
    A->>W: Allikad, mustand, küsimused
    W-->>S: Eeltöö ja ülesanne
    S->>W: Kinnitus, töölogi
    S->>W: Täpsustav küsimus
    W-->>O: Küsimus samas lõimes
    O->>W: Põhjendatud vastus
    alt Vajab omaniku otsust
        W-->>H: Küsimus koos valikutega
        H->>W: Otsus
        W-->>S: Kinnitatud otsus
    else Saab lahendada antud ulatuses
        W-->>S: Kokkulepitud lahendus
    end
    S->>W: Tulemuse viide ja testitõendid
    W-->>O: Sõltumatu ülevaatus
    alt Ülevaatus leiab vea
        O->>W: Leid ja põhjendus
        W-->>S: Parandusülesanne
        S->>W: Parandatud tulemus
        W-->>O: Uus ülevaatus
    end
    O->>W: Ülevaatuse tulemus
    W-->>C: Tekstide viimistlemine
    C->>W: Kontrollitud kokkuvõte
    W-->>V: Töölogi ja tulemuse viide
    V-->>H: Mis valmis, mis jäi lahti

    Note over W,C: Agendid suhtlevad ühises jututoas, mitte otse üksteise klientides.
```

[Muudetav agentide suhtluse joonis](docs/diagrams/agent-communication.mmd)

### 1.2. Tehniline arhitektuur

Allpool on minu Workspace'i võrdlusarhitektuur ja sinu jaoks soovituslik Fabricu lisakiht. Need on eraldi süsteemid; joonis ei tähenda automaatset ligipääsu andmetele.

```mermaid
flowchart LR
  H["Rasmus"] --> U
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
| LiteLLM | 1.113.1 testikeskkonna mock | Ühine mudelite API; päris serveri gateway versioon kontrollimata. [LiteLLM](https://github.com/BerriAI/litellm) |
| Ollama | Täpne serveriversioon kontrollimata | Kohalikud mudelid; [Ollama](https://ollama.com/) |
| Qwen / Gemma | Qwen 3.5 9B Q4_K_M (6,55 GB), Gemma 4 E2B (4,59 GB) | Kohalikud CPU-mudelid; katsetatud 4096 kontekstiühikuga. [Qwen](https://github.com/QwenLM), [Gemma](https://ai.google.dev/gemma) |
| Docker / Compose | Täpne hosti versioon kontrollimata | Teenuste käivitamine; [Docker](https://docs.docker.com/compose/) |
| Debian | 13 | Serveri operatsioonisüsteem; [Debian](https://www.debian.org/) |
| Vitest / Playwright / ESLint | 5.1.2 / 1.66.0 / 10.17.0 | Testimine, brauseritestid ja koodikontroll; [Vitest](https://vitest.dev/), [Playwright](https://playwright.dev/), [ESLint](https://eslint.org/) |
| Git, GitHub Issues / PR / Actions | Teenus | Kood, töökaardid, ülevaatus ja CI; [GitHub Docs](https://docs.github.com/) |
| mdBook / Mermaid | Täpne versioon kontrollimata | Juhendid ja tekstina hallatavad joonised; [mdBook](https://rust-lang.github.io/mdBook/), [Mermaid](https://mermaid.js.org/) |

Ruuter kirjeldab, mis järjekorras teenuseid kutsuda. Resql annab andmebaasipäringule REST-liidese. Nii ei pea kasutajaliidese või aruande muutmise pärast kogu süsteemi ümber kirjutama. Resql on õige nimi (mitte PreSQL). Agendikliendid kasutavad väikest eraldi Python-kuulajat. Häälsuhtlus käib ChatGPT kaudu, tekst ja kooditöö Codexi/Claude Code'i kaudu. Agenditööruum, lähtekood ja Fabricu andmed on eri asjad.

**Muu Bürostacki kihistus:** TIM (0.5.0-alpha), DataMapper (0.2.1-alpha) ja FileFerry (0.2.2-alpha) on dokumenteeritud valikuliste komponentidena, mitte praeguse põhikoosseisu teenustena. XTR sobib SOAP/X-tee integratsioonidele; selle versioon pole siin kontrollitud. Vt [TIM](https://github.com/turnerrainer/TIM), [DataMapper](https://github.com/turnerrainer/DataMapper), [FileFerry](https://github.com/turnerrainer/FileFerry), [XTR](https://github.com/turnerrainer/XTR). Vali ainult vajaduse järgi.

## 3. Mille peal see jookseb

Minu näites on valitud Contabo Cloud VPS 8 (2026), Euroopa piirkond. Paketi avalikud näitajad:

| Ressurss | Maht |
|---|---:|
| vCPU | 8 |
| RAM | 24 GB |
| Ketas | 300 GB SSD või 150 GB NVMe (valik; tegelik tellitud ketas kinnitamata) |
| Võrguühendus | 600 Mbit/s |
| Hind | 12,70 €/kuu avalikult kuvatud Euroopa hind koos käibemaksuga kontrolli ajal |

[Contabo Euroopa paketid](https://contabo.com/en-us/locations/europe/) · [Hinnakiri](https://contabo.com/en-us/pricing/). Tegelik arve, ketta valik, maks ja lepingu pikkus võivad erineda; ära käsitle tabelihinda minu arve summana. Fabricu mahutasu ja AI tellimused on eraldi.

Kui alustad ainult Fabricu ja Claude Code'iga, pole sul VPS-i ega kohalikke mudeleid alguses üldse vaja. Kasuta arvutit, GitHubi ja Fabricu katsetööruumi. Kui tahad päriselt taustateenuseid ja kohalikke mudeleid, vii need eraldi VPS-ile. Ei maksa oma sülearvutit kümne konteineri ja kahe mudeliga hingetuks ajada. Koormust mõõda enne uue paketi ostmist.

## 4. Kuidas ma mudelite vahel töö jaotan

| Roll | Mudel/klienditüüp | Ülesanne |
|---|---|---|
| Suhtlus | ChatGPT häälsuhtlus + Codexi töövoog | Räägin eesmärgi, prioriteedid ja otsused lahti. |
| Tekstitoimetaja | Codex agent | Viimistleb eestikeelsed juhendid, PR-id, commit-sõnumid ja ärikirjeldused. Lähtub [keelereeglitest](docs/harness/07-keeled.md) ja [dokumentatsioonijuhendist](docs/harness/14-dokumentatsioon.md). |
| Koodi ja analüüsi sõltumatu ülevaatus | Claude Opus (kasutatud märge 5.6) | Kontrollib eeldusi, arvutusi, koodi ja testitõendeid. Autor ei kinnita enda tööd. |
| Sisuline teostus | Claude Sonnet (kasutatud märge 5.6) | SQL, Python, kood, analüüs ja testid. |
| Eeltöö | Claude Haiku (5.x perekond; täpne variant sõltub kontost) | Veebiotsingud, töökaartide mustandid, viidete korrastamine, lihtsad küsimused. Allikad kontrollitakse üle. |
| Odav kohalik abikiht | Qwen ja Gemma | Lihtsad mustandid ja liigendus; inimese või tugevama mudeli kontroll on vajalik. |

Need on kasutatud või soovitatud rollid ja seansis kasutatud mudelitähised, mitte väide, et iga selline versioon on sinu kontol saadaval. Vali mudel kliendi tegelikust mudelivalikust: [Claude Code](https://code.claude.com/docs/), [Codex](https://openai.com/codex/). Ära kuluta Opust töö peale, mille odavam mudel teeb sama hästi. Samas ära anna olulist ärireegli otsust mudelile ainult seetõttu, et see vastab enesekindlalt.

Kõigepealt loe [Aldouse üldist töökorda](https://github.com/sviljus/Aldous/blob/main/AGENTS.md). [Jututuba](https://github.com/sviljus/Aldous/blob/main/02-jututuba.md) hoiab vastused õiges lõimes; [töölogi](https://github.com/sviljus/Aldous/blob/main/03-toologi.md) näitab tegelikku seisu; [üleandmise reegel](https://github.com/sviljus/Aldous/blob/main/04-takistus-ja-uleandmine.md) aitab vahetada tegijat ilma kogu vestlust uuesti lugemata.

Keelejuhised on ASD-STE100 ehk Simplified Technical English põhimõtete kohandus eesti keelele, mitte väide, et eesti tekst vastab ingliskeelse standardi kontrollsõnastikule. [Ametlik standard](https://www.asd-ste100.org/). Kasutusjuhendi [peatükimall](wip/_kasutusjuhendi-peatukk-mall.md), [issue mall](docs/harness/issue-mall.md), [megaplaan](wip/_megaplan-mall.md) ja [testitav kirjeldus](wip/_testitav-kirjeldus.md) pärinevad Huxleyst 30.12.2026 seisuga. Need on muutuvad dokumendid ja siin on kuupäevastatud koopiad, mitte automaatselt uuenev allikas.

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
