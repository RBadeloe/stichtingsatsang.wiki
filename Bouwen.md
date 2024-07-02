## Sveltekit
SvelteKit is een modern framework voor het bouwen van snelle en schaalbare webapplicaties. Het is gebaseerd op Svelte, een JavaScript framework dat compileert naar efficiënte en geoptimaliseerde JavaScript-code. SvelteKit biedt een complete toolset voor server-side rendering (SSR), statische sitegeneratie (SSG), en client-side ontwikkeling, wat zorgt voor een naadloze ontwikkelingservaring.

### Installatie van SvelteKit

1. Zorg ervoor dat Node.js (versie 12.20.0 of hoger) en npm (of een andere package manager zoals Yarn) op je systeem zijn geïnstalleerd.

2. Open een terminal en voer het volgende commando uit om een nieuw SvelteKit-project te maken:

   ```bash
   npm create svelte
   ```

   Dit start een interactieve setup waarin je kunt kiezen voor een basisproject of een met extra functies zoals TypeScript en ESLint.

3. Ga naar de zojuist aangemaakte projectmap:

   ```bash
   cd naam-van-je-project
   ```

4. Installeer de benodigde afhankelijkheden met:

   ```bash
   npm install
   ```

5. Start de ontwikkelingsserver om je applicatie lokaal te testen:

   ```bash
   npm run dev
   ```

   Open je browser en ga naar `http://localhost:5173 om je SvelteKit project te zien.

## Datocms
**DatoCMS** is een headless CMS (Content Management System) waarmee je content kunt beheren en leveren via een API. Het biedt een gebruiksvriendelijke interface voor contentbeheerders en krachtige API's voor ontwikkelaars om content in hun applicaties te integreren. Het is ideaal voor het bouwen van moderne, dynamische websites en applicaties.

### Installatie van DatoCMS in een SvelteKit-project

1. - Ga naar [DatoCMS](https://www.datocms.com/) en maak een account aan.
   - Maak een nieuw project aan in je DatoCMS-dashboard.

2. - Open een terminal in je SvelteKit-projectmap.
   - Installeer de `datocms-client` package met npm of Yarn:

     ```bash
     npm install datocms-client
     ```

3. - Maak een `.env`-bestand aan in de root van je project en voeg je DatoCMS API-sleutel toe:

     ```env
     VITE_DATOCMS_API_TOKEN=your-datocms-api-token
     ```

   - Voeg de volgende code toe aan query.js in de libs/utils map om de DatoCMS client te configureren:

     ```javascript
    import { PUBLIC_DATOCMS_READ_ONLY_API_TOKEN } from '$env/static/public'
