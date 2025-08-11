# Props

Props är ett sätt för komponenter att få in information. Principen är den samma som parametrar för funktioner, och om man använder funktion- komponenter så är det också så props tas in.

Föreställ dig att du vill skapa en generell knapp komponent. Knappen är inget speciellt, den innehåller bara text och lite styling. Det skulle kunna se ut såhär:

```jsx
function Button() {
  return <button>Save</button>;
}
```

Självklart gör komponenten inte något här, men det kan vara ett effektivt sätt att skapa enhetlig styling och beteende då det är enkelt att ändra beteendet och utseendet på alla knappar om komponenten används. Om du vill ändra styling på en knapp ändras helt enkelt bara en komponent. Problemet med komponenten dock är att texten säger "Save", men vad händer om det skall stå något annat? Man kanske vill använda en knapp för att ta bort något och då ska det stå "Remove". Här kommer props in. Med props kan man istället skriva så här:

```jsx
function Button(props) {
  return <button>{props.title}</button>;
}
```

Med props kan komponenten användas såhär:

```jsx
function App() {
  return (
    <>
      <h1>My webpage</h1>
      <Button title="This is my button" />
    </>
  );
}
```

Detta hade resulterat i följande HTML:

```html
<h1>My webpage</h1>
<button>This is my button</button>
```

Props fungerar och ser ut som HTML attribut, och man kan tänka att props är som egen-definierade attribut. För att ta in props måste komponenten ha en parameter (den första), och den brukar kallas "props". Props parametern blir ett objekt med egenskaper som speglar de attributen som skickas in vid referens (i exemplet ovan får prop objektet en egenskap `title` eftersom det skrivs i `<Button title="This is my button" />`).

För att det ska framstå tydligare vilka props en komponent förväntar sig kan man använda destructuring:

```jsx
function Button({ title, type }) {
  let classType;
  if (type  "warning") {
    classType = "btn-warn";
  } else if (type  "error") {
    classType = "btn-err";
  } else {
    classType = "btn-normal";
  }

  return <button className={classType}>{title}</button>;
}
```

... vilket hade använts såhär:

```jsx
function App() {
  return (
    <>
      <h1>My webpage</h1>
      <Button title="Click Me!" type="warning" />
    </>
  );
}
```

Poängen med props är att kunna återanvända komponenter genom att kunna skicka vidare information och ha dynamisk input (precis som en vanlig funktion inom programmering). Knapp komponenten från tidigare exempel skulle kunna användas flera gånger (i olika komponenter om man så vill):

```jsx
function App() {
  return (
    <>
      <h1>My webpage</h1>
      <Button title="Button 1" type="warning" />
      <Button title="This is the second button" type="error" />
      <Button title="Another button" type="warning" />
      <Button title="The last button" type="normal" />
    </>
  );
}
```

Ordningen på props egenskaper spelar ingen roll, till skillnad från vanliga funktion parametrar. Med props är det endast namnet som spelar roll.

## Prop värden

Alla sorters värden (e.g. nummer, strängar, objekt, arrayer) kan skickas med props (precis som med argument för funktioner). Till och med JSX objekt kan passeras som i följande exempel:

```jsx
function Modal({ innerContent }) {
  return (
    <div className="modal">
      <button className="modal-close">Close</button>
      <div className="modal-content">{innerContent}</div>
    </div>
  );
}

function App() {
  return <Modal innerContent={<p>Hello World!</p>} />;
}
```

## Default värden

Props kan ha default värden vilket kräver destructuring:

```jsx
function NumberComponent({ num = 10 }) {
  return <span>{num}</span>;
}

function App() {
  return (
    <>
      {/* 'num' blir 10 eftersom inget är angivet */}
      <NumberComponent />
      {/* 'num' blir 5 */}
      <NumberComponent num={5} />
      {/* 'num' blir 10 eftersom inget är angivet */}
      <NumberComponent />
    </>
  );
}
```

## Immutability

Props är immutable, vilket betyder att deras innehåll inte kan ändras. Eller rättare sagt så är det möjligt att ändra på dem, med meningslös eftersom inget händer. Följande skulle exempelvis inte fungera som tänkt:

```jsx
function Counter({ number }) {
  return (
    <>
      <div>{number}</div>
      {/* Events beskrivs i ett annat dokument, men tanken här är att 'number' skall öka vid knapptryck */}
      {/* Men eftersom props är immutable händer ingenting när man trycker på knappen */}
      <button onClick={() => number++}>Increment</button>
    </>
  );
}

function App() {
  return <Counter number={0} />;
}
```

Ovanstående exempel skall representera en klassisk räknare, där ett nummer ökas vid knapptryck. Men eftersom nummer-värdet kommer från en prop kommer komponenten inte renderas om. Vid dessa fall ska "states" användas istället. Se separat dokument för information om states.

Om ett värde ändras i en funktion ovanför i hierarkiet kommer prop värdet att uppdateras däremot. Se nästa sektion "information flöde" för ett exempel.

## Informationsflöde med props

Information i React kan endast flöda nedåt i hierarkiet. En komponent kan skicka information till en annan komponent genom props, men den understående komponenten kan inte skicka information uppåt till den övre komponenten. I följande exempel kan komponenten A skicka information till B (vilket den gör med en someData prop), men B kan inte skicka information till A .

Men i vissa fall behöver man kunna skicka information uppåt på något sätt. Exempelvis om man har en state i en komponent och måste uppdatera den genom en knapp i en komponent längre ned. Typiskt sätt så löser man detta med funktioner som i följande exempel (vilket också visar en lösning från "immutability" exemplet):

```jsx
import { useState } from "react";

function Counter({ number, onUpdate }) {
  return (
    <>
      <div>{number}</div>
      <button onClick={() => onUpdate()}>Increment</button>
    </>
  );
}

function App() {
  const [number, setNumber] = useState(0);
  return <Counter number={number} onUpdate={() => setNumber(number + 1)} />;
}
```

Exemplet ovan använder sig utav en "state för att hålla koll på numret. En funktion skickas också med som Counter komponenten kan använda för att meddela App när en ändring ska ske. App uppdaterar då värdet (vid knapptryck från Counter ) i sin state och renderar om Counter komponenten med det uppdaterade värdet. Du kan behöva komma tillbaka hit efter att ha läst mer om states och events.
