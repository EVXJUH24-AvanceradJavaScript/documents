# Introduktion till React

JavaScript, HTML och CSS är verktyg för att bygga webbsidor, men de kräver ofta mycket repetitiv kod för att skapa större projekt. Det finns mycket effektivare - och för många också roligare - sätt att utveckla webbsidor på. React är ett bibliotek som ändrar på hur du utvecklar webbsidor. Det finns även andra bibliotek och ramverk som är liknande, några exempel på dem är: Angular, Svelte och Vue. React är utvecklat med programmeringsupplevelse i baktanken. Poängen med biblioteket är att göra utveckling och testning av webbsidor smidigare, snabbare och roligare. React är väldigt populärt - det är till och med det mest populära biblioteket för webben - och har också därför ett stort antal tillägg (som också är bibliotek och ramverk). Ett bibliotek är en kod som är skriven för att flera skall kunna använda. De ger dig funktioner och klasser som kan vara hjälpsamma vid utveckling.

## Hur fungerar React?

React är ett komponent-baserat ramverk. I ett komponent-baserat ramverk byggs alla UI-komponenter upp med återanvändbara delar kod. En knapp, exempelvis, är en komponent som förekommer ofta på de flesta webbplatser, och med React skapar du typiskt sätt en knapp-komponent. Man kan tänka att React tillåter en att skapa egna HTML tags med egen styling och funktionalitet. Även om knappar, som exempel igen, redan finns i HTML, så brukar man vilja ha extra funktionalitet och styling, vilket React hjälper till med. Detta gäller även för andra vanligt förekommande komponenter, såsom sidebars, navbars, grafer, input-fält och så vidare. Ett simpelt exempel på hur en knapp-komponent kan se ut är:

```jsx
function MyButton({ title, type }) {
  let typeClass;

  if (type  "primary") typeClass = "btn-primary";
  else if (type  "secondary") typeClass = "btn-secondary";
  else typeClass = "btn-normal";

  return <button className={typeClass}>{title}button>;
}
```

React använder sig utav ett språk som kallas JSX, vilket är en kombination av JavaScript och HTML. Som du kan se i exemplet ovanför så ligger HTML innanför JavaScript koden, vilket är möjligt på grund av JSX. Att skriva JSX kod är lite som att manipulera DOM:en, men istället för att skapa noder och hålla på med 'document' så skriver du HTML direkt. Med JSX går det att spara JSX objekt i variabler och returnera dem från funktioner (som visas ovanför).

De flesta webbplatser skapade med React består av flera komponenter som kan delas in i ett hierarki. Det börjar med små komponenter som exempelvis knappar och titlar, som kombineras för att skapa större komponenter såsom navbars och sidebars, som kombineras för att skapa hela sidor. Det finns dock inga regler för hur komponenter ska se ut eller vad de ska göra, det är något som du styr helt själv.

Kom igång med React genom att installera allt som behövs och sedan skapa ett projekt. Du hittar instruktioner för detta längre ned.

## Installation

React kräver egentligen ingen egen installation. För att skapa ett projekt med React så används [vite.dev](https:vite.dev/) verktyget som kan användas med hjälp av NPM (Node Package Manager). NPM installeras automatiskt vid installation av NodeJS. Du skall alltså installera den senaste versionen av NodeJS.

För att se om NodeJS och NPM har installerats korrekt, kör `npm version` och `node version` i terminalen. De borde returnera en version liknande `8.19.2` och `v20.3.0`. Versionerna måste inte matcha exakt. Om allt fungerar som det ska kan du fortsätta med att skapa ett React projekt.

## Skapa ett projekt

Ett React projekt kan skapas med vite verktyget från NPM. Kör `npm create vite@latest <app-name>` i terminalen där du byter ut `<app-name>` mot ett valfritt projektnamn. Vite kommer att be dig välja vissa inställningar och då skall du välja React som ramverk och JavaScript som språk. Därefter tar det en liten stund för programmet att skapa alla filer som behövs. Om du stöter på fel kan du läsa felmeddelandet för att få information, då det brukar finnas bra beskrivningar.

Om allt fungerar som det ska borde du hitta en massa filer i en mapp som har samma namn du gav i kommandot. Se "filstruktur"-sektionen längre ned för att dubbelchecka att den innehåller allt korrekt.