export async function performGraphqlQuery({query, variables = {}}) {
  // perform the GraphQL request to the
  // DatoCMS Content Delivery API
  const response = await fetch('https://graphql.datocms.com', {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${PUBLIC_DATOCMS_READ_ONLY_API_TOKEN}`,
    },
    body: JSON.stringify({
      query,
      variables,
    }),
  })
  return await response.json()
}
     ```

4. - Gebruik de DatoCMS client in je +page.js om content op te halen.

     ```javascript
     export const prerender = true;
import { performGraphqlQuery } from '$lib/utils/query.js'
export async function load({}) {
  // retrieve the articles to show on the homepage
  const responseData = await performGraphqlQuery({
    query: `
    {
        allEvents(filter: {datum: {}}, orderBy: datum_ASC) {
          id
          titel
          datum
          omschrijving
          locatie
          toegang
          soort
        }
        homepage {
          introTekst
          ramayanSatsang
          hindiLes
          seminar
        }
      }
    `
  })

  return responseData.data;
  
}
     ```

5. **Weergeven van content in je Svelte-component**:
   - Gebruik de opgehaalde data in je Svelte-component:

     ```svelte
     <script context="module">
        export let data;
  const items= data?.allEvents || [];
     </script>

     <ul>
       {#each items as item}
         <li>{item.title}</li>
       {/each}
     </ul>
     ```

### Graphql
GraphQL in DatoCMS is een krachtige en flexibele manier om je content op te halen. In tegenstelling tot traditionele REST API's, waarbij je verschillende endpoints moet benaderen voor verschillende stukken data, kun je met GraphQL alle benodigde data in één enkele query opvragen. Dit maakt het efficiënter en gebruiksvriendelijker.

Voordelen van GraphQL in DatoCMS
* Efficiëntie: Met GraphQL vraag je alleen de data op die je nodig hebt, waardoor je overbodige data en netwerkverkeer minimaliseert.
* Flexibiliteit: Je kunt complexe queries schrijven om precies de data op te halen die je applicatie nodig heeft, zelfs als het van verschillende datatypes is.
* Introspectie: GraphQL API's zijn zelfdocumenterend. Dit betekent dat je de beschikbare queries en datatypes kunt ontdekken en verkennen via een GraphQL Playground.

## Tijdformaat

De data wordt opgehaald vanuit datocms met behulp van GraphQL.Om de tijd leesbaarder te maken, moet ik het formaat aanpassen. GraphQL levert de datum in het volgende formaat:

2024-09-03T18:00:00+02:00

Op aanbeveling van Daan heb ik de [Intl.DateTimeFormat API van Mozilla gebruikt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat).

Ik ben de volgende stappen doorlopen om de functie te maken:

### 1. Het juiste formaat creëren met Intl.DateTimeFormat

Ik heb de volgende code gebruikt van het voorbeeld dat op de website staat. Hierin sla ik de datum op in een constante die vervolgens wordt doorgegeven aan de API-functie om het datumformaat aan te passen. Er zijn opties voor de "stijlen" waarop de data wordt verwerkt.

```javascript
{
  weekday: 'narrow' | 'short' | 'long',
  era: 'narrow' | 'short' | 'long',
  year: 'numeric' | '2-digit',
  month: 'numeric' | '2-digit' | 'narrow' | 'short' | 'long',
  day: 'numeric' | '2-digit',
  hour: 'numeric' | '2-digit',
  minute: 'numeric' | '2-digit',
  second: 'numeric' | '2-digit',
  timeZoneName: 'short' | 'long',
  timeZone: 'Asia/Shanghai',
  hour12: true | false,
  hourCycle: 'h11' | 'h12' | 'h23' | 'h24',
  formatMatcher: 'basic' | 'best fit'
}
```

[Link naar cheatsheet](https://devhints.io/wip/intl-datetime)

```javascript
const date = new Date('2024-09-03 18:00:00+02:00');

// Specify date and time format using "style" options (i.e. full, long, medium, short)
console.log(
  new Intl.DateTimeFormat('nl-NL', {
    dateStyle: 'full',
    timeStyle: 'short',
    timeZone: 'Europe/Amsterdam',
  }).format(date),
);
// Expected output: "dinsdag 3 september 2024 om 18:00"
```

In plaats van de tijdstijlen die Mozilla in het voorbeeld gebruikt, heb ik ervoor gekozen om de volgende stijlen toe te passen voor een bredere selectie aan aanpassingen:

```javascript
var newDate = new Intl.DateTimeFormat('nl-NL', {
    weekday: 'short',
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: 'numeric',
    minute: 'numeric',
    timeZone: 'Europe/Amsterdam'
}).format(date);
```

[Lijst van alle tijdzones](https://stackoverflow.com/questions/38399465/how-to-get-list-of-all-timezones-in-javascript)
[Tijdstijlen in JS](https://stackoverflow.com/questions/60400653/does-intl-datetimeformats-datestyle-and-timestyle-use-the-format-defined)

### 2. Datum slicen

Omdat de data in het volgende formaat komt, moet ik de "T" weghalen zodat de API de data herkent en kan gebruiken:

```javascript
// Add dateTime
const myStr = "2024-09-03T18:00:00+02:00";
// Remove the T and put it in a const
const dateStr = myStr.replace("T", " ");

const date = new Date(dateStr);
console.log(dateStr);
```

### 3. Functie maken

Om ervoor te zorgen dat ik de datum kan formatteren zonder dat ik te veel code in mijn +page.svelte zet, heb ik er een functie van gemaakt.

Van de volgende code:

```javascript
// Add dateTime
const myStr = "2024-09-03T18:00:00+02:00";
// Remove the T and put it in a const
const dateStr = myStr.replace("T", " ");

const date = new Date(dateStr);
console.log(dateStr);

// Specify date and time format using "style" options (i.e. full, long, medium, short)
console.log(
  new Intl.DateTimeFormat('nl-NL', {
    dateStyle: 'full',
    timeStyle: 'short',
    timeZone: 'Europe/Amsterdam',
  }).format(date),
);
// Expected output: "dinsdag 3 september 2024 om 18:00"
```

Ben ik naar een functie gegaan:

```javascript
export function formatDate(dateString) {
    // Verwijder de T en zet deze in een constante
    const dateStr = dateString.replace("T", " ");

    var date = new Date(dateStr);
    var newDate = new Intl.DateTimeFormat('nl-NL', {
        weekday: 'short',
        year: 'numeric',
        month: 'short',
        day: 'numeric',
        hour: 'numeric',
        minute: 'numeric',
        timeZone: 'Europe/Amsterdam'
    }).format(date);

    return newDate;
}

// Verwachte output: "di 3 sep 2024 om 18:00"
```

### 4. Functie linken met de datocms-data

De data wordt uit een API gehaald, dus het was voor mij een uitdaging om de opgehaalde data door te sturen naar de functie en de return op de website te laten zien.

```javascript
<script>
  import { formatDate } from "$lib/utils/date.js";
  export let data;
  const events = data?.allEvents || [];
  const tekst = data.homepage;
</script>

{#each events as event}
  <h2>{formatDate(event.datum)}</h2>
{/each}
```

### Resultaat

**Voor:**

![image](https://github.com/RBadeloe/stichtingsatsang/assets/48018083/883c74d0-fb48-42cd-ad15-cb4dee1f36f1)

**Na:**

![image](https://github.com/RBadeloe/stichtingsatsang/assets/48018083/b864a2bb-150b-471a-b412-8edd8a7db574)