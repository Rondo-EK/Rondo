# Teknisk dokumentation – Eksamensprojekt om Rondo

## Om projektet

I vores eksamensprojekt på 2. sememester af multimediedesignuddannelsen på EK, har vi udviklet et responsivt website og en SoMe-strategi til Rondo, et surdejsbageri på Nørrebro.
Vores mål har været at optimere sammenhængen mellem den fysiske butik og deres online tilstedeværelse. Vi har også haft fokus på funktionalitet, og på at lette kunderejsen. Det kan der læses mere om i rapporten.

På sitet skal man kunne:

- Finde adresse, åbningstider og ugens tilbud.
- Få et overblik over Rondos faste sortiment og se flere detaljer om specifikke produkter
- Lave en bestillingsforspørgsel via en formular
- Lære bageriet bedre at kende, bl.a. ved at læse mere information om dem og deres historie, råvarer og samarbejder.

Vi har arbejdet med wireframes og prototyper i Figma, som har dannet baggrund for det kodede site.

## Links

- [GitHub-repository] (https://github.com/Rondo-EK/Rondo)
- [Website på Netlify](https://rondo-ek.netlify.app/)
- [Wireframes, prototyper og designsystem i Figma](https://www.figma.com/design/OocuCkVDocd8tp3WyGGsz8/Rondo-Wireframes?node-id=92-1336&t=O6XjWAQv9JFMgshn-1)
- [Projektboard i Trello] (https://trello.com/invite/b/6b001267fbdee6304ecc9560/ATTIfb826b7b834b01ac02c2c924396f9e20E31E2D19/eksamen)

---

## Projektstruktur

I `src/` ligger assets, der indeholder logoer, billeder og grafik samt koden til sitets sider, layouts og genbrugelige komponenter.

rondo/
├── public/
├── src/
│ ├── assets/
│ │ ├── Grafik og Logo/
│ │ ├── Images/
│ │ ├── herovideo.mp4
│ ├── components/
│ │ ├── BesogOs.astro
│ │ ├── Footer.astro
│ │ ├── Header.astro
│ │ └── Produktcard.astro
│ ├── layouts/
│ │ └── Layout.astro
│ └── pages/
│ ├── produkter/
│ │ └── [id].astro
│ ├── index.astro
│ ├── om-os.astro
│ └── sortiment.astro
├── .gitignore
├── astro.config.mjs
├── package-lock.json
├── package.json
└── README.md

````


### Mappe- og filbeskrivelser

- **`src/assets/`** er mappen til ressourcer, der importeres i vores kode. Der er bl.a. billeder og grafik.
- **`src/components/`** indeholder genbrugelige dele af sitet. `Produktcard.astro` bruges til at vise det enkelte produkt i sortimentsoversigten. Her ligger også `Header.astro` og `Footer.astro`.
- **`src/layouts/`** indeholder `Layout.astro`, som definerer den fælles grundstruktur for siderne.
- **`src/pages/`** indeholder sitets sider.
- **`src/pages/details/`** indeholder `[id].astro`, som er skabelonen til produktdetaljer. `[id]` er den del af URL'en, der varierer fra produkt til produkt, så den samme skabelon kan bruges til at vise detaljer for flere forskellige produkter.

## Hvordan koden fungerer

### Fra Supabase til detaljesiden

Vi har selv indtastet produktdata i Supabase, i en tabel kaldet `sortiment`. Hver række præsenterer et produkt, og de forskellige kolonner indeholder oplysninger om produktet. Kolonnerne indeholder bl.a. oplysninger om: produktets titel, pris, uddybende beskrivelser, ingredienser mm.

I `sortiment.astro` bruger vi `fetch()`til at hente data fra Supabases REST API. Vi sender forespørgslen til et endpoint, som er webadressen til vores tabel. Sammen med forespørgslen sender vi en API-nøgle i en header. Nøglen identificerer projektets API-adgang, mens databasens adgangsregler bestemmer, hvilke data der må læses.

Med `res.json()` omdanner vi svaret fra API'et til JavaScript-data, som vi kan arbejde videre med:


```javascript
const options = {
 headers: { apikey: apikey },
};


const data = await fetch(endpoint, options).then((res) => res.json());
````

`endpoint` og `apikey` er defineret tidligere i filen.

Vi bruger derefter `map()` til at gennemgå listen af produkter og vise et produktkort for hvert produkt:

```astro
<div class="produkt-grid">
   {data.map((produkt) => (
       <Produktcard produkt={produkt} />
   ))}
</div>
```

Ved at sende produktobjektet videre som props til `Produktcard.astro` kan vi genbruge den samme komponent til hele sortimentet. Vi behøver derfor ikke skrive HTML til hvert enkelt produkt manuelt.

### Én skabelon til flere events

Vi har udviklet komponenten `Productcard.astro` som fungerer som en fælles skabelon for alle produktkortene i sortimentoversigten.
Når vi skal bruge komponenten på sortiment-siden, så importerer vi den først i frontmatteren (området mellem de to ---).

```astro
---
import Produktcard from "../components/Produktcard.astro";
---
```

Her er et udsnit af produktkortets opbygning:

```astro
<div class="grid-card">
   <a class="card-link" href={`/produkter/${produkt.id}`}>
       <article class="card">
           <img src={`https://honajuiuzwqsgkthgfun.supabase.co/storage/v1/object/public/produkt-billeder/thumbnail/${produkt.id}.webp`} alt="">
           <div class="card-text">
               <h3>{produkt.titel}</h3>
               <p>{produkt.card_beskrivelse}</p>
               <span class="card-knap">Læs mere</span>
           </div>
       </article>
   </a>
</div>
```

- `produkt.id` bruges både til at finde produktets thumbnail i Supabase Storage og til at opbygge linket til den tilhørende detaljeside Produktets id er det fælles bindeled mellem produktdata, produktkort, billeder og produktdetaljeside.
- `produkt.titel` viser produktets navn i kortets overskrift.
- `produkt.card_beskrivelse` viser den korte produktbeskrivelse. Den adskiller sig fra `produkt.beskrivelse`, som vi anvender på detaljesiden.
- `span`-elementet viser teksten "Læs mere" og styles som en CTA. Det er ikke en selvstændig knap, da hele kortet allerede er omsluttet af et link (`a`). På den måde er hele produktkortet klikbart.
- `article` grupperer informationen om det enkelte produkt i et selvstændigt, semantisk HTML-element.

### Én skabelon til produktdetaljesider

Vi har én skabelon til alle produktdetaljesider, `src/pages/produkter/[id].astro`. De firkantede parenteser betyder, at `id` er en variabel del af URL'en. Et produkt med id `3` vil eksempelvis få adressen `/produkter/3`.

På produktdetaljesiden henter vi produktobjektet fra `Astro.props` og indsætter de relevante oplysninger direkte i HTML'en:

```astro
---
const { produkt } = Astro.props;
---


<h1>{produkt.titel}</h1>
<p>{produkt.beskrivelse}</p>
<p class="pris">{produkt.pris} kr.</p>
```

### Fælles layouts og komponenter

Vi benytter `Layout.astro` på alle de vedhæftede sider. Projektet indeholder desuden fælles header- og footerkomponenter, som kan genbruges på tværs af sitet, samt produktkortet, der benyttes i sortimentsoversigten. Vi har navngivet komponenter efter deres funktion, så det er nemmere for teamet at forstå mappestrukturen og få overblik over mappestrukturen.

### Eksempler på variabler

- `endpoint` – adressen til Supabases API.
- `apikey` – API-nøglen, der sendes med forespørgslen.
- `options` – forespørgslens indstillinger, herunder headers.
- `data` – listen af produkter fra Supabase.
- `produkt` – det enkelte produktobjekt.
- `id` – produktets id fra URL'en.
- `form` – reference til bestillingsformularen i HTML'en.
- `heroVideo` – den importerede hero-video på forsiden.

### Eksempler på funktioner og metoder

- getStaticPaths() – Definerer de produktadresser, Astro skal generere.
- fetch() – Henter produktdata fra Supabase.
- json() – Omdanner API-svaret til JavaScript-data.
- map() – Gennemgår produktlisten og opretter produktkort eller produktdetaljesider.
- toString() – Omdanner produktets id til tekst.
- querySelector() – Finder et HTML-element, fx formularen.
- addEventListener() – Lytter efter en hændelse, fx et ugyldigt formularfelt.
- preventDefault() – Forhindrer browserens standardhandling ved en hændelse.

---

## Kommentarer i koden

Vi har sat kommentarer ind i koden undervejs. Blandt andet hjælper det os, når vi samarbejder om at kode det endelige site, og skal forestå hinandens kode. For det andet hjælper det os selv med at skabe overblik over koden - hvis man for eksempel leder efter noget særligt.

---

## Data og JSON-struktur

Supabase returnerer data fra tabellen `Sortiment` i JSON-format. Her er et eksempel:

```json
{
  "id": 3,
  "titel": "Eksempel på bagværk",
  "card_beskrivelse": "En kort introduktion til produktet.",
  "beskrivelse": "En uddybende beskrivelse af produktet.",
  "pris": 30,
  "ingredienser": "Eksempel på ingredienser",
  "allergener": "Eksempel på allergener",
  "anbefaling": "Eksempel på serveringsforslag"
}
```

---

## Git og branches

Vi anvender Git til versionsstyring og GitHub til samarbejde om projektets kode. Det gør det muligt at gemme ændringer, arbejde på forskellige dele af sitet og bevare en historik over udviklingsprocessen.

### Vores branches

- **`main`** er vores fælles branch, hvor vi samler de færdige opgaver.
- **Opgavebranches** har vi navngivet efter den enkelte arbejdsopgave, så vi nemt kunne se, hvilken del af sitet vi arbejdede på i hver branch.
- **`deploy-netlify`** er den branch, som vi pusher til, når vi skal deploye eller opdatere på netlify

### Workflow

1. Når vi starter på en ny opgave, opretter vi en branch fra `main` og giver den et navn, der beskriver opgaven.
2. Vi laver ændringerne i opgavens branch og gemmer dem i commits.
3. Når opgaven er færdig, merger vi opgavens branch ind i `main` på GitHub.
4. Når vi vil udgive en ny version af sitet, merger vi `main` ind i `deploy-netlify`. Netlify bygger og udgiver derefter sitet fra `deploy-netlify`.

---

## Bæredygtighed

- Vi har brugt WebP til billeder for at begrænse filstørrelsen og mængden af data, der skal hentes.
- Astro genererer HTML på forhånd og begrænser mængden af JavaScript, som sendes til browseren.
- Vi bruger mindre billeder til thumbnails end billederne på produktsiden, hvilket begrænser billeddataen.

---

## Udfordringer undervejs

**Filkomprimering:** Da vi udførte lighthouse test, fandt vi, at nogle af filerne på sitet kunne optimeres ved at blive komprimeret. Vi komprimerede dem til dels, men vurdere at vi ikke kunne komprimere dem mere, uden at det ville gå ud af kvaliteten af billederne. Derfor arbejdede vi på at finde en balance mellem optimering af hjemmesidens performance, og kvaliteten af video- og billedmateriale på hjemmesiden.

**Fra prototype til kodet site:**
En anden udfordring var at få det kodede site til at stemme overens med vores prototype i Figma. Vi arbejdede med forskellige ideer og udkast, og i sidste ende, lykkedes det os at skabe et kodet site, som i høj graf afspejler vores oprindelige design i Figma.

---

## Mulige forbedringer

Hvis vi skulle arbejde videre med projektet, ville vi især fokusere på følgende:

- **Brugertest af det kodede site.** Vi vil gerne gennemføre flere brugertest af det kodede site og foretage iterationer i koden.

- **Øget tilgængelighed.** Vi vil gerne undersøge hvor tilgængelig vores kodede site er, og optimere.

- **B2b** Vi kunne overveje at viderudvikle sitet ift. optimering, ifm. b2b-kunder og større bestillinger. Bl.a. kunne man inkorporere informationer om kuverter mm.

---

## Gruppemedlemmer

- Laura Dinsen
- Line Bøgh
- Maja Holgersen