Innan du kan starta igång projektet måste du installera alla paket, för det görs inte automatiskt. Gör det med:

```bash
cd <app-name>
npm install
```

För att sedan starta projektet (starta en dev-server, som live-server), kör:

```bash
npm run dev
```

Kommandot måste köras innanför projekts mapp.

`npm run dev` borde öppna en webbläsare, eller en tab, åt dig, där du kan se React appen. Om det inte händer kan du öppna sidan manuellt genom att gå in på `http://localhost:<port>`. Porten väljs av React vid start och den printas ut i terminalen. Det borde se ut ungefär såhär:

```
VITE v5.4.9 ready in 82 ms

➜ Local: http://localhost:5173/
➜ Network: use --host to expose
➜ press h + enter to show help
```

Alla ändringar som görs i koden medans dev-server är igång (`npm run dev`) kommer att uppdateras automatiskt.

## Filstruktur

När du skapar ett React-projekt skapas några filer automatiskt. Filstrukturen ser ut såhär (ett slash / indikerar att filen är en mapp och kan innehålla fler filer):

- **.git/** - Möjligtvis osynlig och tillhör git. Den innehåller all information som git behöver (e.g. branches, commits).
- **README.md** - Tillhör git. Denna markdown fil visas upp i git-repositoriet på plattformen (exempelvis GitHub).
- **.gitignore** - Möjligtvis osynglig och tillhör git. Den innehåller en lista på filer som ska ignoreras av git.
- **node_modules/** - Innehåller alla bibliotek och ramverk som installeras av NPM. React ligger bland annat här. Du behöver nästan aldrig röra denna mapp.
- **public/** - Innehåller bas html filen, bilder och ikoner.
  - **vite.svg** - En bild som används i template koden.
- **src/** - Huvudmappen som innehåller all React kod du skriver. Startar med lite default kod från React.
  - **main.jsx** - Huvudfilen som startar igång hela React applikationen.
  - **index.css** - Css filen som hela appen använder.
  - **App.jsx** - Filen som innehåller huvudkomponenten (App)
  - **App.css** - Styling specifik för huvudkomponenten (App)
  - **assets/react.svg** - En bild som används i template koden.
- **package.json** - Innehåller information om lite allt möjligt, exempelvis paket, kommandon och moduler. Du behöver nästan aldrig röra denna fil.
- **package-lock.json** - Håller koll på den exakta versionen på varje paket som installeras. Du behöver nästan aldrig röra denna fil.
- **index.html** - Bas html filen för webbsidan. Denna fil ska inte redigeras direkt.

## JSX

Vanligtvis, med "vanilla" JavaScript och HTML, delas HTML, JavaScript och CSS upp i olika filer. I React kombineras HTML och JavaScript medans CSS hålls separat. För att möjligöra detta använder React ett språk som kallas JSX. JSX är en kombination av JavaScript och HTML. Idéen är att tillåta utvecklare att skriva HTML direkt i JavaScript kod för att göra utvecklingen smidigare och snabbare.

Eftersom JavaScript tillåter återanvändning, genom exempelvis funktioner och klasser, kan man återanvända React-komponenter, vilket är den största fördelen med React. Ett exempel på hur JSX kod kan se ut är:

```jsx
function sayHello() {
  return <div>Hello World!</div>;
}
```

Du kan se en JavaScript funktion, men till skillnad från det vanliga returneras en div från funktionen, vilket är tillåtet på grund av JSX. Det är lite som att returnera en DOM nod (som skapas med `document.createElement("div")`), men istället för att använda DOM API:et kan man med JSX skriva kod med HTML syntax. Detta gör det smidigare att skapa nya element, och det blir oftast tydligare hur komponenter faktiskt är strukturerade (då HTML är enklare att läsa än DOM kod).

### Variabler

I många fall behöver innehållet för en komponent variera. Dynamiska värden (exempelvis variabler) kan skickas in i JSX med `{}`, som i följande exempel:

```jsx
function MyComponent() {
  let name = "Ironman";
  return <p>My name is {name}</p>;
}
```

### Attribut

JSX har speciella regler för attribut. Klasser (HTML klasser) exempelvis, definieras inte med `class="some-class"`, utan istället med `className="some-class"`. Eftersom JSX kompileras till JavaScript kan inte `class` användas då det är ett reserverat nyckelord i JavaScript. Problem uppstår också med namn som innehåller bindesträck och andra tecken som inte är tillåtna som namn i JavaScript. Ett exempel på det är `content-editable` som istället blir `contentEditable`. Alla namn med detta mönster har en camelCase version som ska användas istället för det vanliga namnet. Se dokumentationen för mer information.

### Root-element

JSX objekt måste ha ett root-element, och endast ett element. Följande är inte tillåtet:

```jsx
// Ej tillåtet
let element = <p></p><div></div>;
```

Istället måste man använda wrapping (paranteser är inte nödvändiga men kan vara hjälpsamma):

```jsx
let element = (
  <div>
    <p></p>
    <div></div>
  </div>
);
```

Man kan även använda "fragments":

```jsx
let element = (
  <>
    <p></p>
    <div></div>
  </>
);
```

Fragments skrivs som ett vanligt "tomt" element, men kommer att försvinna på själva webbsidan.

## Komponenter

Komponenter är de mest fundamentala byggstenarna i React. De kan jämföras med atomer, vilka kombineras för att bilda molekyler, som till sist bildar alla saker vi lever omkring (e.g. bord, datorer, hundar). I React kombineras komponenter för att bygga UIs. Det börjar med små komponenter, som sedan kombineras tillsammans och bygger större komponenter. Det finns egentligen inga regler för hur komponenter ska se ut eller vad de ska bestå av, men typiskt sätt så skapar man komponenter för delbara element som ofta finns på webbsidor. Enkla komponenter (dem minsta delarna) kan exempelvis vara knappar, input-fält, titlar och paragrafer. De kombineras upp för att bilda större komponenter såsom navbars, sidebars, footers och headers. Därefter fortsätter man typiskt sätt att bygga upp page-komponenter (med hjälp av tidigare nämnda komponenter), komponenter som representerar hela webbsidor.

Att skapa komponenter är som att skapa egna HTML-tags som har egen styling o funktionalitet, och det finns två sätt att skapa komponenter i React: klasser och funktioner. Kursen rekommenderar att använda funktion-komponenter och det är också vad som visas i exempel.

### Sub-koncept

Det finns en massa koncept som kan användas i samband med komponenter. Dessa är de mest fundamentala:

1. Typer - Komponenter kan skapas på två sätt: klasser och funktioner
2. Props - Komponenter kan definiera egna attribut så kallade props
3. State - Komponenter kan använda sig utav state för att enkelt hantera dynamiskt innehåll (vid exempelvis fetch-anrop)
4. Hooks - Hooks används i komponenter för att lägga till funktionalitet (state skapas exempelvis genom en useState hook)
5. Events - Event-handling i React är annorlunda från vanlig JavaScript (med addEventListener)

### Funktion-komponenter

Funktion-komponenter består minst av en funktion som returnerar ett JSX objekt:

```jsx
// Komponenter namnges med PascalCase
function MyComponent() {
  return <div>Hello World!</div>;
}
```

För att referera till en komponent (få in den på webbsidan) måste den på något sätt refereras från App komponenten vilket uppnås på följande sätt:

```jsx
function MyComponent() {
  return <div>Hello World!</div>;
}

function App() {
  return (
    <h1>My website!</h1>
    <MyComponent />
  );
}
```

Detta hade resulterat i en webbsida som har följande HTML:

```html
<h1>My website</h1>
<div>Hello World!</div>
```

App komponenten är start komponenten för en React applikation, väldigt likt hur `public static void main` är start funktionen för ett Java program, och hur `public static void Main` är start funktionen för ett C# program, och hur `pub fn main` är start funktionen för ett Rust program. Det måste alltid finnas en start komponent, vilket är `App`, även om den inte måste heta just `App`.

Ett exempel med flera komponenter:

```jsx
function AnotherComponent() {
  return (
    <div>
      <span>Another component!</span>
      <MyComponent />
    </div>
  );
}

function MyComponent() {
  return <div>Hello World!</div>;
}

function App() {
  return (
    <>
      <h1>My website!</h1>
      <AnotherComponent />
    </>
  );
}
```

... vilket hade resulterat i följande HTML:

```html
<h1>My website!</h1>
<div>
  <span>Another component</span>
  <div>Hello World!</div>
</div>
```
