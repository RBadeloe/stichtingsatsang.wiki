## Sveltekit
## Datocms
### Graphql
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